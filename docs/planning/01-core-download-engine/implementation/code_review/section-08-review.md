# Code Review: Section 08 - Integration Tests

The implementation covers all 22 tests specified in the plan and creates both required files (tests/integration.rs and tests/helpers/mod.rs). The helpers are well-structured and the test logic is sound. However, there are several issues worth flagging.

## HIGH SEVERITY

### 1. Public API leak: `new_plain` and `ConnectionPool::new_plain` promoted from `#[cfg(test)]` to `#[doc(hidden)] pub`

File: `orchestrator.rs` (line 554-567) and `pool.rs` (line 155-168).

The diff removes `#[cfg(test)]` from `Downloader::new_plain()` and `ConnectionPool::new_plain()` and replaces it with `#[doc(hidden)] pub`. This means these test-only constructors that skip TLS are now part of the compiled public API in release builds. Any downstream consumer of `imgdl_core` can call `Downloader::new_plain()` in production code, which creates a downloader that silently downgrades all HTTPS connections to plain TCP -- a security footgun.

`#[doc(hidden)]` only hides from documentation; it does not restrict access. The proper fix is to gate these behind `#[cfg(any(test, feature = "test-support"))]` and add a `test-support` Cargo feature, or use the `#[cfg(test)]` approach with a test-only re-export in a separate module. Alternatively, the plan itself suggested having the pool auto-detect `http://` vs `https://` scheme -- that approach would avoid needing `new_plain` entirely.

## MEDIUM SEVERITY

### 2. `DownloadResult` imported in plan but not in actual import statement

File: `tests/integration.rs` (line 4).

The plan specifies `use imgdl_core::{Config, NamingStrategy, Downloader, DownloadResult, DownloadOutcome, DownloadError};` but the implementation imports `{Config, DownloadError, DownloadOutcome, Downloader, NamingStrategy}` -- omitting `DownloadResult`. While this works because `DownloadResult` is only used via type inference, it means tests never assert on `DownloadResult` fields like `r.url` directly (except in the 404 test). This is a minor consistency issue but not a bug.

### 3. `batch_timeout_cancels_remaining` test uses 500ms timeout instead of plan's 200ms

File: `tests/integration.rs` (line 725).

The plan says `batch_timeout = Some(Duration::from_millis(200))` but the implementation uses `Duration::from_millis(500)`. This is a looser constraint. The plan also says to assert total elapsed is roughly 200ms (not 2 seconds), and the implementation asserts `< Duration::from_secs(1)`. This is acceptable for flakiness avoidance but deviates from the spec.

### 4. `downloader_reuse_across_batches` does not verify connection reuse

File: `tests/integration.rs` (lines 771-801).

The plan says to verify either that the second batch is faster than the first (timing-based proof of connection reuse) OR verify connection count metrics. The implementation merely verifies that both batches succeed -- it does not measure or compare timing at all. This test proves nothing about connection reuse; it only proves that the Downloader object can be called twice.

### 5. `serde_json` used in integration tests without being a dev-dependency

`serde_json` is listed as a regular dependency so it will compile, but if it were ever moved to a feature gate, these tests would break.

## LOW SEVERITY

### 6. `retry_503_then_200` does not verify request count

Unlike `retry_429_then_200` which verifies the server received exactly 2 requests, the 503 test only checks the outcome is Success. Asymmetric and weaker verification.

### 7. `http2_multiplexing_timing_proof` tests HTTP/1.1 connection pooling, not HTTP/2

The test sets `connections_per_host = 10` which opens multiple HTTP/1.1 connections. This tests concurrent connection pooling, not HTTP/2 multiplexing. The plan acknowledges this limitation. Naming is misleading.

### 8. `redirect_302_then_200` uses relative Location header

The `mount_redirect_mock` call uses `/final` which is relative. HTTP redirects technically require absolute URIs per RFC 7231, though most clients resolve relative URIs.

### 9. The `all_urls_fail` test uses a catch-all mock without path matcher

Minor concern -- could be fragile.

### 10. `mixed_success_and_failure` does not verify 500 retry behavior

Test sets `max_retries = 0` which means 500 errors are not retried. Does not exercise retry behavior for 500.

### 11. No assertions on `r.url` field to verify result ordering

Most tests assert ordering by array index position but never check that `results[i].url` matches the expected URL string.
