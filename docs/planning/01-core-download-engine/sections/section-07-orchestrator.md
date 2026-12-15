# Section 7: Batch Orchestrator, Tracing, and Public API

## Implementation Status: COMPLETE

## Overview

This section implements the `Downloader` struct and its `download_batch()` method in `orchestrator.rs`, the tracing instrumentation strategy, and the public API surface in `lib.rs`. The orchestrator is the heart of the library -- it coordinates URL deduplication, concurrency control via dual semaphores, task fan-out via `JoinSet`, result ordering, batch timeout, and error isolation. It ties together every other module in the crate.

## Dependencies on Other Sections

- **section-01-setup**: Provides `Config`, `NamingStrategy`, `DownloadResult`, `DownloadOutcome`, `DownloadError` types in `config.rs` and `types.rs`
- **section-02-dns**: Provides `DnsCache` in `dns.rs`
- **section-03-tls**: Provides `build_tls_config()` in `tls.rs`
- **section-04-output**: Provides `output/naming.rs` (filename generation), `output/validation.rs` (content validation), `output/writer.rs` (file writing), `output/metadata.rs` (sidecar generation), `output/summary.rs` (batch summary generation)
- **section-05-pool**: Provides `ConnectionPool` in `pool.rs`
- **section-06-transport**: Provides `execute_request()` and `ResponseData` in `transport.rs`, and `with_retry()` in `retry.rs`

All of the above must be implemented before this section can be completed.

## Files Created or Modified

- `crates/core/src/orchestrator.rs` -- new file, the batch orchestrator (~580 lines impl + ~420 lines tests)
- `crates/core/src/lib.rs` -- updated with module declarations and public re-exports
- `crates/core/src/pool.rs` -- added `plain_mode: bool` field and `new_plain()` constructor for testing without TLS

## Deviations from Plan

1. **Downloader struct simplified**: Plan specified `dns_cache` and `tls_config` fields on Downloader. These were removed since ConnectionPool owns its own Arc clones. Avoids dead code.
2. **`resolve_collision_free_path` not used**: Plan mentioned `write_image()` directly; collision-free path resolution deferred to integration layer. Simple overwrite for v1.
3. **`plain_mode` added to ConnectionPool**: Not in original plan. Required for orchestrator tests to connect to wiremock (HTTP/1.1 over plain TCP without TLS).
4. **Connection lifecycle helper extracted**: `finish_connection()` function extracts the repeated pattern of returning H1 connections / notifying H2 / removing dead connections.
5. **Cross-host redirect handling**: Added `follow_cross_host_redirect()` with its own retry loop. Does not acquire per-host semaphore for redirect target host (edge case deferred).
6. **Public modules**: `config` and `types` are `pub mod` (not private `mod`) to match existing usage from earlier sections.

## Tests

Write tests FIRST. All tests go in inline `#[cfg(test)] mod tests` within `orchestrator.rs`. These tests require `wiremock` and `tempfile` dev-dependencies (already specified in `Cargo.toml` from section-01-setup).

### Unit / Module Tests for `orchestrator.rs`

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use tempfile::TempDir;
    use wiremock::{MockServer, Mock, ResponseTemplate};
    use wiremock::matchers::{method, path};

    // Test: Downloader::new() creates valid instance with default config
    //   - Construct Downloader::new(Config::default())
    //   - Assert the returned Downloader is valid (has pool, dns_cache, config)
    //   - No panics

    // Test: download_batch() with empty URL list returns empty Vec
    //   - Create a Downloader with default config
    //   - Call download_batch(&[], temp_dir.path()).await
    //   - Assert result is an empty Vec

    // Test: download_batch() creates output directory if it doesn't exist
    //   - Create a TempDir, append a non-existent subdirectory to its path
    //   - Call download_batch with one valid mock URL targeting that path
    //   - Assert the subdirectory was created and the file was written

    // Test: download_batch() downloads single URL and writes file to disk
    //   - Start a wiremock MockServer, mount a mock returning 200 with image bytes
    //   - Call download_batch with the mock URL
    //   - Assert result has one entry with DownloadOutcome::Success
    //   - Assert the file exists on disk with correct content

    // Test: download_batch() downloads multiple URLs concurrently
    //   - Start a wiremock MockServer, mount multiple mocks with delays
    //   - Call download_batch with N URLs
    //   - Assert all N results are present
    //   - Assert total elapsed time is less than N * delay (proves concurrency)

    // Test: download_batch() returns results in input URL order
    //   - Start a wiremock MockServer with different response delays per path
    //   - Call download_batch with URLs in specific order
    //   - Assert the result Vec has URLs matching the input order exactly

    // Test: download_batch() deduplicates URLs (downloads once, maps to all positions)
    //   - Start a wiremock MockServer, mount a mock that tracks request count
    //   - Call download_batch with the same URL repeated 3 times
    //   - Assert the mock received exactly 1 request
    //   - Assert result Vec has 3 entries all referencing the same file path

    // Test: download_batch() deduplication with Sequential naming uses first occurrence index
    //   - Configure NamingStrategy::Sequential
    //   - Call download_batch with [url_a, url_b, url_a]
    //   - Assert url_a results use index 0 filename, url_b uses index 1

    // Test: download_batch() isolates errors (one failure doesn't abort others)
    //   - Mount one mock returning 200, another returning 500
    //   - Call download_batch with both URLs
    //   - Assert one Success and one Failure outcome, both present

    // Test: download_batch() respects global concurrency limit
    //   - Set max_concurrent_global = 2, mount mocks with significant delay
    //   - Measure timing to confirm at most 2 concurrent requests
    //   - (Alternatively, use an AtomicUsize counter on the mock side)

    // Test: download_batch() respects per-host concurrency limit
    //   - Set max_concurrent_per_host = 1
    //   - Send multiple requests to the same mock host with delay
    //   - Verify serialization via timing

    // Test: download_batch() respects batch_timeout (cancels remaining on timeout)
    //   - Set batch_timeout = Some(Duration::from_millis(200))
    //   - Mount a mock with 2-second delay
    //   - Call download_batch
    //   - Assert result contains DownloadError::Timeout for incomplete URLs

    // Test: download_batch() handles invalid URLs gracefully (returns error, no panic)
    //   - Call download_batch with ["not-a-url", "http://"]
    //   - Assert Failure outcomes with appropriate error, no panic

    // Test: Downloader reuses connections across sequential batch calls
    //   - Create a Downloader, call download_batch twice with same host
    //   - Verify via mock request count or timing that connection reuse occurred

    // Test: download_batch() handles all URLs failing (returns all Failure outcomes)
    //   - Mount mocks returning 500 for all URLs
    //   - Assert every entry in result Vec is DownloadOutcome::Failure
}
```

## Implementation Details

### The `Downloader` Struct (`orchestrator.rs`)

The `Downloader` struct owns the persistent state that survives across batch calls:

```rust
pub struct Downloader {
    pool: Arc<ConnectionPool>,
    dns_cache: Arc<DnsCache>,
    tls_config: Arc<rustls::ClientConfig>,
    config: Arc<Config>,
}
```

All fields are wrapped in `Arc` for sharing across spawned Tokio tasks.

#### `Downloader::new(config: Config) -> Self`

Construction is synchronous (no async needed):

1. Call `build_tls_config()` from `tls.rs` to create the shared TLS configuration.
2. Create a `DnsCache` with the `dns_cache_ttl` from config.
3. Create a `ConnectionPool` with the TLS config, DNS cache, and pool-related config values (connections_per_host, connect_timeout, stream_window_size).
4. Wrap the config in `Arc<Config>`.
5. Return the assembled `Downloader`.

The connection pool, DNS cache, and TLS config persist for the lifetime of the `Downloader`. Sequential `download_batch()` calls on the same `Downloader` reuse existing TCP/TLS connections, which is the primary performance benefit of this design.

#### `download_batch(&self, urls: &[&str], output_dir: &Path) -> Vec<DownloadResult>`

This is the main entry point. It has five phases described below.

### Phase 1: Batch Setup

1. Create a `tracing::info_span!("download_batch", urls = urls.len())` and enter it.
2. If `urls` is empty, return an empty `Vec<DownloadResult>` immediately.
3. Validate and create `output_dir` if needed via `tokio::fs::create_dir_all(output_dir).await`. If creation fails, return all results as `DownloadOutcome::Failure` with `DownloadError::WriteError`.
4. Create per-batch concurrency semaphores:
   - Global semaphore: `Arc<Semaphore>::new(config.max_concurrent_global)`
   - Per-host semaphore map: `Arc<Mutex<HashMap<String, Arc<Semaphore>>>>` -- lazily populated, each host gets a semaphore with `config.max_concurrent_per_host` permits.
5. Start a batch timer (`Instant::now()`) for summary metrics.

### Phase 2: URL Deduplication

1. Parse each URL string and extract the host/port/path components.
2. Build an `IndexMap<String, Vec<usize>>` mapping each unique URL string to the list of indices where it appears in the input array. Using `IndexMap` preserves insertion order for deterministic processing.
3. Only unique URLs proceed to the download phase. After downloads complete, duplicate positions get cloned results from the canonical entry.

Example: input `["http://a.com/1.jpg", "http://b.com/2.jpg", "http://a.com/1.jpg"]` produces `{"http://a.com/1.jpg" => [0, 2], "http://b.com/2.jpg" => [1]}`.

For `Sequential` naming, the index used for the filename is the position of the first occurrence (e.g., index 0 for `http://a.com/1.jpg` above), not the deduplication index.

### Phase 3: Fan-Out

For each unique URL, spawn a Tokio task via `JoinSet::spawn()`. Each task does the following:

1. Acquire the global semaphore permit (`.acquire().await`).
2. Look up or create the per-host semaphore in the shared map. Acquire the per-host permit.
3. Enter a `tracing::info_span!("download", url = %url)`.
4. Call the retry-wrapped download logic. The retry closure structure is critical -- connection acquisition must happen inside the closure:

```rust
// Pseudocode showing the retry closure structure
let result = with_retry(config.max_retries, config.retry_base_delay, || {
    async {
        // Connection acquired INSIDE the retry closure
        // so a fresh connection is used after ConnectionFailed
        let mut sender = pool.acquire(host, port).await?;
        execute_request(&mut sender, &uri, host, config.request_timeout).await
    }
}).await;
```

5. On success: validate the response body via `validate_response()`, generate the filename via `generate_filename()`, write the file to disk via `write_image()`, and optionally write a metadata sidecar.
6. Compute `content_hash` (SHA-256) only when `config.naming_strategy == ContentHash` or `config.write_metadata` or `config.write_summary` is enabled.
7. Construct a `DownloadResult` with the URL and either a `Success` or `Failure` outcome.
8. Return a tuple of `(url_string, DownloadResult)` from the task.

Semaphore permits are held for the full duration of the download (including retries). They are automatically released when the permits are dropped at task completion.

### Phase 4: Result Assembly

1. Collect all `(url, DownloadResult)` pairs from the `JoinSet` as tasks complete.
2. Build a `HashMap<String, DownloadResult>` from the unique URL results.
3. Handle `JoinError` from panicked tasks: convert to `DownloadResult` with `DownloadError::ConnectionFailed("task panicked: ...")`.
4. Map results back to input order using the `IndexMap` from Phase 2:
   - Iterate over the original `urls` slice by index.
   - For each index, look up the URL in the dedup map to find the canonical URL, then clone the result from the HashMap.
5. Return the `Vec<DownloadResult>` in input order.

The deduplication contract: duplicate URLs share the same `DownloadResult`, including the same file `path`. Both entries in the output `Vec` reference the same file on disk. This behavior should be documented.

### Phase 5: Summary (Optional)

If `config.write_summary` is true, after all results are assembled:
1. Compute aggregate statistics (successful count, failed count, total bytes, per-host breakdowns).
2. Call the summary generation function from `output/summary.rs` to write `summary.json` to `output_dir`.

### Batch Timeout

If `config.batch_timeout` is `Some(duration)`, the entire fan-out and collection phase (Phases 3+4) is wrapped in `tokio::time::timeout(duration, ...)`. On timeout:

1. The `JoinSet` is dropped, which cancels all still-running tasks.
2. Collect results that completed before the timeout.
3. For URLs that did not complete, produce `DownloadResult` with `DownloadOutcome::Failure { error: DownloadError::Timeout, elapsed: batch_elapsed, retries_attempted: 0 }`.
4. Return the full-length result `Vec` in input order, with completed results and timeout placeholders.

### Concurrency Control Details

Two levels of semaphores provide backpressure:

- **Global semaphore** (`max_concurrent_global`, default 200): Limits total in-flight requests across all hosts. Prevents overwhelming the local system with too many open connections and in-flight response buffers. Peak memory is bounded to roughly `max_concurrent_global * max_image_size` (e.g., 200 * 500KB = 100MB).
- **Per-host semaphore** (`max_concurrent_per_host`, default 100): Limits concurrent requests to a single host. Prevents overwhelming individual servers, respects HTTP/2 max concurrent stream limits, and avoids rate limiting.

Both semaphores are per-batch (created fresh in `download_batch`), not shared across batches. This prevents a batch that has used up all permits from blocking the next batch.

Per-host semaphores are lazily created: the first time a URL for a given host is processed, a new `Semaphore` with `max_concurrent_per_host` permits is inserted into the shared map. This avoids pre-allocating semaphores for hosts that might not appear.

### Error Isolation

Each download task is independent. A failure (even a panic) in one task does not affect others. The `JoinSet` handles this naturally:
- Successful tasks return their `DownloadResult`.
- Failed tasks return a `DownloadResult` with the appropriate `DownloadError`.
- Panicked tasks return a `JoinError`, which is converted to `DownloadError::ConnectionFailed("task panicked: ...")`.

No task failure should cause the orchestrator itself to abort.

## Tracing Instrumentation

The library uses the `tracing` crate for structured, span-based instrumentation. The library does NOT configure a subscriber -- callers (Python bindings, tests) set up their own subscriber.

### Span Hierarchy

The orchestrator creates the top-level spans. Inner modules (dns, pool, transport) create child spans within the context of these:

- **Batch span:** `tracing::info_span!("download_batch", urls = urls.len())` -- wraps the entire batch operation.
  - **Download span:** `tracing::info_span!("download", url = %url)` -- per-URL download, created by the spawned task.
    - **DNS span:** `tracing::debug_span!("dns_resolve", host = %host)` -- created in `dns.rs` on cache miss.
    - **Connect span:** `tracing::debug_span!("connect", host = %host, port = %port)` -- created in `pool.rs` when opening a connection.
    - **Request span:** `tracing::debug_span!("http_request", method = "GET")` -- created in `transport.rs`.
    - **Write span:** `tracing::debug_span!("write_file", path = %path)` -- created in `output/writer.rs`.

### Events to Emit in the Orchestrator

- `tracing::info!("batch started")` at the start of `download_batch`.
- `tracing::info!(successful = %n, failed = %m, elapsed_ms = %e, "batch complete")` at the end.
- `tracing::info!(path = %path, size = %size, "download complete")` on each successful download.
- `tracing::error!(error = %err, "download failed")` on each permanent failure.
- `tracing::warn!(error = %err, attempt = %n, "retryable error")` is emitted by the retry module (section-06), not the orchestrator.

The orchestrator is responsible for entering the batch span and per-download spans. The inner modules instrument themselves with child spans.

## Public API (`lib.rs`)

After the orchestrator is implemented, `lib.rs` must be updated to declare all modules and re-export the public API surface.

### Module Declarations

```rust
mod config;
mod types;
mod dns;
mod tls;
mod pool;
mod transport;
mod retry;
mod orchestrator;
mod output;
```

All modules are private (`mod`, not `pub mod`). Only the types needed by callers are re-exported.

### Re-exports

```rust
pub use config::{Config, NamingStrategy};
pub use types::{DownloadResult, DownloadOutcome, DownloadError};
pub use orchestrator::Downloader;
```

This provides a minimal public API: callers create a `Config`, construct a `Downloader`, call `download_batch()`, and inspect `DownloadResult` values. No internal modules are exposed.

### Previous Content

The existing `lib.rs` contains placeholder functions (`hello()` and `add()`). These should be removed and replaced with the module declarations and re-exports above. The existing tests for those placeholder functions should also be removed.

## Key Design Decisions

1. **`JoinSet` over `FuturesUnordered`**: `JoinSet` spawns true Tokio tasks (work-stealing across threads), while `FuturesUnordered` polls futures on the current task. For I/O-heavy work with 200+ concurrent downloads, `JoinSet` gives better multi-core utilization.

2. **Semaphores are per-batch**: Creating fresh semaphores in each `download_batch()` call ensures clean state. If semaphores were shared across batches, a cancelled batch could leave permits unreleased.

3. **Connection acquisition inside retry closure**: This is the most critical correctness detail. If the connection is acquired outside the retry loop and the connection dies, retries would fail on the same dead connection. By acquiring inside the closure, each retry attempt gets a fresh (possibly new) connection from the pool.

4. **IndexMap for deduplication**: `IndexMap` preserves insertion order, which is used for deterministic processing and for assigning `Sequential` naming indices. A regular `HashMap` would randomize processing order.

5. **Clone results for duplicates**: Duplicate URLs receive cloned `DownloadResult` values. This means duplicate entries in the output reference the same file path on disk. This is documented behavior, not a bug.