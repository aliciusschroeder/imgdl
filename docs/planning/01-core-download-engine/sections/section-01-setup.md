Now I have all the context needed. Let me produce the section content.

# Section 01: Project Setup -- Types, Config, and Module Structure

## Overview

This section establishes the foundation for the entire `imgdl_core` crate. It covers:

1. Adding all dependencies to `crates/core/Cargo.toml`
2. Creating the module file structure
3. Implementing `Config` and `NamingStrategy` in `config.rs`
4. Implementing `DownloadResult`, `DownloadOutcome`, and `DownloadError` in `types.rs`
5. Setting up `lib.rs` with module declarations and public re-exports

Every subsequent section depends on this one. No other sections need to be completed first.

## Test Command

```
cd /home/alec/github-projects/project-m/rust/dl-images/crates/core && cargo test
```

---

## Tests (Write First)

All tests for this section are inline unit tests within their respective modules. Write these before implementing the structs and enums they exercise.

### Tests for `config.rs`

Place these inside `#[cfg(test)] mod tests { ... }` at the bottom of `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/config.rs`.

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use std::time::Duration;

    #[test]
    fn test_config_default_values() {
        let config = Config::default();
        assert_eq!(config.stream_window_size, 524_288);
        assert_eq!(config.connections_per_host, 1);
        assert_eq!(config.dns_cache_ttl, Duration::from_secs(300));
        assert_eq!(config.user_agent, "imgdl/0.1");
        assert_eq!(config.max_redirects, 5);
        assert_eq!(config.max_concurrent_global, 200);
        assert_eq!(config.max_concurrent_per_host, 100);
        assert_eq!(config.max_retries, 3);
        assert_eq!(config.retry_base_delay, Duration::from_millis(100));
        assert_eq!(config.connect_timeout, Duration::from_secs(10));
        assert_eq!(config.request_timeout, Duration::from_secs(30));
        assert!(config.batch_timeout.is_none());
        assert_eq!(config.naming_strategy, NamingStrategy::UrlBased);
        assert!(!config.write_metadata);
        assert!(!config.write_summary);
    }

    #[test]
    fn test_config_fields_are_publicly_modifiable() {
        let mut config = Config::default();
        config.max_retries = 5;
        config.connections_per_host = 4;
        config.batch_timeout = Some(Duration::from_secs(60));
        assert_eq!(config.max_retries, 5);
        assert_eq!(config.connections_per_host, 4);
        assert_eq!(config.batch_timeout, Some(Duration::from_secs(60)));
    }

    #[test]
    fn test_config_implements_clone_debug_serialize() {
        let config = Config::default();
        let cloned = config.clone();
        let debug_str = format!("{:?}", cloned);
        assert!(!debug_str.is_empty());
        let json = serde_json::to_string(&config).unwrap();
        assert!(json.contains("stream_window_size"));
    }

    #[test]
    fn test_naming_strategy_default_is_url_based() {
        assert_eq!(NamingStrategy::default(), NamingStrategy::UrlBased);
    }

    #[test]
    fn test_naming_strategy_implements_required_traits() {
        let strategy = NamingStrategy::ContentHash;
        let cloned = strategy.clone();
        let debug_str = format!("{:?}", cloned);
        assert!(!debug_str.is_empty());
        let json = serde_json::to_string(&strategy).unwrap();
        assert!(json.contains("ContentHash"));
        assert_eq!(strategy, NamingStrategy::ContentHash);
    }
}
```

### Tests for `types.rs`

Place these inside `#[cfg(test)] mod tests { ... }` at the bottom of `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/types.rs`.

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use std::path::PathBuf;
    use std::time::Duration;

    #[test]
    fn test_download_error_display_all_variants() {
        let cases = vec![
            (
                DownloadError::HttpStatus { code: 404, message: "Not Found".into() },
                "HTTP error 404: Not Found",
            ),
            (DownloadError::Timeout, "request timed out"),
            (
                DownloadError::ConnectionFailed("reset".into()),
                "connection failed: reset",
            ),
            (
                DownloadError::TlsError("bad cert".into()),
                "TLS error: bad cert",
            ),
            (
                DownloadError::WriteError("permission denied".into()),
                "write error: permission denied",
            ),
            (
                DownloadError::ValidationFailed("empty response body".into()),
                "validation failed: empty response body",
            ),
            (
                DownloadError::DnsResolutionFailed("NXDOMAIN".into()),
                "DNS resolution failed: NXDOMAIN",
            ),
            (
                DownloadError::TooManyRedirects("exceeded 5 hops".into()),
                "too many redirects: exceeded 5 hops",
            ),
        ];
        for (error, expected_substring) in cases {
            let display = format!("{}", error);
            assert!(
                display.contains(expected_substring),
                "Expected '{}' to contain '{}'",
                display,
                expected_substring
            );
        }
    }

    #[test]
    fn test_download_error_implements_std_error() {
        let error: Box<dyn std::error::Error> =
            Box::new(DownloadError::Timeout);
        assert!(!error.to_string().is_empty());
    }

    #[test]
    fn test_result_types_implement_debug_clone_serialize() {
        let result = DownloadResult {
            url: "https://example.com/img.jpg".to_string(),
            outcome: DownloadOutcome::Success {
                path: PathBuf::from("/tmp/img.jpg"),
                size_bytes: 1024,
                content_hash: None,
                elapsed: Duration::from_millis(100),
            },
        };
        let cloned = result.clone();
        let debug = format!("{:?}", cloned);
        assert!(!debug.is_empty());
        let json = serde_json::to_string(&result).unwrap();
        assert!(json.contains("example.com"));
    }

    #[test]
    fn test_success_with_content_hash_none_serializes() {
        let outcome = DownloadOutcome::Success {
            path: PathBuf::from("/tmp/a.jpg"),
            size_bytes: 512,
            content_hash: None,
            elapsed: Duration::from_millis(50),
        };
        let json = serde_json::to_string(&outcome).unwrap();
        assert!(json.contains("null") || json.contains("content_hash"));
    }

    #[test]
    fn test_success_with_content_hash_some_serializes() {
        let outcome = DownloadOutcome::Success {
            path: PathBuf::from("/tmp/a.jpg"),
            size_bytes: 512,
            content_hash: Some("abc123".to_string()),
            elapsed: Duration::from_millis(50),
        };
        let json = serde_json::to_string(&outcome).unwrap();
        assert!(json.contains("abc123"));
    }
}
```

---

## Implementation Details

### Step 1: Update `crates/core/Cargo.toml`

**File:** `/home/alec/github-projects/project-m/rust/dl-images/crates/core/Cargo.toml`

Replace the entire contents of the file. The existing placeholder dependencies should be removed. The full dependency list is required even though this section only implements `config.rs` and `types.rs` -- having all dependencies declared now prevents compilation errors in later sections when modules are added.

```toml
[package]
name = "imgdl_core"
version = "0.1.0"
edition = "2021"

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

Key notes:
- `hyper` 1.x requires all three features: `"client"`, `"http1"`, `"http2"`.
- `rustls` uses `default-features = false` with explicit `"ring"` and `"tls12"` features.
- `chrono` uses `default-features = false` with `"clock"` to minimize footprint.
- `sha2` is for content-hash naming strategy (SHA-256 of image bytes).
- `indexmap` is for URL deduplication while preserving insertion order.
- `serde_json` is in `[dependencies]` (not dev-dependencies) because metadata and summary output use it at runtime.

### Step 2: Create the Module File Structure

Create the following directory and file tree under `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/`. Each file should initially contain only a comment describing its purpose. The actual implementations are filled in by this section (for `config.rs`, `types.rs`, `lib.rs`) and by later sections (for all other modules).

```
crates/core/src/
  lib.rs              -- Public API: re-exports + module declarations
  config.rs           -- Config struct, NamingStrategy enum, defaults
  types.rs            -- DownloadResult, DownloadOutcome, DownloadError
  dns.rs              -- Async DNS resolver with cache (section-02)
  tls.rs              -- rustls ClientConfig factory (section-03)
  pool.rs             -- Per-host connection pool (section-05)
  transport.rs        -- Single request execution (section-06)
  retry.rs            -- Exponential backoff retry wrapper (section-06)
  orchestrator.rs     -- Batch coordination, Downloader struct (section-07)
  output/
    mod.rs            -- Output module entry point
    naming.rs         -- Filename generation strategies (section-04)
    validation.rs     -- Content validation checks (section-04)
    writer.rs         -- Async file writing (section-04)
    metadata.rs       -- Per-file JSON sidecar generation (section-04)
    summary.rs        -- Batch summary.json generation (section-04)
```

For modules not implemented in this section, create them as empty stubs. For example, `dns.rs` should contain:

```rust
// DNS cache implementation -- see section-02-dns
```

The `output/mod.rs` file should declare its submodules:

```rust
pub mod naming;
pub mod validation;
pub mod writer;
pub mod metadata;
pub mod summary;
```

### Step 3: Implement `config.rs`

**File:** `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/config.rs`

This file defines the `Config` struct and `NamingStrategy` enum.

**`NamingStrategy` enum:**

```rust
/// Strategy for generating output filenames for downloaded images.
#[derive(Debug, Clone, PartialEq, Serialize)]
pub enum NamingStrategy {
    /// Extract filename from the URL path segment. Sanitize special characters.
    UrlBased,
    /// Zero-padded sequential index: 001.jpg, 002.png, etc.
    Sequential,
    /// SHA-256 hash of image bytes, truncated to 16 hex characters.
    ContentHash,
    /// Detect image format from magic bytes and use detected extension.
    FileHeader,
}
```

Implement `Default` for `NamingStrategy` returning `UrlBased`.

**`Config` struct:**

A flat struct with all tunable parameters. All fields are `pub`. The struct derives `Clone`, `Debug`, and `Serialize`.

Fields and their default values:

| Field | Type | Default |
|-------|------|---------|
| `stream_window_size` | `u32` | `524_288` (512KB) |
| `connections_per_host` | `usize` | `1` |
| `dns_cache_ttl` | `Duration` | `300s` |
| `user_agent` | `String` | `"imgdl/0.1"` |
| `max_redirects` | `u8` | `5` |
| `max_concurrent_global` | `usize` | `200` |
| `max_concurrent_per_host` | `usize` | `100` |
| `max_retries` | `u32` | `3` |
| `retry_base_delay` | `Duration` | `100ms` |
| `connect_timeout` | `Duration` | `10s` |
| `request_timeout` | `Duration` | `30s` |
| `batch_timeout` | `Option<Duration>` | `None` |
| `naming_strategy` | `NamingStrategy` | `NamingStrategy::UrlBased` |
| `write_metadata` | `bool` | `false` |
| `write_summary` | `bool` | `false` |

Implement `Default` for `Config` providing all values from the table above. The `Serialize` derive on `Config` is needed for the batch summary output (section-04) which includes the config in `summary.json`.

Required imports:
```rust
use std::time::Duration;
use serde::Serialize;
```

### Step 4: Implement `types.rs`

**File:** `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/types.rs`

This file defines the result types returned by `download_batch()`.

**`DownloadResult`:**

```rust
/// Result of downloading a single URL.
#[derive(Debug, Clone, Serialize)]
pub struct DownloadResult {
    pub url: String,
    pub outcome: DownloadOutcome,
}
```

**`DownloadOutcome`:**

```rust
/// The outcome of a download attempt -- either success with file info, or failure with error details.
#[derive(Debug, Clone, Serialize)]
pub enum DownloadOutcome {
    Success {
        path: PathBuf,
        size_bytes: u64,
        /// SHA-256 hex string. Only computed when naming strategy is ContentHash,
        /// or when write_metadata/write_summary is enabled.
        content_hash: Option<String>,
        elapsed: Duration,
    },
    Failure {
        error: DownloadError,
        elapsed: Duration,
        retries_attempted: u32,
    },
}
```

**`DownloadError`:**

```rust
/// All possible failure modes for a download.
#[derive(Debug, Clone, Serialize)]
pub enum DownloadError {
    /// Non-success HTTP status after exhausting retries for transient codes.
    HttpStatus { code: u16, message: String },
    /// Request or connect timeout.
    Timeout,
    /// TCP or HTTP/2 handshake failure.
    ConnectionFailed(String),
    /// TLS handshake or certificate error.
    TlsError(String),
    /// Filesystem write failure.
    WriteError(String),
    /// Content-length mismatch, zero-byte response, or truncation.
    ValidationFailed(String),
    /// Hostname resolution failure.
    DnsResolutionFailed(String),
    /// Exceeded max redirect hops.
    TooManyRedirects(String),
}
```

Implement `std::fmt::Display` for `DownloadError`. Each variant should produce a human-readable message:

- `HttpStatus` -> `"HTTP error {code}: {message}"`
- `Timeout` -> `"request timed out"`
- `ConnectionFailed(msg)` -> `"connection failed: {msg}"`
- `TlsError(msg)` -> `"TLS error: {msg}"`
- `WriteError(msg)` -> `"write error: {msg}"`
- `ValidationFailed(msg)` -> `"validation failed: {msg}"`
- `DnsResolutionFailed(msg)` -> `"DNS resolution failed: {msg}"`
- `TooManyRedirects(msg)` -> `"too many redirects: {msg}"`

Implement `std::error::Error` for `DownloadError` (empty impl block is sufficient since `Display` and `Debug` are already derived/implemented).

Required imports:
```rust
use std::path::PathBuf;
use std::time::Duration;
use std::fmt;
use serde::Serialize;
```

### Step 5: Update `lib.rs`

**File:** `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/lib.rs`

Replace the existing placeholder content entirely. The file should:

1. Declare all modules (both implemented and stub)
2. Re-export the public API types

```rust
pub mod config;
pub mod types;
mod dns;
mod tls;
mod pool;
mod transport;
mod retry;
mod orchestrator;
mod output;

// Public API re-exports
pub use config::{Config, NamingStrategy};
pub use types::{DownloadResult, DownloadOutcome, DownloadError};
// The Downloader re-export will be added in section-07 when orchestrator.rs is implemented:
// pub use orchestrator::Downloader;
```

Note: `config` and `types` are `pub mod` because their types are re-exported. All other modules are `mod` (private) -- their internals are not part of the public API. The `Downloader` re-export from `orchestrator` is commented out until that module is implemented in section-07.

---

## Files Changed Summary

| File | Action |
|------|--------|
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/Cargo.toml` | Replace contents with full dependency list |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/lib.rs` | Replace contents with module declarations and re-exports |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/config.rs` | Create: Config struct, NamingStrategy enum, defaults, tests |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/types.rs` | Create: DownloadResult, DownloadOutcome, DownloadError, Display/Error impls, tests |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/dns.rs` | Create: empty stub |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/tls.rs` | Create: empty stub |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/pool.rs` | Create: empty stub |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/transport.rs` | Create: empty stub |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/retry.rs` | Create: empty stub |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/orchestrator.rs` | Create: empty stub |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/output/mod.rs` | Create: submodule declarations |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/output/naming.rs` | Create: empty stub |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/output/validation.rs` | Create: empty stub |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/output/writer.rs` | Create: empty stub |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/output/metadata.rs` | Create: empty stub |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/output/summary.rs` | Create: empty stub |

## Verification

After implementing this section, running `cd /home/alec/github-projects/project-m/rust/dl-images/crates/core && cargo test` should:

1. Compile successfully with all dependencies resolved
2. Pass all tests in `config::tests` (5 tests)
3. Pass all tests in `types::tests` (5 tests)

The total expected test count is 10, all passing. The stub modules should compile without errors (they contain no code, just comments).

---

## Implementation Notes

**Status:** Completed

**Deviations from plan:**
- `webpki-roots` dependency was updated from `"0.26"` to `"1"` by the project linter. Version 1.0 is the correct choice for the `rustls 0.23` / `tokio-rustls 0.26` ecosystem. Section-03-tls should use the v1.0 API (`TLS_SERVER_ROOTS` as `&[TrustAnchor]`).

**Test results:** 10/10 tests passing (5 config, 5 types).

**All 16 files created as planned.** No additional files needed.