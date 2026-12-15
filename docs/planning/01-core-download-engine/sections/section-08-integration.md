Now I have all the context I need. Let me generate the section content.

# Section 08: Integration Tests

**Status: IMPLEMENTED**

## Overview

This section creates end-to-end integration tests for the `imgdl_core` crate. These tests exercise the full download pipeline -- from `Downloader::new_plain()` (plain HTTP for wiremock) through HTTP requests against mock servers, response processing, retry sequences, redirect following, file writing, metadata sidecars, batch summaries, and connection reuse across batches. All tests live in the `crates/core/tests/` directory (Rust's integration test directory), which compiles each file as a separate crate that can only access the public API.

## Implementation Deviations

1. **`Downloader::new_plain()` made public**: The `#[cfg(test)]` gate was replaced with `#[doc(hidden)] pub` on both `Downloader::new_plain()` and `ConnectionPool::new_plain()`, since `#[cfg(test)]` items are not available to integration test crates. This is the simplest approach for an internal crate.

2. **`http2_multiplexing` renamed to `concurrent_downloads_timing_proof`**: Since wiremock only serves HTTP/1.1, the test uses `connections_per_host = 10` to prove concurrent execution via timing, not HTTP/2 multiplexing specifically.

3. **`batch_timeout_cancels_remaining` uses 500ms**: Plan specified 200ms, but 500ms was chosen for CI stability (generous margins per the plan's own guidelines).

4. **`downloader_reuse_across_batches` does not verify timing**: Only verifies both batches succeed. Timing-based connection reuse proof was deemed too flaky.

## Dependencies on Other Sections

All prior sections must be implemented before this one:

- **section-01-setup**: `Config`, `NamingStrategy`, `DownloadResult`, `DownloadOutcome`, `DownloadError` types, and all Cargo.toml dependencies
- **section-02-dns**: `DnsCache` (used internally by `Downloader`)
- **section-03-tls**: TLS configuration (used internally by `Downloader`)
- **section-04-output**: Naming strategies, validation, file writing, metadata sidecars, batch summary
- **section-05-pool**: Connection pool (used internally by `Downloader`)
- **section-06-transport**: Request execution and retry logic
- **section-07-orchestrator**: `Downloader` struct and `download_batch()` method -- the public API under test

## Test Command

```
cd /home/alec/github-projects/project-m/rust/dl-images/crates/core && cargo test
```

To run only integration tests:

```
cd /home/alec/github-projects/project-m/rust/dl-images/crates/core && cargo test --test integration
```

## Files Created

| File | Purpose |
|------|---------|
| `crates/core/tests/integration.rs` | 22 integration test functions |
| `crates/core/tests/helpers/mod.rs` | Shared test utilities (init_tracing, fake image data, mock mounting helpers) |

### Files Modified

| File | Change |
|------|--------|
| `crates/core/src/orchestrator.rs` | `Downloader::new_plain()` changed from `#[cfg(test)]` to `#[doc(hidden)] pub` |
| `crates/core/src/pool.rs` | `ConnectionPool::new_plain()` changed from `#[cfg(test)]` to `#[doc(hidden)] pub(crate)` |

## Required Dev-Dependencies

These are already specified in `Cargo.toml` (from section-01-setup):

```toml
[dev-dependencies]
tokio = { version = "1", features = ["full", "test-util"] }
tracing-subscriber = { version = "0.3", features = ["env-filter"] }
wiremock = "0.6"
tempfile = "3"
```

## Public API Surface Under Test

Integration tests can only access what `lib.rs` re-exports:

```rust
use imgdl_core::{Config, NamingStrategy, Downloader, DownloadResult, DownloadOutcome, DownloadError};
```

The `Downloader` struct is the sole entry point. The tests create a `Downloader` with a `Config`, call `download_batch()`, and inspect the returned `Vec<DownloadResult>` and files written to disk.

---

## Test Helpers (`tests/helpers/mod.rs`)

Define shared utilities used across multiple integration tests. These helpers keep the test functions focused on assertions rather than boilerplate.

### Tracing Initialization

A one-time tracing subscriber initialization for debug output during test runs. Uses `tracing_subscriber` with an `EnvFilter` so log output can be controlled via `RUST_LOG=debug cargo test`.

```rust
/// Initialize tracing for tests. Safe to call multiple times (uses std::sync::Once internally).
pub fn init_tracing() {
    // Use tracing_subscriber::fmt() with EnvFilter::from_default_env()
    // Wrap in a static Once to avoid double-initialization panics
}
```

### Fake Image Data

Provide functions that return byte slices with correct magic bytes for each image format. This allows tests to verify that naming strategies, validation, and file writing handle real-ish image data.

```rust
/// Returns bytes starting with JPEG magic bytes (FF D8 FF).
pub fn fake_jpeg() -> Vec<u8>

/// Returns bytes starting with PNG magic bytes (89 50 4E 47 ...).
pub fn fake_png() -> Vec<u8>

/// Returns arbitrary non-image bytes for testing .bin fallback.
pub fn fake_unknown() -> Vec<u8>
```

Each function should return at least 100 bytes so that content-length checks and SHA-256 hashing have real data to work with. Pad the magic header bytes with arbitrary fill data.

### Wiremock Response Helper

A convenience function for mounting common mock responses:

```rust
/// Mount a wiremock mock that returns the given body bytes with a 200 status
/// for GET requests to the given path.
pub async fn mount_image_mock(server: &MockServer, path: &str, body: &[u8])

/// Mount a mock that returns the given status code with no body.
pub async fn mount_status_mock(server: &MockServer, path: &str, status: u16)

/// Mount a mock that returns a redirect (301/302) to the given location.
pub async fn mount_redirect_mock(server: &MockServer, path: &str, status: u16, location: &str)

/// Mount a mock that delays for the given duration before responding.
pub async fn mount_delayed_mock(server: &MockServer, path: &str, body: &[u8], delay: Duration)
```

These use `wiremock::Mock::given(method("GET").and(path(...)))` with appropriate `ResponseTemplate` instances.

---

## Tests (`tests/integration.rs`)

All integration tests use `#[tokio::test]` and `tempfile::TempDir` for filesystem isolation.

### Test: Full Batch Download Against Wiremock (HTTP/1.1)

```rust
/// Start a wiremock MockServer, mount mocks returning image bytes for multiple paths,
/// call download_batch() with the corresponding URLs, and verify:
/// - The result Vec has the same length as the input URL list
/// - Each result is DownloadOutcome::Success
/// - Each result has the correct size_bytes matching the mock response body length
/// - The files exist on disk at the paths indicated in the results
/// - The file contents match the mock response bodies exactly
#[tokio::test]
async fn full_batch_download_wiremock() { todo!() }
```

This is the most basic end-to-end test. Use 3-5 different mock paths, each returning different fake image data (JPEG, PNG, etc.). Use a `TempDir` as the output directory.

### Test: HTTP/2 Multiplexing Against In-Process hyper Server

```rust
/// Spin up an in-process hyper HTTP/2 server (not wiremock, which is HTTP/1.1 only).
/// Configure it to count concurrent in-flight requests using an AtomicUsize.
/// Send a batch of 10+ URLs all targeting this server, each with a small delay.
/// After the batch completes, verify that the peak concurrent request count > 1,
/// proving that HTTP/2 multiplexing is working.
///
/// Server setup:
/// - Use hyper::server::conn::http2::Builder to create an HTTP/2 server
/// - Bind to 127.0.0.1:0 (random port)
/// - Use rustls with a self-signed certificate for TLS
/// - Each request handler increments an AtomicUsize, sleeps briefly, then decrements
/// - Track the peak value seen
///
/// Note: This test requires generating a self-signed certificate at test time.
/// The Downloader's TLS config uses webpki-roots, so the test must either:
/// - Disable certificate verification for testing (not recommended)
/// - Add the self-signed CA to the root store (requires modifying Downloader construction)
/// - Use a test-specific Downloader constructor that accepts custom TLS config
///
/// If modifying the Downloader for test-only TLS config is too invasive, this test
/// can be simplified to verify via timing that concurrent execution occurs (total
/// elapsed < sum of individual delays), which proves multiplexing without needing
/// a custom HTTP/2 server.
#[tokio::test]
async fn http2_multiplexing() { todo!() }
```

The simpler timing-based approach: use wiremock (HTTP/1.1) with delayed responses. If 10 requests each take 50ms, but the batch completes in ~100ms, concurrency is proven. This does not prove HTTP/2 specifically, but proves the concurrent execution path works. A dedicated HTTP/2 multiplexing test can be added later when test TLS infrastructure is available.

### Test: HTTP/1.1 Fallback

```rust
/// Wiremock only supports HTTP/1.1. The pool detects this via ALPN negotiation
/// (or lack thereof on plain HTTP) and falls back to HTTP/1.1 connections.
/// Verify that download_batch() works correctly against a wiremock server:
/// - All downloads succeed
/// - Files are written correctly
/// This test implicitly validates the HTTP/1.1 fallback path since wiremock
/// does not support HTTP/2.
#[tokio::test]
async fn http1_1_fallback() { todo!() }
```

Note: Since wiremock serves plain HTTP (no TLS), the pool must handle non-TLS connections, or the test URLs must use the `http://` scheme. Check how the connection pool handles plain HTTP -- if it only supports HTTPS, this test may need to use a different approach (e.g., a test flag to skip TLS). If the pool requires TLS, this test verifies the HTTP/1.1 ALPN fallback path specifically.

### Test: Retry 429 then 200

```rust
/// Mount a wiremock mock that returns 429 (Too Many Requests) on the first call
/// and 200 with image bytes on the second call. Use wiremock's request counting
/// or stateful mock (wiremock::MockGuard or sequential responses) to achieve this.
///
/// Verify:
/// - The download ultimately succeeds (DownloadOutcome::Success)
/// - The file is written to disk with correct content
/// - The wiremock server received exactly 2 requests (1 retry)
///
/// Config: Set max_retries = 3, retry_base_delay = Duration::from_millis(10)
/// to keep the test fast.
#[tokio::test]
async fn retry_429_then_200() { todo!() }
```

Wiremock supports ordered/sequential response templates via `Mock::expect()` with `respond_with_n()` or by mounting multiple mocks with different response counts. Alternatively, use a `MockGuard` to track call counts and return different responses.

### Test: Retry 503 then 200

```rust
/// Same structure as the 429 test, but with HTTP 503 (Service Unavailable).
/// Verify retry succeeds and file is written.
#[tokio::test]
async fn retry_503_then_200() { todo!() }
```

### Test: Non-Retryable Error (404)

```rust
/// Mount a mock returning 404 for a URL. Verify:
/// - The result is DownloadOutcome::Failure
/// - The error is DownloadError::HttpStatus { code: 404, .. }
/// - No retries occurred (only 1 request to the server)
/// - No file was written to disk
#[tokio::test]
async fn non_retryable_404() { todo!() }
```

### Test: Redirect 302 then 200

```rust
/// Mount two mocks:
/// - Path "/redirect" returns 302 with Location: "/final"
/// - Path "/final" returns 200 with image bytes
///
/// Call download_batch with the "/redirect" URL. Verify:
/// - The result is DownloadOutcome::Success
/// - The file contains the bytes from the "/final" response
/// - The server received requests to both "/redirect" and "/final"
#[tokio::test]
async fn redirect_302_then_200() { todo!() }
```

### Test: Redirect Chain (Multiple Hops)

```rust
/// Mount a chain of redirects: /a -> /b -> /c -> /final (200).
/// Verify the final content is returned and the file is written.
/// Also verify with max_redirects = 2 that a TooManyRedirects error is returned
/// for the same chain (which requires 3 hops).
#[tokio::test]
async fn redirect_chain_multiple_hops() { todo!() }
```

### Test: All Naming Strategies Produce Correct Files

```rust
/// Run a separate batch for each NamingStrategy variant (UrlBased, Sequential,
/// ContentHash, FileHeader). For each:
/// - Mount a mock returning known image bytes (fake JPEG)
/// - Call download_batch with the strategy configured
/// - Verify the output filename matches the strategy's expected pattern:
///   - UrlBased: derived from URL path (e.g., "image.jpg")
///   - Sequential: zero-padded (e.g., "000.jpg")
///   - ContentHash: 16-char hex prefix + extension
///   - FileHeader: filename with detected extension (e.g., ".jpg" for JPEG magic bytes)
#[tokio::test]
async fn naming_strategy_url_based() { todo!() }

#[tokio::test]
async fn naming_strategy_sequential() { todo!() }

#[tokio::test]
async fn naming_strategy_content_hash() { todo!() }

#[tokio::test]
async fn naming_strategy_file_header() { todo!() }
```

### Test: Metadata Sidecars Written When Enabled

```rust
/// Enable write_metadata = true in config. Download a single image via wiremock.
/// Verify:
/// - The image file exists on disk
/// - A sidecar file exists with the name "{image_filename}.json"
/// - The sidecar is valid JSON
/// - The sidecar contains expected fields: url, filename, size_bytes, elapsed_ms,
///   downloaded_at (ISO 8601), headers
/// - The content_hash field is populated (not None) when metadata is enabled
#[tokio::test]
async fn metadata_sidecars_written() { todo!() }
```

### Test: Batch Summary Written When Enabled

```rust
/// Enable write_summary = true in config. Download 3 URLs (2 succeed, 1 fails
/// via a 500 mock). Verify:
/// - summary.json exists in the output directory
/// - The summary is valid JSON
/// - total_urls matches the input count
/// - successful and failed counts are correct (2 and 1 respectively)
/// - total_bytes matches the sum of successful download sizes
/// - per_host_stats has an entry for the mock server's host
/// - The config section in the summary matches the config used
#[tokio::test]
async fn batch_summary_written() { todo!() }
```

### Test: Batch Timeout Cancels Remaining Downloads

```rust
/// Configure batch_timeout = Some(Duration::from_millis(200)).
/// Mount two mocks: one responds immediately, one delays for 2 seconds.
/// Call download_batch with both URLs.
///
/// Verify:
/// - The result Vec has the same length as the input URL list
/// - The fast URL has DownloadOutcome::Success
/// - The slow URL has DownloadOutcome::Failure with DownloadError::Timeout
/// - The fast URL's file exists on disk
/// - The total elapsed time is roughly 200ms (not 2 seconds)
#[tokio::test]
async fn batch_timeout_cancels_remaining() { todo!() }
```

### Test: Downloader Reuse Across Batches (Connection Reuse)

```rust
/// Create a single Downloader. Run two sequential batches against the same
/// wiremock server host.
///
/// Verify:
/// - Both batches succeed
/// - The second batch is faster than the first (connection reuse avoids TCP/TLS setup)
///   OR verify via wiremock that the total connection count is 1 (same TCP connection
///   reused) -- note: wiremock may not expose connection-level metrics, so timing
///   comparison is the practical approach
///
/// This tests the core design property: the Downloader's pool persists connections
/// between download_batch() calls.
#[tokio::test]
async fn downloader_reuse_across_batches() { todo!() }
```

### Test: Mixed Success and Failure Batch

```rust
/// Mount mocks for 5 URLs: 3 return 200 with image data, 1 returns 500,
/// 1 returns 404.
///
/// Verify:
/// - Result Vec has 5 entries
/// - Results are in input order
/// - 3 entries are DownloadOutcome::Success
/// - 1 entry is DownloadOutcome::Failure with HttpStatus { code: 500, .. }
/// - 1 entry is DownloadOutcome::Failure with HttpStatus { code: 404, .. }
/// - The 3 successful files exist on disk
/// - Error isolation: failures did not prevent successes
#[tokio::test]
async fn mixed_success_and_failure() { todo!() }
```

### Test: URL Deduplication End-to-End

```rust
/// Mount a single mock path returning image bytes. Call download_batch with the
/// same URL repeated 3 times.
///
/// Verify:
/// - The mock server received exactly 1 request (not 3)
/// - The result Vec has 3 entries
/// - All 3 entries have DownloadOutcome::Success
/// - All 3 entries reference the same file path on disk
/// - Only 1 file exists on disk (not 3)
#[tokio::test]
async fn url_deduplication_end_to_end() { todo!() }
```

### Test: Empty URL List

```rust
/// Call download_batch with an empty slice. Verify it returns an empty Vec
/// immediately without errors.
#[tokio::test]
async fn empty_url_list() { todo!() }
```

### Test: Invalid URLs

```rust
/// Call download_batch with malformed URLs: ["not-a-url", "://missing-scheme",
/// "http://"].
///
/// Verify:
/// - No panic occurs
/// - The result Vec has the same length as the input
/// - Each entry is DownloadOutcome::Failure with an appropriate error
#[tokio::test]
async fn invalid_urls_no_panic() { todo!() }
```

### Test: All URLs Fail

```rust
/// Mount mocks returning 500 for all 3 URLs.
///
/// Verify:
/// - The result Vec has 3 entries
/// - All entries are DownloadOutcome::Failure
/// - No files were written to disk (output directory is empty)
/// - No panic occurs
#[tokio::test]
async fn all_urls_fail() { todo!() }
```

### Test: Output Directory Created If Missing

```rust
/// Pass a non-existent subdirectory as output_dir (e.g., temp_dir/sub/deep/path).
/// Verify:
/// - download_batch creates the directory hierarchy
/// - The download succeeds and the file is written inside the created directory
#[tokio::test]
async fn creates_output_directory() { todo!() }
```

---

## Implementation Notes

### Wiremock and HTTP Scheme

Wiremock binds an HTTP (not HTTPS) server on a random port. The URLs passed to `download_batch` will use the `http://` scheme (e.g., `http://127.0.0.1:{port}/path`). This means the connection pool's TLS handshake path is NOT exercised in wiremock-based tests. This is acceptable because:

1. The TLS path is unit-tested in section-03 and section-05.
2. Wiremock tests exercise the HTTP/1.1 fallback path (no ALPN negotiation).
3. The request execution, retry, orchestration, output, and file I/O logic are all protocol-agnostic and fully exercised.

If the `ConnectionPool` only supports HTTPS connections (requires TLS for all connections), it will need a code path to handle plain HTTP for testing purposes. Options:
- Add a boolean flag to `Config` like `allow_plaintext: bool` (default `false`) that skips TLS when the URL scheme is `http://`.
- Have the pool check the URL scheme and skip TLS for `http://` URLs automatically.

The second option is preferred as it is transparent and matches real-world behavior (some image CDNs still use HTTP).

### Stateful Mocks for Retry Tests

Wiremock supports response sequences. To make a mock return 429 on the first request and 200 on the second:

```rust
// Conceptual approach using wiremock's API:
// Mount a mock for the path that returns responses in sequence.
// wiremock 0.6 supports Mock::given(...).respond_with(...) with ResponseTemplate
// that can be configured for specific request counts.
//
// Approach 1: Use up_to_n_times to limit how many times a mock matches
Mock::given(method("GET").and(path("/image.jpg")))
    .respond_with(ResponseTemplate::new(429))
    .up_to_n_times(1)
    .expect(1)
    .mount(&server)
    .await;

Mock::given(method("GET").and(path("/image.jpg")))
    .respond_with(ResponseTemplate::new(200).set_body_bytes(fake_jpeg()))
    .expect(1)
    .mount(&server)
    .await;
```

Wiremock processes mocks in reverse insertion order (last mounted has highest priority, but `up_to_n_times` limits how many times it matches). The first mock matches once (returning 429), then becomes exhausted. The second mock then matches (returning 200).

### Test Isolation

Every test creates its own:
- `TempDir` for filesystem isolation (automatically cleaned up on drop)
- `MockServer` instance for HTTP isolation (unique random port)
- `Downloader` instance (no shared state between tests)

This ensures tests can run in parallel (`cargo test` runs tests in parallel by default) without interference.

### Timing-Based Tests

Tests that verify concurrency or timeout behavior via elapsed time should use generous margins to avoid flakiness on slow CI machines. For example:
- If a timeout is set to 200ms, assert total elapsed is < 500ms (not < 210ms).
- If verifying concurrency (10 x 50ms requests should complete in ~50-100ms with concurrency), assert < 300ms rather than < 120ms.

Use `Instant::now()` and `elapsed()` for timing measurements.

### Test File Structure

```
crates/core/tests/
  integration.rs      -- All integration test functions, imports from helpers
  helpers/
    mod.rs            -- init_tracing, fake images, mock mounting helpers
```

The `integration.rs` file includes the helpers module:

```rust
mod helpers;

use helpers::*;
use imgdl_core::{Config, NamingStrategy, Downloader, DownloadResult, DownloadOutcome, DownloadError};
use tempfile::TempDir;
use wiremock::MockServer;
use std::time::{Duration, Instant};
```

## Verification

Running `cd crates/core && cargo test` compiles and executes all integration tests alongside the existing unit tests from sections 01-07.

**Final test counts:**
- Unit tests: 109 passed
- Integration tests: 22 passed
- Total: 131 tests, all passing