# Implementation Plan: imgdl_core

## 1. What We're Building

`imgdl_core` is a Rust library crate that downloads batches of 100-500 small images (<500kB each) from ~10 hosts using HTTP/2 multiplexing, writing them to the local filesystem. It's designed for high request throughput in gVisor-sandboxed containers on Modal, and will be consumed by PyO3 Python bindings in a separate crate.

The library exposes a `Downloader` struct that owns a connection pool and DNS cache, reusable across multiple batches. Its main method — `download_batch()` — accepts a list of URLs and an output directory, returning per-URL success/failure results in input order. This persistent design avoids re-establishing TCP/TLS connections between sequential batch calls.

## 2. Why This Design

**hyper direct (not reqwest):** We need fine-grained control over HTTP/2 connection lifecycle, stream multiplexing, and flow control windows. reqwest abstracts these away, and its connection pool opens only 1 HTTP/2 connection per host with no way to scale based on stream capacity. hyper's `SendRequest` is `Clone`, letting us distribute request handles across Tokio tasks for true concurrent multiplexing.

**rustls (not OpenSSL):** Pure Rust, no system library dependency, simpler cross-compilation, and future WASM compatibility. Uses `webpki-roots` to embed Mozilla CA certificates at compile time — avoids filesystem access under gVisor.

**gVisor constraints drive several decisions:** HTTP/2 keep-alive PINGs (EPOLLHUP bug workaround), multiple connections per host (netstack throughput limits), `webpki-roots` over native certs (filesystem overhead), standard Tokio epoll (no io_uring).

## 3. Module Structure

```
crates/core/src/
├── lib.rs              # Public API: Downloader struct + re-exports
├── config.rs           # Config, NamingStrategy, builder/defaults
├── types.rs            # DownloadResult, DownloadOutcome, DownloadError
├── dns.rs              # Async DNS resolver with HashMap cache + TTL
├── tls.rs              # rustls ClientConfig factory (ALPN, webpki-roots, ring)
├── pool.rs             # Per-host connection pool with auto-scaling
├── transport.rs        # Single-request execution (send, receive body, validate)
├── retry.rs            # Exponential backoff with jitter for transient errors
├── orchestrator.rs     # Batch coordination: dedup, concurrency, fan-out, result ordering
└── output/
    ├── mod.rs          # Output module entry point
    ├── naming.rs       # Filename generation (URL-based, sequential, hash, magic bytes)
    ├── validation.rs   # Content-length check, zero-byte rejection, truncation detection
    ├── writer.rs       # Async file writing
    ├── metadata.rs     # Per-file .json sidecar generation
    └── summary.rs      # Batch summary.json generation
```

## 4. Dependencies

Add to `crates/core/Cargo.toml`:

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
hyper = { version = "1", features = ["client", "http1", "http2"] }
hyper-util = { version = "0.1", features = ["tokio", "http1", "http2"] }
http = "1"
http-body-util = "0.1"
bytes = "1"
tokio-rustls = "0.26"
rustls = { version = "0.23", default-features = false, features = ["ring", "tls12"] }
rustls-pki-types = "1"
webpki-roots = "0.26"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
tracing = "0.1"
sha2 = "0.10"
indexmap = "2"
chrono = { version = "0.4", default-features = false, features = ["clock"] }

[dev-dependencies]
tokio = { version = "1", features = ["full", "test-util"] }
tracing-subscriber = { version = "0.3", features = ["env-filter"] }
wiremock = "0.6"
tempfile = "3"
```

**Note on `hyper` features:** hyper 1.x is modular. `"client"` enables the client module, `"http2"` enables HTTP/2, `"http1"` enables HTTP/1.1 fallback. All three are needed.

**Note on `sha2`:** Used for content-hash naming strategy. SHA-256 of image bytes as filename.

**Note on `indexmap`:** Used for URL deduplication while preserving insertion order.

**Note on `chrono`:** Used for ISO 8601 timestamps in metadata sidecars.

## 5. Core Types

### 5.1 Config (`config.rs`)

A flat struct with all tunable parameters and a `Default` implementation providing production-ready defaults. Fields grouped logically: transport, concurrency, retry, timeouts, output.

```rust
pub struct Config {
    // Transport
    pub stream_window_size: u32,          // default: 524_288 (512KB) — HTTP/2 initial_stream_window_size
    pub connections_per_host: usize,      // default: 1
    pub dns_cache_ttl: Duration,          // default: 300s
    pub user_agent: String,               // default: "imgdl/0.1"
    pub max_redirects: u8,                // default: 5

    // Concurrency
    pub max_concurrent_global: usize,     // default: 200
    pub max_concurrent_per_host: usize,   // default: 100

    // Retry
    pub max_retries: u32,                 // default: 3
    pub retry_base_delay: Duration,       // default: 100ms

    // Timeouts
    pub connect_timeout: Duration,        // default: 10s
    pub request_timeout: Duration,        // default: 30s
    pub batch_timeout: Option<Duration>,  // default: None

    // Output
    pub naming_strategy: NamingStrategy,  // default: UrlBased
    pub write_metadata: bool,             // default: false
    pub write_summary: bool,              // default: false
}
```

`stream_window_size` directly controls the HTTP/2 `initial_stream_window_size` setting on the hyper builder, affecting flow control for receiving data. 512KB is a good default for small image payloads.

`NamingStrategy` is a simple enum with four variants: `UrlBased`, `Sequential`, `ContentHash`, `FileHeader`.

Derive `Clone`, `Debug`, and `Serialize` on Config and NamingStrategy. The Serialize derive on Config supports the summary.json output.

### 5.2 Result Types (`types.rs`)

```rust
pub struct DownloadResult {
    pub url: String,
    pub outcome: DownloadOutcome,
}

pub enum DownloadOutcome {
    Success {
        path: PathBuf,
        size_bytes: u64,
        content_hash: Option<String>,  // Only computed when needed (ContentHash naming, metadata, or summary)
        elapsed: Duration,
    },
    Failure {
        error: DownloadError,
        elapsed: Duration,
        retries_attempted: u32,
    },
}
```

`content_hash` is `Option<String>` — SHA-256 is only computed when the naming strategy is `ContentHash`, or when `write_metadata` or `write_summary` is enabled. This avoids ~250MB of unnecessary hashing per batch.

`DownloadError` is an enum covering all failure modes:
- `HttpStatus { code: u16, message: String }` — non-success HTTP status (after exhausting retries for transient codes)
- `Timeout` — request or connect timeout
- `ConnectionFailed(String)` — TCP or HTTP/2 handshake failure
- `TlsError(String)` — TLS handshake or certificate error
- `WriteError(String)` — filesystem write failure
- `ValidationFailed(String)` — content-length mismatch, zero-byte response, truncation
- `DnsResolutionFailed(String)` — hostname resolution failure
- `TooManyRedirects(String)` — exceeded max redirect hops

Implement `std::fmt::Display` and `std::error::Error` for `DownloadError`. Derive `Debug`, `Clone`, `Serialize` on all result types (needed for metadata/summary output and for Python bindings later).

## 6. DNS Cache (`dns.rs`)

### Design

A thread-safe async DNS resolver with a simple TTL-based cache. Wraps `tokio::net::lookup_host()`.

```rust
pub struct DnsCache {
    /// cache: RwLock<HashMap<String, CacheEntry>>
    /// ttl: Duration
}

struct CacheEntry {
    addrs: Vec<SocketAddr>,
    expires_at: Instant,
}
```

### Behavior

- `async fn resolve(&self, host: &str, port: u16) -> Result<Vec<SocketAddr>, ...>` — check cache first, resolve on miss, store result
- Use `tokio::sync::RwLock` for concurrent read access (most calls will be cache hits)
- On cache miss, call `tokio::net::lookup_host(format!("{host}:{port}"))` and collect addresses
- Entries expire after `ttl` — stale entries are replaced on next lookup
- **Negative caching:** Cache DNS resolution failures with a shorter TTL (30 seconds). This prevents a thundering herd of repeated resolution attempts against a bad hostname when 100 URLs target it. Negative entries return `DnsResolutionFailed` immediately.
- No background eviction needed for ~10 hosts

### Why This Approach

For ~10 hosts, a HashMap with TTL is vastly simpler than integrating hickory-dns, which brings a large dependency tree. The system resolver handles DNS correctly; we just cache to avoid redundant lookups.

## 7. TLS Configuration (`tls.rs`)

### Design

A factory function that creates a shared `Arc<rustls::ClientConfig>` for the entire downloader lifetime.

```rust
pub fn build_tls_config() -> Arc<rustls::ClientConfig>
```

### Configuration

1. Build a `RootCertStore` populated from `webpki_roots::TLS_SERVER_ROOTS`
2. Create `ClientConfig::builder().with_root_certificates(root_store).with_no_client_auth()`
3. Set ALPN protocols to `[b"h2", b"http/1.1"]` — prefers HTTP/2, falls back to HTTP/1.1
4. Wrap in `Arc` for sharing across connections

The `Arc<ClientConfig>` is passed to `tokio_rustls::TlsConnector::from()` when establishing each connection.

### Protocol Detection

After TLS handshake, check the negotiated protocol via `tls_stream.get_ref().1.alpn_protocol()`:
- `Some(b"h2")` → use `hyper::client::conn::http2::handshake()`
- `Some(b"http/1.1")` or `None` → use `hyper::client::conn::http1::handshake()`

This protocol detection logic lives in `pool.rs` where connections are established.

## 8. Connection Pool (`pool.rs`)

### Design

The connection pool manages persistent HTTP/2 (and HTTP/1.1 fallback) connections keyed by `(host, port)`. Each pool entry holds one or more active connections with their `SendRequest` handles.

```rust
pub struct ConnectionPool {
    /// tls_config: Arc<rustls::ClientConfig>
    /// dns_cache: Arc<DnsCache>
    /// host_pools: Mutex<HashMap<HostKey, HostPool>>
    /// config: PoolConfig
}

struct HostPool {
    protocol: NegotiatedProtocol,
    connections: Vec<PooledConnection>,
    notify: Arc<Notify>,  // Notifies waiters when a stream becomes available
}

enum NegotiatedProtocol { Http2, Http1 }
```

The pool uses `tokio::sync::Mutex` (not `RwLock`) for the connection map to prevent TOCTOU race conditions during acquire-or-create operations. The critical section is short (lookup + possible insert), so Mutex contention is minimal.

### Connection Lifecycle

**Acquiring a connection — `async fn acquire(&self, host, port) -> PoolHandle`:**

1. Lock the pool mutex
2. Look up `(host, port)` in the map
3. **HTTP/2 path:** If an HTTP/2 connection exists and has stream capacity (`poll_ready()` succeeds), clone the `SendRequest` handle and return it
4. If existing connections are at capacity and pool size < `connections_per_host`, mark "opening" in the pool (increment a counter), release the lock, then open the connection outside the lock
5. If pool is at max connections, release the lock and `notify.notified().await` — when a stream becomes available (request completes), the pool signals the notify
6. **HTTP/1.1 path:** HTTP/1.1 connections cannot multiplex. Each connection handles one request at a time. Acquire an idle connection, or open a new one up to `connections_per_host`. If all connections are busy, wait on the notify.

**Returning a connection (HTTP/1.1 only):**

After a request completes on an HTTP/1.1 connection, return the `SendRequest` handle to the pool and signal the `Notify` so waiters can acquire it.

**Opening a new connection:**

1. Resolve the host via `DnsCache::resolve()`
2. Open a TCP connection via `tokio::time::timeout(connect_timeout, TcpStream::connect(addr))`
3. Perform TLS handshake via `TlsConnector::connect()`
4. Check negotiated ALPN protocol
5. **If HTTP/2:** Perform `hyper::client::conn::http2::handshake()`, spawn connection driver, store `SendRequest` (which is `Clone`)
6. **If HTTP/1.1:** Perform `hyper::client::conn::http1::handshake()`, spawn connection driver, store `SendRequest` (NOT Clone — each connection gets exclusive use). Log a `tracing::warn!` about the fallback.
7. Re-lock the pool mutex and insert the new connection

**HTTP/2 builder configuration:**

When calling `hyper::client::conn::http2::Builder::new(TokioExecutor::new())`, configure:
- `.initial_stream_window_size(config.stream_window_size)` — uses the config value (default 512KB)
- `.adaptive_window(true)` — automatic flow control tuning
- `.keep_alive_interval(Some(Duration::from_secs(10)))` — critical for gVisor EPOLLHUP detection
- `.keep_alive_timeout(Duration::from_secs(20))` — reasonable timeout for PING acknowledgment

**HTTP/1.1 considerations:**

HTTP/1.1 connections are fundamentally different from HTTP/2:
- `SendRequest` is NOT `Clone` — each connection can only serve one request at a time
- Multiple connections are needed for concurrency (up to `connections_per_host`)
- Connections are "checked out" exclusively and returned after the request completes
- This means HTTP/1.1 hosts will naturally have lower throughput than HTTP/2 hosts

**Detecting dead connections:**

If `send_request()` returns an error indicating the connection is closed, remove it from the pool and open a new one. The keep-alive PINGs should detect most dead HTTP/2 connections proactively. For HTTP/1.1, dead connections are detected on the next request attempt.

### Auto-Scaling

The pool starts with 1 connection per host. When a request needs a connection and all existing connections report they're at max concurrent streams (via `poll_ready()` returning pending for HTTP/2, or all checked out for HTTP/1.1), a new connection is opened up to `connections_per_host` limit. The pool tracks in-flight connection creation to prevent multiple tasks from opening connections simultaneously beyond the limit.

## 9. Request Execution (`transport.rs`)

### Design

A function that executes a single HTTP request on a given `SendRequest` handle and returns the response body bytes with metadata.

```rust
pub async fn execute_request(
    sender: &mut SendRequest<...>,
    url: &Uri,
    host: &str,
    request_timeout: Duration,
) -> Result<ResponseData, DownloadError>

pub struct ResponseData {
    pub bytes: Bytes,
    pub status: StatusCode,
    pub headers: HeaderMap,
    pub elapsed: Duration,
}
```

### Request Flow

1. Build an `http::Request` with:
   - URL path and query as the URI
   - `Host` header (required for HTTP/1.1, recommended for HTTP/2)
   - `User-Agent` header (from `config.user_agent`, default `"imgdl/0.1"`)
   - `Accept: image/*` header (signals intent to CDNs)
   - Do NOT send `Accept-Encoding` (we don't handle decompression — sending it could cause servers to return compressed data we'd save as raw bytes)
2. Use an `Empty<Bytes>` body (GET requests have no body)
3. Call `sender.ready().await` to wait for stream capacity
4. Call `sender.send_request(request)` to get a `Response`
5. Wrap the entire operation in `tokio::time::timeout(request_timeout, ...)`
6. **Handle redirects:** If status is 301, 302, 307, or 308, extract the `Location` header, resolve it against the current URL, and follow it (up to `config.max_redirects` hops, default 5). Redirects do NOT count as retries. If max redirects exceeded, return `DownloadError::TooManyRedirects`. Note: for cross-host redirects, the redirect must acquire a new connection from the pool for the new host.
7. Check response status — if it's a transient error (429, 503), return a specific error that the retry layer can catch
8. Collect the response body via `body.collect().await?.to_bytes()` (acceptable for <500kB images)
9. Validate content: check Content-Length matches received bytes, reject zero-byte bodies
10. Return `ResponseData` with timing information

### Body Collection Strategy

For images under 500KB, collecting the full body into a `Bytes` buffer is efficient and simple. The `body.collect().await?.to_bytes()` pattern uses `http-body-util::BodyExt`. The `Bytes` type is reference-counted, so moving it to the output layer for writing doesn't copy data.

If we ever need to support larger files, the body can be streamed chunk-by-chunk via `body.frame().await`, but this is not needed for the current use case.

## 10. Retry Logic (`retry.rs`)

### Design

A wrapper function that executes a request with retry logic for transient errors.

```rust
pub async fn with_retry<F, Fut>(
    max_retries: u32,
    base_delay: Duration,
    operation: F,
) -> Result<ResponseData, DownloadError>
where
    F: Fn() -> Fut,
    Fut: Future<Output = Result<ResponseData, DownloadError>>,
```

### Retry Strategy

**Retryable errors:**
- HTTP 429 (Too Many Requests) — respect `Retry-After` header if present
- HTTP 503 (Service Unavailable)
- `DownloadError::Timeout`
- `DownloadError::ConnectionFailed` (connection reset, broken pipe)

**Non-retryable errors:**
- HTTP 4xx (except 429) — client errors are permanent
- `DownloadError::TlsError` — certificate issues won't resolve on retry
- `DownloadError::DnsResolutionFailed` — hostname doesn't exist

**Backoff calculation:**
- Delay = `base_delay * 2^attempt` + random jitter (0-50% of delay)
- For HTTP 429 with `Retry-After` header: use the server-specified delay instead
- Sleep via `tokio::time::sleep()`

**Connection re-acquisition on retry:**

This is critical for correctness. When a retry is triggered by `ConnectionFailed`, the original connection is dead. The retry closure must re-acquire a fresh connection from the pool on each attempt, not reuse a captured `SendRequest` handle. The orchestrator structures the retry closure so that `pool.acquire(host, port)` is called inside the loop, not outside it.

**Termination:**
- After `max_retries` attempts, return the last error with `retries_attempted` count

## 11. Batch Orchestration (`orchestrator.rs`)

This is the heart of the library — the `Downloader` struct and its `download_batch()` method that coordinates everything.

### Public API

```rust
pub struct Downloader {
    pool: Arc<ConnectionPool>,
    dns_cache: Arc<DnsCache>,
    tls_config: Arc<rustls::ClientConfig>,
    config: Arc<Config>,
}

impl Downloader {
    pub fn new(config: Config) -> Self
    pub async fn download_batch(
        &self,
        urls: &[&str],
        output_dir: &Path,
    ) -> Vec<DownloadResult>
}
```

The `Downloader` owns the connection pool, DNS cache, and TLS config. These persist across batch calls, avoiding redundant TCP/TLS setup for sequential batches (the primary usage pattern from Python).

### Orchestration Flow

**Phase 0: Downloader Construction (`Downloader::new`)**

1. Build the TLS config via `build_tls_config()`
2. Create the DNS cache with configured TTL
3. Create the connection pool with TLS config and DNS cache
4. Store everything in `Arc`s for sharing across tasks

**Phase 1: Batch Setup (`download_batch`)**

1. Validate `output_dir` exists and is writable (create if needed via `tokio::fs::create_dir_all`)
2. Create concurrency semaphores: global `Arc<Semaphore>` and per-host `Arc<Mutex<HashMap<String, Arc<Semaphore>>>>` (these are per-batch, not shared across batches)
3. Start the batch timer for summary metrics

**Phase 2: URL Deduplication**

1. Parse all URLs, extracting `(host, port, path)` for each
2. Build an `IndexMap<String, Vec<usize>>` mapping each unique URL to its positions in the input array
3. The download phase processes only unique URLs
4. When assembling results, duplicate positions get cloned results from the canonical download

**Phase 3: Fan-Out**

For each unique URL, spawn a Tokio task that:
1. Acquires the global semaphore permit
2. Acquires the per-host semaphore permit (creating the host semaphore on first access)
3. Calls `with_retry(|| { pool.acquire(host, port) → execute_request(sender, ...) })` — **critically, the connection is acquired inside the retry closure**, not outside it. This ensures a fresh connection is used after a `ConnectionFailed` error.
4. On success: generates the filename (via naming strategy), validates content, writes to disk, optionally writes metadata sidecar
5. Returns a `DownloadResult` tagged with the URL

Use `tokio::task::JoinSet` to manage the spawned tasks. Each task returns `(url, DownloadResult)`.

**Phase 4: Result Assembly**

1. Collect all results from the JoinSet
2. Build a `HashMap<String, DownloadResult>` from unique URL results
3. Map back to input order: for each input URL, clone/take the result from the HashMap
4. **Deduplication contract:** Duplicate URLs share the same `DownloadResult`, including the same `path`. Both entries in the output Vec reference the same file on disk. For `Sequential` naming, the index used is the position of the first occurrence of that URL in the input — duplicates do not get separate sequence numbers. This behavior is documented in the public API.

**Phase 5: Summary (Optional)**

If `config.write_summary` is true, generate `summary.json` in the output directory (see section 13).

### Concurrency Control

Two levels of semaphores provide backpressure:

- **Global semaphore** (`max_concurrent_global`, default 200): Limits total in-flight requests across all hosts. Prevents overwhelming the system.
- **Per-host semaphore** (`max_concurrent_per_host`, default 100): Limits concurrent requests to a single host. Prevents overwhelming individual servers and respects HTTP/2 stream limits.

Both semaphores are acquired before starting a request and released when the request completes (including retries).

### Batch Timeout

If `config.batch_timeout` is `Some(duration)`, wrap the entire fan-out phase in `tokio::time::timeout()`. On timeout, cancel remaining tasks and return results for completed downloads plus `DownloadError::Timeout` for incomplete ones.

### Error Isolation

Each download task is independent. A failure (even a panic) in one task does not affect others. The JoinSet handles this naturally — panicked tasks return a JoinError that we convert to `DownloadError::ConnectionFailed`.

## 12. Output: Naming Strategies (`output/naming.rs`)

### Design

```rust
pub fn generate_filename(
    url: &str,
    index: usize,
    bytes: &[u8],
    strategy: &NamingStrategy,
) -> String
```

### Strategies

**UrlBased:** Extract the last path segment from the URL. Sanitize it (replace non-alphanumeric chars except `.` and `-` with `_`). If the URL has no usable path segment, fall back to a hash of the full URL. Preserve the original file extension.

**Sequential:** Zero-padded index: `001.jpg`, `002.png`, etc. The extension comes from the URL path or, if unavailable, from magic byte detection.

**ContentHash:** SHA-256 of the image bytes, truncated to first 16 hex characters. Extension from URL or magic bytes. Example: `a1b2c3d4e5f6g7h8.jpg`.

**FileHeader:** Detect image format from magic bytes (first 4-8 bytes of content). Map known signatures to extensions:
- `FF D8 FF` → `.jpg`
- `89 50 4E 47` → `.png`
- `47 49 46 38` → `.gif`
- `52 49 46 46 ... 57 45 42 50` → `.webp`
- `00 00 00 ... 66 74 79 70` → `.avif` / `.heic`
- Unknown → `.bin`

Generate a filename from the URL path (like UrlBased) but replace the extension with the detected one.

### Collision Handling

Use `tokio::fs::OpenOptions::new().create_new(true).write(true).open(path)` for atomic file creation. If the open fails with `AlreadyExists`, append a numeric suffix (`image.jpg` → `image_1.jpg` → `image_2.jpg`) and retry. This eliminates the TOCTOU race condition that would occur with a check-then-write approach when 200+ concurrent tasks try to write files simultaneously.

## 13. Output: Content Validation (`output/validation.rs`)

### Design

```rust
pub fn validate_response(
    bytes: &Bytes,
    headers: &HeaderMap,
) -> Result<(), DownloadError>
```

### Checks

1. **Zero-byte rejection:** If `bytes.len() == 0`, return `ValidationFailed("empty response body")`
2. **Content-Length mismatch:** If the response has a `Content-Length` header, compare it to `bytes.len()`. If they differ, return `ValidationFailed("content-length mismatch: expected {expected}, got {actual}")`
3. **Truncation detection:** This is implicitly handled — if the connection closes before all bytes are received, hyper returns an error during body collection, which surfaces as a `ConnectionFailed` error

Validation runs after the body is fully collected but before writing to disk.

## 14. Output: File Writing (`output/writer.rs`)

### Design

```rust
pub async fn write_image(
    bytes: &Bytes,
    path: &Path,
) -> Result<(), DownloadError>
```

### Implementation

Use `tokio::fs::write()` for simplicity. Since images are <500kB and the body is already collected into a `Bytes` buffer, a single write call is efficient. Map I/O errors to `DownloadError::WriteError`.

The parent directory is created once in `orchestrator.rs` at batch start, so individual writes don't need to check directory existence.

## 15. Output: Metadata Sidecar (`output/metadata.rs`)

When `config.write_metadata` is true, write a `.json` file alongside each image.

### Schema

```rust
#[derive(Serialize)]
struct FileMetadata {
    url: String,
    filename: String,
    size_bytes: u64,
    content_hash: Option<String>,  // SHA-256 hex (computed when metadata enabled)
    content_type: Option<String>,  // From Content-Type header
    elapsed_ms: f64,
    downloaded_at: String,  // ISO 8601 timestamp via chrono::Utc::now()
    headers: HashMap<String, String>,  // Selected response headers
}
```

The sidecar filename is the image filename with `.json` appended: `image.jpg.json`.

Serialize with `serde_json::to_string_pretty()` and write via `tokio::fs::write()`.

## 16. Output: Batch Summary (`output/summary.rs`)

When `config.write_summary` is true, write `summary.json` in the output directory after all downloads complete.

### Schema

```rust
#[derive(Serialize)]
struct BatchSummary {
    config: Config,
    total_urls: usize,
    unique_urls: usize,
    successful: usize,
    failed: usize,
    total_bytes: u64,
    total_elapsed_ms: f64,
    per_host_stats: HashMap<String, HostStats>,
    results: Vec<ResultSummary>,
}

#[derive(Serialize)]
struct HostStats {
    requests: usize,
    successful: usize,
    failed: usize,
    total_bytes: u64,
    avg_elapsed_ms: f64,
}
```

The summary includes the config used (via Config's Serialize), aggregate statistics, per-host breakdowns, and a compact per-URL result log.

## 17. Tracing Instrumentation

### Strategy

Use the `tracing` crate for structured, span-based instrumentation. The library does NOT configure a subscriber — callers (Python bindings, tests) set up their own subscriber.

### Span Hierarchy

- **batch span:** `tracing::info_span!("download_batch", urls = urls.len())` — wraps the entire batch
  - **download span:** `tracing::info_span!("download", url = %url)` — per-URL download
    - **dns span:** `tracing::debug_span!("dns_resolve", host = %host)` — DNS resolution
    - **connect span:** `tracing::debug_span!("connect", host = %host, port = %port)` — TCP + TLS
    - **request span:** `tracing::debug_span!("http_request", method = "GET")` — HTTP request/response
    - **write span:** `tracing::debug_span!("write_file", path = %path)` — file write

### Events

- `tracing::info!` for batch start/complete, per-download success
- `tracing::warn!` for retryable errors, HTTP/1.1 fallback
- `tracing::error!` for permanent failures
- `tracing::debug!` for connection pool state, DNS cache hits/misses

## 18. Public API (`lib.rs`)

The `lib.rs` file re-exports the public API surface:

```rust
pub use config::{Config, NamingStrategy};
pub use types::{DownloadResult, DownloadOutcome, DownloadError};
pub use orchestrator::Downloader;
```

All internal modules (`dns`, `tls`, `pool`, `transport`, `retry`, `output`) are private. Only the types needed by callers are exposed. The `Downloader` struct is the main entry point — callers create one with `Downloader::new(config)` and reuse it across batch calls.

## 19. Implementation Order

The modules should be implemented in dependency order:

1. **Types and Config** (`types.rs`, `config.rs`) — no dependencies, needed by everything
2. **DNS Cache** (`dns.rs`) — standalone, needed by pool
3. **TLS Config** (`tls.rs`) — standalone, needed by pool
4. **Output: Naming** (`output/naming.rs`) — standalone utility
5. **Output: Validation** (`output/validation.rs`) — standalone utility
6. **Output: Writer** (`output/writer.rs`) — simple async file I/O
7. **Output: Metadata** (`output/metadata.rs`) — depends on types
8. **Output: Summary** (`output/summary.rs`) — depends on types
9. **Retry Logic** (`retry.rs`) — standalone async wrapper
10. **Transport** (`transport.rs`) — depends on types, uses hyper/http
11. **Connection Pool** (`pool.rs`) — depends on dns, tls, transport
12. **Orchestrator** (`orchestrator.rs`) — depends on everything above
13. **Lib.rs** — re-exports, integration tests

## 20. Testing Strategy

### Unit Tests (inline `#[cfg(test)]`)

- **config.rs:** Default values are correct, all fields accessible
- **dns.rs:** Cache hit returns immediately, cache miss triggers resolve, TTL expiry works
- **tls.rs:** Config has correct ALPN protocols, uses webpki-roots
- **naming.rs:** Each strategy produces correct filenames, collision handling works, edge cases (no extension, special characters, empty path)
- **validation.rs:** Zero-byte rejection, content-length mismatch detection, valid content passes
- **retry.rs:** Retryable errors are retried, non-retryable errors fail immediately, backoff delays increase, max retries respected

### Integration Tests (`tests/` directory)

- **Full batch download against wiremock:** Start a wiremock server, configure mock responses, run `download_batch()`, verify files are written correctly
- **HTTP/2 multiplexing:** Use an in-process hyper HTTP/2 server (not wiremock, which only supports HTTP/1.1) to verify multiplexing behavior. Build a simple `hyper::server` with HTTP/2 enabled that counts concurrent streams.
- **HTTP/1.1 fallback:** Use wiremock (HTTP/1.1 only) to verify the fallback path works correctly
- **Retry behavior:** Mock 429 → 200 sequence, verify retry succeeds
- **Redirect following:** Mock 302 → 200 chain, verify redirect is followed and final content is saved
- **Error handling:** Mock various failure modes (500, timeout, connection close), verify correct error types
- **Deduplication:** Batch with duplicate URLs, verify single download and correct result mapping
- **Naming strategies:** Test each strategy produces expected filenames
- **Metadata and summary:** Enable sidecar writing, verify JSON structure
- **Batch timeout:** Set a short timeout, mock slow responses, verify partial results
- **Downloader reuse:** Create a Downloader, run two batches, verify the second batch reuses connections

### Test Utilities

- Use `#[tokio::test]` for all async tests
- `wiremock::MockServer` for HTTP/1.1 mock server
- In-process `hyper` HTTP/2 server for multiplexing tests
- `tempfile::TempDir` for isolated output directories
- `tracing-subscriber` with `EnvFilter` in tests for debugging

## 21. Edge Cases and Invariants

- **Empty URL list:** `download_batch(&[], ...)` returns an empty `Vec` immediately
- **All URLs fail:** Returns a `Vec` of all `Failure` outcomes — no panic, no abort
- **Output directory doesn't exist:** Create it with `create_dir_all` at batch start
- **Invalid URLs:** Return `DownloadError::ConnectionFailed` with parse error details — don't panic
- **Very long filenames:** Truncate generated filenames to 200 characters (filesystem limit consideration)
- **Non-image content:** The library doesn't enforce image-only content — it downloads whatever the URL serves. "Image" is a naming convention, not a constraint.
- **Concurrent batches:** The `Downloader` struct shares its connection pool and DNS cache across batches. Multiple concurrent `download_batch()` calls on the same `Downloader` are safe — the pool is protected by Mutex and semaphores provide backpressure. Sequential batch calls benefit from connection reuse.
- **Peak memory:** Worst case is `max_concurrent_global * max_image_size` bytes in-flight (e.g. 200 * 500KB = 100MB). This is acceptable for the stated use case but should be noted for callers tuning `max_concurrent_global`.
