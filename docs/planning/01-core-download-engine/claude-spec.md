# Core Download Engine — Complete Specification

## Overview

Build `imgdl_core` — the foundational Rust library crate implementing a high-performance HTTP/2 image downloader. Downloads 100-500 small (<500kB) images per batch from ~10 hosts, writing results to the local filesystem. The library runs in gVisor-sandboxed containers on Modal and is consumed by PyO3 Python bindings.

## Project Context

- **Workspace:** Cargo workspace at `rust/dl-images/` with three crates: `core`, `python`, `wasm`
- **Current state:** Scaffolding only — placeholder functions, no real implementation
- **Build tooling:** Makefile, maturin (Python), wasm-pack (WASM), `uv` for Python venv
- **Release profile:** `opt-level = "s"` + `lto = true` (size-optimized for containers)
- **This spec covers:** `crates/core` only. Python/WASM bindings are separate planning units.

## Architecture

Three tightly integrated layers within a single crate:

### 1. Transport Layer

**HTTP client via hyper (direct):**
- Use `hyper::client::conn::http2::handshake()` directly (not reqwest, not hyper-rustls connector) for full control over connection lifecycle, flow control, and multiplexing
- Clone `SendRequest` handles across Tokio tasks for concurrent downloads on a single connection
- Spawn the `Connection` future as a background Tokio task (required for frame processing)
- Builder configuration: `adaptive_window(true)`, `keep_alive_interval(10s)` (critical for gVisor EPOLLHUP workaround)

**TLS via rustls:**
- Manual `rustls::ClientConfig` with ALPN protocols: `["h2", "http/1.1"]` for HTTP/2 preferred with HTTP/1.1 fallback
- Certificate roots: `webpki-roots` (static Mozilla CA embedding — no filesystem access, ideal for gVisor)
- Crypto backend: `ring` (pure Rust, simpler builds)
- Wrap TCP streams with `tokio-rustls::TlsConnector`

**Protocol negotiation:**
- Full ALPN negotiation — HTTP/2 preferred, transparent fallback to HTTP/1.1
- After TLS handshake, check negotiated protocol to determine which hyper handshake to use (http2 vs http1)

**DNS caching:**
- Use `tokio::net::lookup_host()` for initial async resolution
- Cache results in `HashMap<String, (Vec<SocketAddr>, Instant)>` with configurable TTL
- Simple and sufficient for ~10 hosts

**Connection pooling:**
- Configurable connections-per-host (default: 1, max: N)
- Auto-scale: open additional connections when `current_max_send_streams()` is reached
- Key insight: gVisor netstack limits per-connection throughput, so multiple connections can improve throughput significantly
- Pool keyed by `(host, port)` tuple

### 2. Orchestration Layer

**Batch download function:**
- Core public API: `async fn download_batch(urls, output_dir, config) -> Vec<DownloadResult>`
- Returns `Vec<DownloadResult>` only when entire batch completes (no streaming progress)
- Results are ordered to match input URL order

**URL deduplication:**
- Deduplicate URLs within a batch — download each unique URL once
- Duplicate entries in the input share the same result in the output

**Concurrency control:**
- Global semaphore limiting total concurrent requests across all hosts
- Per-host semaphore limiting concurrent requests per host (e.g. 50-100 streams)
- Configurable pipeline depth (global and per-host)

**Retry policy:**
- Retry transient errors: HTTP 429, 503, timeouts, connection resets
- Do NOT retry client errors (4xx except 429) or permanent failures
- Exponential backoff with jitter, configurable max attempts (default: 3)

**Error handling:**
- Per-URL error reporting — failed downloads do not abort the batch
- Error categories: HTTP status errors, timeouts, connection failures, TLS errors, write errors, validation errors

### 3. Output Layer

**Filesystem writing:**
- Write downloaded image bytes to a specified output directory
- Async file I/O via `tokio::fs`

**Naming strategies (configurable via `NamingStrategy` enum):**
- `UrlBased` — derive filename from URL path
- `Sequential` — numbered files (001.jpg, 002.jpg, ...)
- `ContentHash` — hash of image bytes as filename
- `FileHeader` — infer extension from magic bytes (first few bytes of content)

**Content validation (basic):**
- Verify `Content-Length` header matches received bytes (if header present)
- Reject zero-byte responses
- Detect truncated downloads (connection closed before expected bytes received)

**Per-file metadata (optional):**
- Write `.json` sidecar per image with: URL, response headers, content hash, byte count, timing, naming info

**Summary.json (optional):**
- Batch summary with: configuration used, performance metrics (total time, per-host stats), per-file success/failure logs

## Configuration

```rust
pub struct Config {
    // Transport
    pub buffer_size: usize,                    // Pre-allocated download buffer (default: 512KB)
    pub connections_per_host: usize,            // HTTP/2 connections per host (default: 1, auto-scales)
    pub dns_cache_ttl: Duration,               // DNS cache TTL (default: 300s)

    // Concurrency
    pub max_concurrent_global: usize,          // Global pipeline depth (default: 200)
    pub max_concurrent_per_host: usize,        // Per-host concurrent requests (default: 100)

    // Retry
    pub max_retries: u32,                      // Retry attempts for transient errors (default: 3)
    pub retry_base_delay: Duration,            // Base delay for exponential backoff (default: 100ms)

    // Timeouts
    pub connect_timeout: Duration,             // TCP + TLS handshake (default: 10s)
    pub request_timeout: Duration,             // Per-request timeout (default: 30s)
    pub batch_timeout: Option<Duration>,       // Total batch timeout (default: None)

    // Output
    pub naming_strategy: NamingStrategy,       // File naming (default: UrlBased)
    pub write_metadata: bool,                  // Per-file .json sidecar (default: false)
    pub write_summary: bool,                   // Batch summary.json (default: false)
}
```

Builder pattern or `Default` impl with sensible defaults for all fields.

## Public API Surface

```rust
// Configuration
pub struct Config { /* see above */ }
impl Default for Config { /* sensible defaults */ }

// Naming strategy
pub enum NamingStrategy {
    UrlBased,
    Sequential,
    ContentHash,
    FileHeader,
}

// Per-URL result
pub struct DownloadResult {
    pub url: String,
    pub outcome: DownloadOutcome,
}

pub enum DownloadOutcome {
    Success {
        path: PathBuf,
        size_bytes: u64,
        content_hash: String,
        elapsed: Duration,
    },
    Failure {
        error: DownloadError,
        elapsed: Duration,
        retries_attempted: u32,
    },
}

// Error types
pub enum DownloadError {
    HttpStatus { code: u16, message: String },
    Timeout,
    ConnectionFailed(String),
    TlsError(String),
    WriteError(String),
    ValidationFailed(String),
    DnsResolutionFailed(String),
}

// Main API
pub async fn download_batch(
    urls: &[&str],
    output_dir: &Path,
    config: &Config,
) -> Vec<DownloadResult>
```

## Dependencies

```toml
[dependencies]
hyper = { version = "1", features = ["client", "http2"] }
hyper-util = { version = "0.1", features = ["tokio", "http2"] }
http = "1"
http-body-util = "0.1"
bytes = "1"
tokio = { version = "1", features = ["full"] }
tokio-rustls = "0.26"
rustls = { version = "0.23", default-features = false, features = ["ring", "tls12"] }
rustls-pki-types = "1"
webpki-roots = "0.26"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
tracing = "0.1"
```

## Key Constraints

- **gVisor (Modal):** epoll-based Tokio only. No io_uring. No `tokio-uring`. Use HTTP/2 keep-alive PINGs to detect dead connections (EPOLLHUP bug workaround). Use `webpki-roots` to avoid filesystem cert access.
- **Memory efficiency:** Pre-allocate buffers, minimize copying. For small images (<500kB), collecting full body is acceptable. Stream chunks for larger payloads.
- **Throughput focus:** Optimize for many small concurrent requests via HTTP/2 multiplexing, not large file transfer speed.
- **~10 hosts:** Connection pool and DNS cache target a small number of hosts.
- **Batch size:** 100-500 images per batch.
- **Tracing:** Instrument with `tracing` crate — span-per-request, caller configures subscriber.
