# TDD Plan: imgdl_core

Test-first specifications mirroring the structure of `claude-plan.md`. For each section, tests are written BEFORE the implementation. All async tests use `#[tokio::test]`.

## Testing Approach

- **Framework:** Rust's built-in `#[test]` / `#[tokio::test]`
- **Unit tests:** Inline `#[cfg(test)] mod tests` in each module
- **Integration tests:** `crates/core/tests/` directory
- **HTTP mocking:** `wiremock::MockServer` for HTTP/1.1, in-process `hyper` server for HTTP/2
- **Filesystem isolation:** `tempfile::TempDir` for all output directories
- **Tracing in tests:** `tracing-subscriber` with env filter for debug output

---

## 5. Core Types

### 5.1 Config (`config.rs`)

```rust
// Test: Config::default() returns expected default values for all fields
// Test: Config fields are all publicly accessible and modifiable
// Test: Config implements Clone, Debug, Serialize
// Test: NamingStrategy implements Clone, Debug, Serialize, PartialEq
// Test: NamingStrategy::default() returns UrlBased
```

### 5.2 Result Types (`types.rs`)

```rust
// Test: DownloadResult, DownloadOutcome, DownloadError all implement Debug, Clone, Serialize
// Test: DownloadError implements Display and std::error::Error
// Test: DownloadError Display output is human-readable for each variant
// Test: DownloadOutcome::Success with content_hash = None serializes correctly
// Test: DownloadOutcome::Success with content_hash = Some(...) serializes correctly
```

---

## 6. DNS Cache (`dns.rs`)

```rust
// Test: resolve() returns addresses for a valid hostname
// Test: resolve() returns cached result on second call (verify via timing or mock)
// Test: resolve() re-resolves after TTL expires
// Test: resolve() caches DNS failures with shorter TTL (negative caching)
// Test: resolve() returns DnsResolutionFailed for cached negative entry
// Test: concurrent resolve() calls for the same host don't cause duplicate lookups
// Test: resolve() works for different hosts independently
```

---

## 7. TLS Configuration (`tls.rs`)

```rust
// Test: build_tls_config() returns a valid ClientConfig
// Test: ALPN protocols are ["h2", "http/1.1"] in preference order
// Test: Config uses webpki-roots (verify root store is non-empty)
// Test: Config uses no client auth
```

---

## 8. Connection Pool (`pool.rs`)

```rust
// Test: acquire() for a new host creates a connection
// Test: acquire() for an existing HTTP/2 host returns a cloned sender
// Test: acquire() opens a new connection when all HTTP/2 connections are at stream capacity
// Test: acquire() respects connections_per_host limit
// Test: acquire() waits (via Notify) when pool is full and all connections are busy
// Test: dead HTTP/2 connection is removed from pool, new connection created
// Test: HTTP/1.1 connection is checked out exclusively (not shared)
// Test: HTTP/1.1 connection is returned to pool after request completes
// Test: concurrent acquire() calls don't exceed connections_per_host (no TOCTOU race)
// Test: HTTP/2 builder uses adaptive_window and keep_alive_interval
// Test: HTTP/2 builder uses stream_window_size from config
```

---

## 9. Request Execution (`transport.rs`)

```rust
// Test: execute_request() sends GET with correct Host, User-Agent, Accept headers
// Test: execute_request() does NOT send Accept-Encoding header
// Test: execute_request() returns ResponseData with correct bytes, status, headers, elapsed
// Test: execute_request() returns Timeout error when request exceeds timeout
// Test: execute_request() returns HttpStatus error for 4xx/5xx responses
// Test: execute_request() follows 301 redirect to new URL
// Test: execute_request() follows 302 redirect to new URL
// Test: execute_request() follows 307/308 redirect
// Test: execute_request() returns TooManyRedirects after exceeding max_redirects
// Test: execute_request() handles cross-host redirects (acquires new connection)
// Test: execute_request() returns ConnectionFailed for broken connection
```

---

## 10. Retry Logic (`retry.rs`)

```rust
// Test: with_retry() returns immediately on success
// Test: with_retry() retries on HTTP 429 up to max_retries
// Test: with_retry() retries on HTTP 503 up to max_retries
// Test: with_retry() retries on Timeout error
// Test: with_retry() retries on ConnectionFailed error
// Test: with_retry() does NOT retry on HTTP 404
// Test: with_retry() does NOT retry on TlsError
// Test: with_retry() does NOT retry on DnsResolutionFailed
// Test: with_retry() respects Retry-After header for 429
// Test: backoff delay increases exponentially between retries
// Test: with_retry() returns last error after exhausting max_retries
// Test: retries_attempted count is correct in DownloadOutcome::Failure
// Test: re-acquires connection from pool on each retry attempt (mock pool)
```

---

## 11. Batch Orchestration (`orchestrator.rs`)

```rust
// Test: Downloader::new() creates valid instance with default config
// Test: download_batch() with empty URL list returns empty Vec
// Test: download_batch() creates output directory if it doesn't exist
// Test: download_batch() downloads single URL and writes file to disk
// Test: download_batch() downloads multiple URLs concurrently
// Test: download_batch() returns results in input URL order
// Test: download_batch() deduplicates URLs (downloads once, maps to all positions)
// Test: download_batch() deduplication with Sequential naming uses first occurrence index
// Test: download_batch() isolates errors (one failure doesn't abort others)
// Test: download_batch() respects global concurrency limit
// Test: download_batch() respects per-host concurrency limit
// Test: download_batch() respects batch_timeout (cancels remaining on timeout)
// Test: download_batch() handles invalid URLs gracefully (returns error, no panic)
// Test: Downloader reuses connections across sequential batch calls
// Test: download_batch() handles all URLs failing (returns all Failure outcomes)
```

---

## 12. Output: Naming Strategies (`output/naming.rs`)

```rust
// Test: UrlBased extracts filename from simple URL path
// Test: UrlBased sanitizes special characters in filename
// Test: UrlBased falls back to URL hash when no path segment
// Test: UrlBased preserves file extension
// Test: Sequential generates zero-padded filenames (001.jpg, 002.jpg)
// Test: Sequential infers extension from URL or magic bytes
// Test: ContentHash generates SHA-256 based filename (16 hex chars)
// Test: ContentHash produces different names for different content
// Test: ContentHash produces same name for identical content
// Test: FileHeader detects JPEG from magic bytes
// Test: FileHeader detects PNG from magic bytes
// Test: FileHeader detects GIF from magic bytes
// Test: FileHeader detects WebP from magic bytes
// Test: FileHeader falls back to .bin for unknown format
// Test: Collision handling appends numeric suffix when file exists (via create_new)
// Test: Very long filenames are truncated to 200 characters
```

---

## 13. Output: Content Validation (`output/validation.rs`)

```rust
// Test: validate_response() passes for valid response with matching content-length
// Test: validate_response() passes when no Content-Length header present
// Test: validate_response() rejects zero-byte response body
// Test: validate_response() rejects content-length mismatch (header says 1000, got 500)
// Test: validate_response() passes when content-length matches exactly
```

---

## 14. Output: File Writing (`output/writer.rs`)

```rust
// Test: write_image() writes bytes to specified path
// Test: write_image() written bytes match input exactly
// Test: write_image() returns WriteError on permission denied
// Test: write_image() uses atomic create_new for collision safety
```

---

## 15. Output: Metadata Sidecar (`output/metadata.rs`)

```rust
// Test: metadata JSON contains all expected fields (url, filename, size_bytes, etc.)
// Test: metadata filename is image filename + .json (e.g. image.jpg.json)
// Test: metadata content_hash is populated when write_metadata is true
// Test: metadata downloaded_at is valid ISO 8601 timestamp
// Test: metadata headers map contains response headers
// Test: metadata is valid JSON (deserializable)
```

---

## 16. Output: Batch Summary (`output/summary.rs`)

```rust
// Test: summary JSON contains config, total_urls, unique_urls, successful, failed
// Test: summary per_host_stats has correct request counts per host
// Test: summary total_bytes matches sum of successful download sizes
// Test: summary is written to output_dir/summary.json
// Test: summary is valid JSON (deserializable)
```

---

## 17. Tracing Instrumentation

```rust
// Test: download_batch creates a batch-level span with url count
// Test: each download creates a per-URL span
// Test: retryable errors are logged at warn level
// Test: permanent failures are logged at error level
// Test: DNS cache hits/misses are logged at debug level
// (Use tracing-subscriber test utilities to capture and verify spans/events)
```

---

## Integration Tests (`tests/`)

```rust
// Test: full batch download against wiremock (HTTP/1.1) — verify files written correctly
// Test: full batch download against in-process hyper HTTP/2 server — verify multiplexing
// Test: retry 429 → 200 sequence against mock server
// Test: redirect 302 → 200 chain against mock server
// Test: all naming strategies produce correct files in end-to-end test
// Test: metadata sidecars written when enabled
// Test: summary.json written when enabled
// Test: batch timeout cancels remaining downloads
// Test: Downloader reuse across batches (connection reuse verified)
// Test: mixed success/failure batch returns correct results
```
