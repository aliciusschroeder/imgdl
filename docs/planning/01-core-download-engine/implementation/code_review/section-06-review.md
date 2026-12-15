# Code Review: Section 06 - Transport

## Critical Issues

### 1. Jitter computation is broken -- `Instant::now().elapsed()` always returns zero (HIGH SEVERITY)

In retry.rs, line 39:
```rust
let nanos = Instant::now().elapsed().subsec_nanos() as u64;
```
`Instant::now().elapsed()` creates a new Instant and immediately calls `.elapsed()` on it, which measures time since that same instant -- so it is always `Duration::ZERO`. The `subsec_nanos()` will always be 0, meaning `seed` will always be `0.wrapping_mul(6364136223846793005).wrapping_add(attempt as u64)` which equals just `attempt as u64`. This makes jitter completely deterministic and trivially small. The jitter is effectively nonexistent for the purpose of avoiding thundering herd.

Fix: Use `std::time::SystemTime::now().duration_since(UNIX_EPOCH).unwrap().subsec_nanos()` to get an actual varying nanosecond value.

### 2. Potential integer overflow in backoff computation (MEDIUM SEVERITY)

In retry.rs, line 26-27:
```rust
let multiplier = 1u64 << attempt;
let base_ms = base_delay.as_millis() as u64 * multiplier;
```
If `attempt >= 64`, `1u64 << attempt` will panic in debug mode (overflow). Should use `1u64.checked_shl(attempt).unwrap_or(u64::MAX)` and `saturating_mul`.

### 3. Duplicated `Sender` enum between transport and pool (MEDIUM SEVERITY)

The `Sender` enum in transport.rs is structurally identical to `PoolHandleSender` in pool.rs. Should either unify or provide a `From` impl for orchestrator convenience.

### 4. Redirect body is not consumed before following redirect (MEDIUM SEVERITY)

The `execute_with_redirects` function follows redirects without consuming the response body. For HTTP/1.1, failing to consume the body will leave the connection broken. Must `.collect().await` on redirect response bodies.

### 5. Return type mismatch between `with_retry` and `execute_request` (MEDIUM SEVERITY)

`with_retry` returns `Result<ResponseData, DownloadError>` but `execute_request` returns `Result<TransportResult, DownloadError>`. The orchestrator will need adapter logic.

## Moderate Issues

### 6. Missing 308 redirect test

Plan specifies tests for 307 AND 308. Only 307 is tested.

### 7. Host header does not include non-standard port

Plan states to include port if non-standard. Implementation unconditionally uses just the host string.

### 8. No backoff cap / maximum delay

No upper bound on delay. Could produce very long waits.

### 9. `backoff_increases_exponentially` test is fragile

Test depends on jitter being deterministic (which it is due to bug #1).

## Minor Issues

### 10. `is_retryable` is not `pub(crate)` for testability

### 11. `tracing::debug!` missing in `compute_backoff`

Plan called for debug logging of backoff computation.

### 12. Duration import already exists in types.rs -- no issue
