# Opus Review

**Model:** claude-opus-4
**Generated:** 2026-02-13

---

# Review: Implementation Plan for `imgdl_core`

## Overall Assessment

This is a thorough and well-researched plan. The architectural decisions around hyper-direct, rustls, webpki-roots, and gVisor workarounds are well-justified. The module decomposition is clean and the dependency ordering is logical. That said, there are several technical issues ranging from correctness bugs to missing design details that should be addressed before implementation begins.

---

## 1. Critical: Connection Pool Concurrency Design Has Race Conditions

**Section 8 (Connection Pool), "Acquiring a connection"**

The pool uses `RwLock<HashMap<HostKey, Vec<PooledConnection>>>`, but the acquire-or-create logic described in steps 1-4 inherently has a TOCTOU race: between checking capacity and opening a new connection, another task could do the same thing, exceeding `connections_per_host`. With 200 concurrent tasks hitting the same host, you could easily overshoot.

**Recommendation:** Use a `tokio::sync::Mutex` instead of `RwLock` for the connection map (the critical section is short), or use an atomic counter per host key to track in-flight connection creation. Alternatively, consider a dedicated connection manager task that serializes pool mutations via an mpsc channel, similar to how `deadpool` or `bb8` work.

Additionally, the plan says "If pool is full, wait for an existing connection's `poll_ready()` to succeed" (step 4), but provides no mechanism for this wait. You would need some form of notification (e.g., `tokio::sync::Notify` or a `watch` channel) when a stream becomes available. Without this, the implementation will resort to busy-polling or will simply fail.

---

## 2. Critical: HTTP/1.1 Fallback is Underspecified

**Section 7 (TLS), Section 8 (Connection Pool)**

The plan mentions HTTP/1.1 fallback in the ALPN negotiation and in `PooledConnection::Http1`, but the HTTP/1.1 path is almost entirely undesigned:

- The `PooledConnection::Http1` variant has a comment saying "HTTP/1.1 connections cannot multiplex" but no fields.
- There is no discussion of how HTTP/1.1 connection pooling works (one request at a time per connection, need multiple connections).
- The `transport.rs` design assumes a `SendRequest` handle, but HTTP/1.1 `SendRequest` in hyper 1.x works differently from HTTP/2's -- it is NOT `Clone`, and each connection handles one request at a time.
- The retry logic does not address re-establishing HTTP/1.1 connections.

**Recommendation:** Either fully design the HTTP/1.1 path (separate pool behavior, connection-per-request or small pool of HTTP/1.1 connections), or explicitly state that HTTP/1.1 fallback will be a degraded mode with limited concurrency and document its constraints. Given that you are downloading from ~10 known hosts, you might even consider failing loudly if HTTP/2 is not negotiated, and treating HTTP/1.1 as an error case.

Also note: the dependency list in Section 4 mentions needing `"http1"` feature for hyper, but it is not included in the `Cargo.toml` features shown. If you do support HTTP/1.1 fallback, add `features = ["client", "http1", "http2"]`.

---

## 3. Significant: `buffer_size` Config Field is Unused

**Section 5.1 (Config)**

`buffer_size: usize` (default 512KB) is listed in the config, and the spec mentions "pre-allocated buffers" and "minimize copying," but the plan never references this field in any module's implementation. `transport.rs` uses `body.collect().await?.to_bytes()` which does its own buffering. `writer.rs` uses `tokio::fs::write()` which takes a byte slice.

**Recommendation:** Either remove `buffer_size` from the config (since the current design does not use pre-allocated buffers), or design how it will actually be used. For instance, you could set `initial_stream_window_size` on the HTTP/2 builder to this value, or use it to set `max_buf_size` on the body collector. As written, it is dead configuration that will confuse users.

---

## 4. Significant: Deduplication and File Naming Interaction is Broken

**Section 11 (Orchestrator), Phase 2 and Phase 4**

The plan says duplicate URLs get "cloned results from the canonical download," and `DownloadOutcome::Success` includes a `path: PathBuf`. If two input entries point to the same URL, the cloned result will reference the same `path`, meaning both results claim the file is at the same location. This is probably fine semantically, but has two problems:

1. If the naming strategy is `Sequential`, duplicates should NOT get separate index numbers (since they are not downloaded separately), but the plan does not clarify this.

2. If the consumer expects each result to have a unique file path, this will break their assumptions.

**Recommendation:** Document the deduplication behavior explicitly in the public API contract. Consider whether duplicates should produce separate files (copy on disk) or whether the API contract explicitly states that duplicates share a single file. The `Sequential` naming strategy is particularly problematic -- clarify what `index` means in the context of deduplication.

---

## 5. Significant: Missing `hyper` Feature for HTTP/1.1

**Section 4 (Dependencies)**

The note at the bottom says "hyper also needs `"http1"` for the fallback path," but the actual `Cargo.toml` block above it only specifies `features = ["client", "http2"]`. This will cause a compilation error if any code references `hyper::client::conn::http1`.

**Recommendation:** Update the dependency line to `features = ["client", "http1", "http2"]` if HTTP/1.1 fallback is in scope.

---

## 6. Significant: Content Hash is Always Computed Even When Not Needed

**Section 5.2 (Result Types)**

`DownloadOutcome::Success` always includes `content_hash: String`. This means SHA-256 must be computed for every successful download regardless of whether the naming strategy is `ContentHash` or metadata/summary writing is enabled.

**Recommendation:** Make `content_hash` an `Option<String>` and only compute it when (a) the naming strategy is `ContentHash`, (b) `write_metadata` is true, or (c) `write_summary` is true.

---

## 7. Moderate: DNS Cache Has No Negative Caching

**Section 6 (DNS Cache)**

The DNS cache stores successful resolutions but does not cache failures. If a hostname fails to resolve, every request to that host will re-attempt DNS resolution.

**Recommendation:** Cache DNS failures with a shorter TTL (e.g., 30 seconds).

---

## 8. Moderate: Retry Logic Does Not Re-acquire Connections

**Section 10 (Retry Logic), Section 8 (Connection Pool)**

If the error is `ConnectionFailed`, retrying with the same `SendRequest` handle will fail again because the connection is dead.

**Recommendation:** The retry closure must re-acquire a connection from the pool on each attempt. The orchestrator's fan-out should call `pool.acquire(host)` inside the retry loop, not outside it.

---

## 9. Moderate: Filename Collision Handling is a Race Condition

**Section 12 (Naming Strategies), "Collision Handling"**

With 200 concurrent downloads, two tasks could simultaneously check for the same filename, both see it does not exist, and both attempt to write it.

**Recommendation:** Use `tokio::fs::OpenOptions` with `create_new(true)` to atomically create files.

---

## 10. Moderate: No Backpressure Between Download and Write

**Sections 9, 11, 14**

With 200 concurrent downloads of 500KB images, that is ~100MB of in-flight data in memory.

**Recommendation:** This is probably fine for the stated batch sizes. Document the expected peak memory formula: `max_concurrent_global * max_image_size`.

---

## 11. Moderate: `tokio::fs::write` Spawns Blocking Tasks

**Section 14 (File Writing)**

With 200 concurrent writes under gVisor, could exhaust Tokio's blocking thread pool.

**Recommendation:** Consider a write concurrency limit separate from the download concurrency limit.

---

## 12. Minor: `NamingStrategy::FileHeader` Name is Misleading

A more descriptive name might be `MagicExtension` or `DetectedExtension`.

---

## 13. Minor: No `User-Agent` Configuration

**Recommendation:** Add a `user_agent: String` field to `Config` with a default like `"imgdl/0.1"`.

---

## 14. Minor: `IndexMap` is Not in the Dependency List

**Recommendation:** Add `indexmap = "2"` to the dependencies.

---

## 15. Minor: wiremock Does Not Support HTTP/2

**Recommendation:** For HTTP/2 integration tests, use an in-process hyper HTTP/2 server instead. Keep wiremock for general HTTP testing.

---

## 16. Minor: Missing `chrono` or `time` Dependency for Timestamps

**Recommendation:** Add `chrono = "0.4"` or `time = "0.3"` to the dependency list.

---

## 17. Minor: `Serialize` on `DownloadError` Constrains Future Changes

The current design uses `String` payloads which avoids issues. Just a constraint to document.

---

## 18. Architectural: No Graceful Shutdown Mechanism

**Recommendation:** Add a `CancellationToken` (from `tokio-util`) threaded through all tasks. On cancellation, clean up partially written files.

---

## 19. Architectural: Connection Pool is Per-Batch, Not Shared

**Recommendation:** Consider a persistent `Downloader` struct that owns the connection pool and DNS cache, reusable across batches:

```rust
pub struct Downloader { ... }
impl Downloader {
    pub fn new(config: &Config) -> Self { ... }
    pub async fn download_batch(&self, urls: &[&str], output_dir: &Path) -> Vec<DownloadResult> { ... }
}
```

---

## 20. Missing: No Discussion of HTTP Redirect Handling

Image URLs from CDNs frequently redirect. With hyper direct, you get no automatic redirect following.

**Recommendation:** Add redirect handling to `transport.rs`. Follow up to 5 redirects for 3xx responses.

---

## 21. Missing: No `Accept` or `Accept-Encoding` Headers

**Recommendation:** Explicitly set `Accept: image/*` and decide whether to handle `Content-Encoding`.

---

## Summary of Highest-Priority Items

1. **Retry must re-acquire connections** -- correctness bug
2. **HTTP redirect handling is missing** -- real-world CDN failures
3. **HTTP/1.1 fallback is undesigned** -- compilation or runtime errors
4. **Connection pool race conditions** -- over-provisioning under load
5. **wiremock does not support HTTP/2** -- core behavior untestable as described
6. **Consider a persistent `Downloader` struct** -- significant performance win
