Now I have all the context needed. Let me produce the section content.

# Section 06: Transport (Request Execution and Retry Logic)

## Overview

This section implements two modules:

1. **`transport.rs`** -- Single-request execution: building an HTTP request with correct headers, sending it through a `SendRequest` handle, receiving the response body, handling redirects, and wrapping with a timeout.
2. **`retry.rs`** -- Exponential backoff retry wrapper for transient errors (HTTP 429, 503, timeouts, connection failures), with connection re-acquisition on each attempt.

Together these modules form the request-level execution layer between the connection pool (section 05) and the batch orchestrator (section 07).

## Dependencies

- **section-01-setup**: Provides `types.rs` (`DownloadError`, `ResponseData` or equivalent), `config.rs` (`Config`). All type definitions must be in place.
- **section-05-pool**: Provides `ConnectionPool` and its `acquire()` method. Transport does not call the pool directly; the retry layer requires the pool to be available so that the orchestrator (section 07) can structure the retry closure to re-acquire connections. For unit testing, mocks or a wiremock-backed pool can substitute.

## Files to Create/Modify

| File | Action |
|------|--------|
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/transport.rs` | Create |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/retry.rs` | Create |
| `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/lib.rs` | Modify (add `mod transport; mod retry;`) |

---

## Tests

All tests go in inline `#[cfg(test)] mod tests` blocks within their respective files. Tests should use wiremock for HTTP mock server functionality (wiremock is HTTP/1.1 only, which is fine for testing the transport logic since the request building, redirect following, and timeout logic are protocol-agnostic).

### transport.rs tests

```rust
#[cfg(test)]
mod tests {
    use super::*;

    // Test: execute_request() sends GET with correct Host, User-Agent, Accept headers
    // Set up a wiremock server, configure a mock that asserts incoming request headers,
    // call execute_request with an HTTP/1.1 sender connected to wiremock, verify the
    // mock was matched.

    // Test: execute_request() does NOT send Accept-Encoding header
    // Same wiremock approach: configure a mock with a negative header matcher for
    // Accept-Encoding, verify the request succeeds (meaning the header was absent).

    // Test: execute_request() returns ResponseData with correct bytes, status, headers, elapsed
    // Configure wiremock to return a 200 with a known body and specific headers.
    // Call execute_request, assert bytes match, status is 200, relevant headers present,
    // elapsed is >= 0.

    // Test: execute_request() returns Timeout error when request exceeds timeout
    // Configure wiremock with a delay longer than request_timeout. Call execute_request
    // with a short timeout. Assert the result is DownloadError::Timeout.

    // Test: execute_request() returns HttpStatus error for 4xx/5xx responses
    // Configure wiremock to return 404. Call execute_request. Assert result is
    // DownloadError::HttpStatus { code: 404, .. }.

    // Test: execute_request() follows 301 redirect to new URL
    // Configure two wiremock routes: first returns 301 with Location header pointing
    // to second, second returns 200 with body. Verify the final body is returned.

    // Test: execute_request() follows 302 redirect to new URL
    // Same as 301 test but with 302 status.

    // Test: execute_request() follows 307/308 redirect
    // Same pattern with 307 and 308 statuses.

    // Test: execute_request() returns TooManyRedirects after exceeding max_redirects
    // Configure wiremock to always return 302 pointing back to itself (redirect loop).
    // Set max_redirects to 3. Assert result is DownloadError::TooManyRedirects.

    // Test: execute_request() returns ConnectionFailed for broken connection
    // Drop the wiremock server before sending the request, or configure a mock that
    // closes the connection. Assert result is DownloadError::ConnectionFailed.
}
```

### retry.rs tests

```rust
#[cfg(test)]
mod tests {
    use super::*;

    // Test: with_retry() returns immediately on success
    // Pass an operation that succeeds on first call. Assert result is Ok and the
    // operation was called exactly once.

    // Test: with_retry() retries on HTTP 429 up to max_retries
    // Pass an operation that returns HttpStatus { code: 429 } on first N calls then
    // succeeds. Use an AtomicU32 counter to track call count. Assert success and
    // correct call count.

    // Test: with_retry() retries on HTTP 503 up to max_retries
    // Same pattern as 429 test but with 503.

    // Test: with_retry() retries on Timeout error
    // Operation returns DownloadError::Timeout on first call, succeeds on second.
    // Assert success.

    // Test: with_retry() retries on ConnectionFailed error
    // Operation returns DownloadError::ConnectionFailed on first call, succeeds on
    // second. Assert success.

    // Test: with_retry() does NOT retry on HTTP 404
    // Operation returns HttpStatus { code: 404 }. Assert with_retry returns the error
    // after exactly 1 call (no retries).

    // Test: with_retry() does NOT retry on TlsError
    // Operation returns DownloadError::TlsError. Assert immediate failure, 1 call.

    // Test: with_retry() does NOT retry on DnsResolutionFailed
    // Operation returns DownloadError::DnsResolutionFailed. Assert immediate failure.

    // Test: with_retry() respects Retry-After header for 429
    // Operation returns 429 with Retry-After info, then succeeds. Measure elapsed time
    // to verify the delay respected the Retry-After value (use a short value like 50ms
    // to keep tests fast).

    // Test: backoff delay increases exponentially between retries
    // Operation always fails with a retryable error. Use Instant::now() to measure
    // time between calls. Assert second delay > first delay. Use short base_delay
    // (e.g. 10ms) for fast tests.

    // Test: with_retry() returns last error after exhausting max_retries
    // Operation always returns a retryable error. Set max_retries=2. Assert the
    // function returns an error and was called 3 times (initial + 2 retries).

    // Test: retries_attempted count is correct in returned error info
    // Same setup as above. Verify the returned value includes correct retry count.
}
```

---

## Implementation Details

### transport.rs

This module provides a function to execute a single HTTP request on a given `SendRequest` handle and return the response body bytes with metadata.

#### Public Types

```rust
/// Data returned from a successful HTTP request (status may still be non-2xx).
pub struct ResponseData {
    pub bytes: Bytes,
    pub status: StatusCode,
    pub headers: HeaderMap,
    pub elapsed: Duration,
}
```

`ResponseData` is defined in this module (not in `types.rs`) because it is an internal type -- the orchestrator converts it into the public `DownloadOutcome` type. It should derive `Debug`.

#### Primary Function Signature

```rust
/// Execute a single HTTP GET request on the provided sender handle.
///
/// Handles:
/// - Building the request with correct headers (Host, User-Agent, Accept)
/// - Wrapping in a request timeout
/// - Following redirects (up to max_redirects hops)
/// - Collecting the response body
/// - Returning structured ResponseData or DownloadError
pub async fn execute_request(
    sender: &mut SendRequest<Empty<Bytes>>,
    url: &Uri,
    host: &str,
    config: &RequestConfig,
) -> Result<ResponseData, DownloadError>
```

Consider defining a small `RequestConfig` struct (or passing individual fields) to carry the parameters this function needs from the global `Config`:

```rust
/// Subset of Config relevant to a single request execution.
pub struct RequestConfig {
    pub user_agent: String,
    pub request_timeout: Duration,
    pub max_redirects: u8,
}
```

This avoids coupling transport.rs to the full `Config` type.

#### Request Building

Build an `http::Request<Empty<Bytes>>` with:

- **Method:** GET
- **URI:** The path-and-query portion of the URL (not the full URL; hyper requires just the path for HTTP/2 and HTTP/1.1 with `Host` header)
- **`Host` header:** Required for HTTP/1.1, recommended for HTTP/2. Set to `host` (include port if non-standard).
- **`User-Agent` header:** From `config.user_agent` (default `"imgdl/0.1"`)
- **`Accept` header:** `image/*` -- signals intent to CDNs
- **Do NOT set `Accept-Encoding`:** We do not handle decompression. If we sent `Accept-Encoding: gzip`, servers might return compressed data that we would incorrectly save as raw bytes.

Use `http::Request::builder()` to construct the request. The body is `Empty::<Bytes>::new()` (GET requests have no body). Import `Empty` from `http_body_util`.

#### Timeout Wrapping

Wrap the entire request-response cycle in `tokio::time::timeout(config.request_timeout, ...)`. If the timeout fires, return `DownloadError::Timeout`. This covers connection readiness wait, sending, and body collection.

#### Sender Readiness

Before sending, call `sender.ready().await` to wait for HTTP/2 stream capacity (or HTTP/1.1 readiness). This can return an error if the connection is dead -- map it to `DownloadError::ConnectionFailed`.

#### Redirect Handling

After receiving a response, check the status code. If it is 301, 302, 307, or 308:

1. Extract the `Location` header value.
2. Resolve it against the current URL (the `Location` may be relative).
3. Track the redirect count. If it exceeds `max_redirects` (default 5), return `DownloadError::TooManyRedirects`.
4. Redirects do NOT count as retries -- they are transparent to the retry layer.
5. **Cross-host redirects** are a special case: if the `Location` header points to a different host, the function cannot simply reuse the current sender. It should return a specific error or signal that the orchestrator needs to re-acquire a connection for the new host. One approach: return a new variant or a structured redirect result that the orchestrator can handle. The simplest approach for now is to support only same-host redirects within `execute_request`, and let cross-host redirects be handled at the orchestrator level (return a `DownloadError` or a redirect-info struct).

For same-host redirects, loop within the function: rebuild the request with the new path and re-send on the same sender.

#### Body Collection

Use `http_body_util::BodyExt::collect()` followed by `.to_bytes()` to gather the full response body into a `Bytes` buffer. This is appropriate for images under 500KB. The `Bytes` type is reference-counted, so passing it to the output layer does not copy data.

#### Error Classification for Retry

The transport function should return errors using `DownloadError` variants that the retry layer can classify:

- Status 429 or 503: Return `DownloadError::HttpStatus { code, message }`. The retry layer checks if the code is retryable.
- Status 4xx (other than 429) or 5xx (other than 503): Return `DownloadError::HttpStatus { code, message }`.  The retry layer treats these as non-retryable.
- Timeout: Return `DownloadError::Timeout`.
- Connection error from hyper: Return `DownloadError::ConnectionFailed(...)`.

#### Timing

Record `Instant::now()` at function entry. Compute elapsed at function exit and include in `ResponseData`. This captures the full request lifecycle (readiness wait, send, receive, body collection).

---

### retry.rs

This module provides a generic retry wrapper with exponential backoff and jitter for transient errors.

#### Primary Function Signature

```rust
/// Execute an async operation with retry logic for transient errors.
///
/// The operation closure is called on each attempt. It MUST re-acquire any
/// connection handles internally -- do not capture a sender outside the closure,
/// because a ConnectionFailed error means the captured sender is dead.
///
/// Returns Ok(ResponseData) on success, or the last DownloadError after
/// exhausting retries.
pub async fn with_retry<F, Fut>(
    max_retries: u32,
    base_delay: Duration,
    operation: F,
) -> (Result<ResponseData, DownloadError>, u32)
where
    F: Fn() -> Fut,
    Fut: Future<Output = Result<ResponseData, DownloadError>>,
```

The function returns a tuple of `(Result, retries_attempted)` so the orchestrator can populate `retries_attempted` in `DownloadOutcome::Failure`.

#### Retryable vs Non-Retryable Classification

Implement a helper function:

```rust
/// Determine whether a DownloadError should trigger a retry.
fn is_retryable(error: &DownloadError) -> bool
```

**Retryable:**
- `DownloadError::HttpStatus { code: 429, .. }` (Too Many Requests)
- `DownloadError::HttpStatus { code: 503, .. }` (Service Unavailable)
- `DownloadError::Timeout`
- `DownloadError::ConnectionFailed(_)` (connection reset, broken pipe, etc.)

**Non-retryable (fail immediately):**
- `DownloadError::HttpStatus` with any other code (4xx client errors are permanent, other 5xx are not expected to recover)
- `DownloadError::TlsError(_)` (certificate issues will not resolve on retry)
- `DownloadError::DnsResolutionFailed(_)` (hostname does not exist)
- `DownloadError::TooManyRedirects(_)`
- `DownloadError::WriteError(_)` (filesystem errors are not transient)
- `DownloadError::ValidationFailed(_)` (content validation issues are server-side)

#### Backoff Calculation

```
delay = base_delay * 2^attempt + random_jitter
```

Where:
- `attempt` is 0-indexed (first retry is attempt 0, so delay = `base_delay * 1 + jitter`)
- `random_jitter` is a random value between 0 and 50% of the calculated delay
- For simplicity, use `rand` or inline a simple jitter using the current time's nanoseconds modulo a range (to avoid adding `rand` as a dependency)

**Retry-After header for 429:** When the error is HTTP 429, the operation closure should propagate any `Retry-After` header value. One approach: add an optional `retry_after` field to `DownloadError::HttpStatus`. If present, use that duration instead of the calculated backoff. Keep it simple -- parse only the integer seconds format of `Retry-After`, not the HTTP-date format.

Sleep via `tokio::time::sleep(delay)` between attempts.

#### Connection Re-Acquisition

This is the most critical design constraint. The operation closure passed to `with_retry` must re-acquire a connection from the pool on every attempt. This is NOT enforced by `retry.rs` itself -- it is a contract that the orchestrator (section 07) must uphold when constructing the closure. The retry module simply calls `operation()` on each attempt, and the closure is responsible for calling `pool.acquire(host, port)` internally.

The reason: when a retry is triggered by `ConnectionFailed`, the original connection is dead. Reusing a captured `SendRequest` handle would immediately fail again.

#### Retry Loop Structure

Pseudocode for the retry logic:

```
attempt = 0
loop:
    result = operation().await
    match result:
        Ok(data) => return (Ok(data), attempt)
        Err(e) if !is_retryable(&e) => return (Err(e), attempt)
        Err(e) if attempt >= max_retries => return (Err(e), attempt)
        Err(e) =>
            delay = compute_backoff(attempt, base_delay, retry_after_from_e)
            sleep(delay).await
            attempt += 1
```

The initial call counts as the first attempt. `max_retries` is the number of additional attempts after the first. So with `max_retries = 3`, the operation is called up to 4 times total (1 initial + 3 retries).

---

## Tracing

Both modules should use `tracing` for structured logging:

**transport.rs:**
- `tracing::debug_span!("http_request", method = "GET", url = %url)` wrapping the request execution
- `tracing::debug!` for redirect following (log each hop)
- `tracing::warn!` for transient HTTP status codes (429, 503)

**retry.rs:**
- `tracing::warn!` on each retry attempt, logging the error, attempt number, and delay
- `tracing::debug!` for backoff delay computation

---

## Key Design Decisions

1. **`ResponseData` is internal, not public.** It carries raw HTTP response data between transport and orchestrator. The public API uses `DownloadOutcome`.

2. **Cross-host redirects are complex.** The simplest initial approach: handle same-host redirects within `execute_request` (loop, rebuild request, re-send). For cross-host redirects, return enough information for the orchestrator to re-acquire a connection to the new host and retry. This can be refined later.

3. **Jitter without `rand` crate.** To avoid adding a dependency, jitter can use a simple deterministic-ish approach like `(Instant::now().elapsed().subsec_nanos() % range)` or the low bits of the response time. Alternatively, add `rand` as a dev/optional dependency. The plan does not specify `rand` in the dependency list, so a lightweight approach is preferred.

4. **`Retry-After` propagation.** The cleanest approach is to have `execute_request` parse the `Retry-After` header when returning an `HttpStatus { code: 429 }` error, and include the parsed duration as an optional field on the error variant or as a separate wrapper type.

5. **Type parameters on `SendRequest`.** In hyper 1.x, `SendRequest` is generic over the body type. Since we send `GET` requests with no body, the type is `SendRequest<Empty<Bytes>>`. Ensure this matches how the pool (section 05) stores and returns sender handles.

---

## Implementation Notes (Actual)

### Files Created/Modified

| File | Action |
|------|--------|
| `crates/core/src/transport.rs` | Created (was stub) |
| `crates/core/src/retry.rs` | Created (was stub) |
| `crates/core/src/types.rs` | Modified (added `retry_after` field to `HttpStatus`) |
| `crates/core/src/lib.rs` | Already had `mod transport; mod retry;` from section-01 |

### Deviations from Plan

1. **`DownloadError::HttpStatus` modified** -- Added `retry_after: Option<Duration>` field with `#[serde(skip)]` to propagate Retry-After values from transport to retry layer. This was the cleanest approach per plan option 4.

2. **`Sender` enum instead of `SendRequest` directly** -- The plan used `sender: &mut SendRequest<Empty<Bytes>>`. Implementation wraps H1/H2 senders in a `transport::Sender` enum to support both protocols, with `From<PoolHandleSender>` for ergonomic conversion from pool handles.

3. **`TransportResult` enum for cross-host redirects** -- Instead of returning a `DownloadError` for cross-host redirects (plan option), we return `TransportResult::Redirect(CrossHostRedirect)` which carries the new URI and remaining redirect count. This gives the orchestrator clean handling.

4. **`with_retry` is generic over `T`** -- Changed from `Result<ResponseData, DownloadError>` to `Result<T, DownloadError>`. This allows the orchestrator to use it with `TransportResult` directly instead of needing an adapter closure.

5. **Jitter uses `SystemTime` instead of `Instant`** -- Plan suggested `Instant::now().elapsed().subsec_nanos()` which is always zero. Fixed to use `SystemTime::now().duration_since(UNIX_EPOCH).subsec_nanos()` for actual varying values.

6. **Backoff uses saturating arithmetic** -- Added `checked_shl` + `saturating_mul` + `saturating_add` to prevent overflow panics on high attempt counts.

7. **Redirect body drained** -- Added `.collect().await` on redirect response bodies before reusing HTTP/1.1 sender to prevent connection corruption.

### Test Coverage

- **transport.rs**: 11 tests (headers, no accept-encoding, response data, timeout, 404, 301/302/307/308 redirects, too-many-redirects, broken connection, cross-host redirect, 429 with retry-after)
- **retry.rs**: 11 tests (immediate success, 429/503/timeout/connection-failed retries, no-retry on 404/TLS/DNS, retry-after respect, exponential backoff verification, retry exhaustion, count accuracy)
- **Total**: 95 tests across crate (22 new in this section)