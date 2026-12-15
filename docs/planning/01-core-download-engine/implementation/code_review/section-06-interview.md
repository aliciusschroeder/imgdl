# Code Review Interview: Section 06 - Transport

## Auto-fixes Applied

1. **Jitter broken (HIGH)** - Fixed `Instant::now().elapsed()` to use `SystemTime::now().duration_since(UNIX_EPOCH)` for actual varying nanoseconds
2. **Overflow in backoff (MEDIUM)** - Added `checked_shl` + `saturating_mul` + `saturating_add` for safe arithmetic
3. **Redirect body not consumed (MEDIUM)** - Added `.collect().await` on redirect response body before reusing H1 sender
4. **Missing 308 test** - Added `follows_308_redirect` test
5. **Missing tracing::debug in compute_backoff** - Added debug logging with attempt, base_ms, jitter fields
6. **is_retryable visibility** - Changed from `fn` to `pub(crate) fn` for testability and orchestrator reuse

## User Decisions

### Sender type duplication
**Decision:** Add `From<PoolHandleSender> for Sender` impl now
**Applied:** Yes - added `impl From<crate::pool::PoolHandleSender> for Sender` conversion

### Retry generics
**Decision:** Make `with_retry` generic over success type `T`
**Applied:** Yes - changed signature from `Result<ResponseData, DownloadError>` to `Result<T, DownloadError>`, tests updated with turbofish where needed

## Let Go (No Action)

- **Host header port** - Caller (orchestrator) responsibility to format host:port
- **Backoff cap** - Default max_retries=3, max delay ~800ms+jitter, not a practical concern
- **Fragile backoff test** - Fixed by jitter fix (now actually random), and exponential component guarantees ordering
