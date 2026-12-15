# Usage Guide: imgdl_core

## Quick Start

Add `imgdl_core` as a dependency:

```toml
[dependencies]
imgdl_core = { path = "crates/core" }
tokio = { version = "1", features = ["full"] }
```

### Basic Download

```rust
use imgdl_core::{Config, Downloader};
use std::path::Path;

#[tokio::main]
async fn main() {
    let config = Config::default();
    let downloader = Downloader::new(config);

    let urls = &[
        "https://example.com/image1.jpg",
        "https://example.com/image2.png",
    ];

    let results = downloader.download_batch(urls, Path::new("./output")).await;

    for result in &results {
        match &result.outcome {
            imgdl_core::DownloadOutcome::Success { path, size_bytes, .. } => {
                println!("Downloaded {} -> {} ({} bytes)", result.url, path.display(), size_bytes);
            }
            imgdl_core::DownloadOutcome::Failure { error, retries_attempted, .. } => {
                println!("Failed {} after {} retries: {}", result.url, retries_attempted, error);
            }
        }
    }
}
```

### Custom Configuration

```rust
use imgdl_core::{Config, NamingStrategy, Downloader};
use std::time::Duration;

let mut config = Config::default();
config.naming_strategy = NamingStrategy::ContentHash;
config.write_metadata = true;
config.write_summary = true;
config.max_retries = 5;
config.retry_base_delay = Duration::from_millis(200);
config.batch_timeout = Some(Duration::from_secs(60));
config.connections_per_host = 4;

let downloader = Downloader::new(config);
```

## Configuration Reference

| Field | Default | Description |
|-------|---------|-------------|
| `naming_strategy` | `UrlBased` | How output files are named |
| `connections_per_host` | `1` | Max TCP connections per host |
| `max_concurrent_global` | `200` | Global concurrency limit |
| `max_concurrent_per_host` | `100` | Per-host concurrency limit |
| `max_retries` | `3` | Retries for transient errors (429, 503, timeout, connection failure) |
| `retry_base_delay` | `100ms` | Base delay for exponential backoff |
| `connect_timeout` | `10s` | TCP connect timeout |
| `request_timeout` | `30s` | Per-request timeout |
| `batch_timeout` | `None` | Overall batch timeout |
| `max_redirects` | `5` | Max redirect hops |
| `write_metadata` | `false` | Write JSON sidecar per downloaded file |
| `write_summary` | `false` | Write summary.json after batch |
| `dns_cache_ttl` | `300s` | DNS resolution cache TTL |
| `stream_window_size` | `524288` | HTTP/2 stream window size |
| `user_agent` | `"imgdl/0.1"` | User-Agent header |

## Naming Strategies

| Strategy | Output | Example |
|----------|--------|---------|
| `UrlBased` | Filename from URL path | `photo.jpg` |
| `Sequential` | Zero-padded index | `000.jpg`, `001.png` |
| `ContentHash` | SHA-256 prefix (16 hex chars) | `b94d27b99393..jpg` |
| `FileHeader` | Detected from magic bytes | `photo.png` (even if URL says .jpg) |

## Downloader Reuse

The `Downloader` owns a connection pool and DNS cache. Reuse it across batches for connection reuse:

```rust
let downloader = Downloader::new(Config::default());

// First batch - establishes connections
let r1 = downloader.download_batch(&batch1, output).await;

// Second batch - reuses connections (faster)
let r2 = downloader.download_batch(&batch2, output).await;
```

## Public API

| Type | Purpose |
|------|---------|
| `Config` | All configuration options |
| `NamingStrategy` | Enum: `UrlBased`, `Sequential`, `ContentHash`, `FileHeader` |
| `Downloader` | Main entry point. `new(Config)` + `download_batch(&[&str], &Path)` |
| `DownloadResult` | Per-URL result with `.url` and `.outcome` |
| `DownloadOutcome` | `Success { path, size_bytes, content_hash, elapsed }` or `Failure { error, elapsed, retries_attempted }` |
| `DownloadError` | `HttpStatus`, `Timeout`, `ConnectionFailed`, `TlsError`, `WriteError`, `ValidationFailed`, `DnsResolutionFailed`, `TooManyRedirects` |

## Running Tests

```bash
cd crates/core && cargo test
```

To run only integration tests:

```bash
cd crates/core && cargo test --test integration
```

## File Structure

```
crates/core/
├── Cargo.toml
├── src/
│   ├── lib.rs              # Module declarations and public re-exports
│   ├── config.rs           # Config, NamingStrategy
│   ├── types.rs            # DownloadResult, DownloadOutcome, DownloadError
│   ├── dns.rs              # DNS cache with TTL
│   ├── tls.rs              # TLS configuration (webpki-roots, ALPN h2/http1.1)
│   ├── pool.rs             # Connection pool (HTTP/1.1 + HTTP/2)
│   ├── transport.rs        # HTTP request execution, redirect handling
│   ├── retry.rs            # Retry logic with exponential backoff
│   ├── orchestrator.rs     # Downloader struct, batch orchestration
│   └── output/
│       ├── mod.rs
│       ├── naming.rs       # Filename generation strategies
│       ├── validation.rs   # Response validation
│       ├── writer.rs       # File writing
│       ├── metadata.rs     # JSON sidecar metadata
│       └── summary.rs      # Batch summary JSON
└── tests/
    ├── integration.rs      # 22 end-to-end integration tests
    └── helpers/
        └── mod.rs          # Test utilities (fake images, mock helpers)
```
