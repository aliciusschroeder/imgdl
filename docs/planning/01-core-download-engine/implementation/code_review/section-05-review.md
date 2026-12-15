# Section 05: Connection Pool -- Code Review

## [CRITICAL] HTTP/2 at-capacity tasks hang indefinitely -- no wake mechanism

`h2_action()` / `scale_or_wait()` / `acquire()` loop: When all HTTP/2 connections return `Poll::Pending` from `poll_ready()` and pool is at `connections_per_host`, tasks wait on `notify.notified()` but nobody ever calls `notify_one()` for HTTP/2 stream capacity recovery.

Fix: Have transport layer call a `pool.notify_h2_stream_complete()` after each request, or add a timeout-retry loop.

## [CRITICAL] Early return in `h2_action` leaks dead connections

If a Ready connection is found before all dead connections are collected, the function returns immediately without cleaning up the dead connections found so far. This inflates `connections.len()` and can prevent scaling.

Fix: Do cleanup pass first, then find ready connection.

## [IMPORTANT] Timeout on first TCP address aborts without trying remaining

`Err(_) => return Err(DownloadError::Timeout)` in `open_connection_inner` returns immediately on first address timeout without trying subsequent addresses.

Fix: Record the timeout error and continue to next address.

## [IMPORTANT] No Drop-based return for HTTP/1.1 -- connection leak on panic

Manual `return_h1_connection()` is not panic-safe. If caller panics, the H1 connection slot is permanently leaked.

## [IMPORTANT] `acquire` loop has no iteration bound or timeout

Plan states "Use a loop with a reasonable iteration bound." Current implementation loops indefinitely.

## [IMPORTANT] `open_and_insert` panics if host pool entry was removed

Success path uses `.expect()` which could panic if entry was removed between lock release and re-acquire.

## [IMPORTANT] Missing test: concurrent acquire does not exceed connections_per_host

## [IMPORTANT] Missing test: acquire respects connections_per_host limit

## [SUGGESTION] `check_h2_ready` allocates new Arc<NoopWake> on every call - use static waker

## [SUGGESTION] `HostKey` String allocation on every acquire call

## [SUGGESTION] `notify_one()` only wakes single waiter -- multiple may starve

## [SUGGESTION] Missing test: HTTP/2 builder configuration verification

## [NITPICK] Test variable naming h1/h2 confusing with protocol names

## [NITPICK] `return_h1_connection` silently ignores missing connection_id
