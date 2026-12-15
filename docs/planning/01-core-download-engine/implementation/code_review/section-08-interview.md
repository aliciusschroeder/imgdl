# Code Review Interview: Section 08 - Integration Tests

## User Decisions

### 1. `new_plain` public API (HIGH — review item #1)
**Decision:** Keep `#[doc(hidden)] pub`
**Rationale:** This is an internal crate with no external consumers. The `#[doc(hidden)]` approach is pragmatic and simple.

### 2. `downloader_reuse_across_batches` timing (MEDIUM — review item #4)
**Decision:** Keep as-is
**Rationale:** Connection reuse is an internal optimization. Both the orchestrator unit test and this integration test verify the Downloader can be reused. Timing assertions would be flaky.

## Auto-fixes Applied

### 3. Renamed `http2_multiplexing_timing_proof` → `concurrent_downloads_timing_proof` (LOW — review item #7)
The test tests HTTP/1.1 connection pooling concurrency, not HTTP/2 multiplexing. Renamed for accuracy.

### 4. Added request count verification to `retry_503_then_200` (LOW — review item #6)
Added `server.received_requests()` assertion to verify exactly 2 requests were made, matching the pattern in `retry_429_then_200`.

### 5. Added `r.url` assertions to `mixed_success_and_failure` (LOW — review item #11)
Added URL-based ordering assertions (e.g., `results[0].url.contains("/ok1.jpg")`) to verify results are returned in input order.

### 6. Removed unused `DownloadResult` import (MEDIUM — review item #2)
The type is only used via inference, not in explicit type annotations. Removed to eliminate compiler warning.

## Items Let Go

- #3: 500ms vs 200ms batch timeout — intentional for CI stability
- #5: `serde_json` is a regular dep, not a concern
- #8: Relative Location header — works fine, tested in transport unit tests
- #9: Catch-all mock — appropriate for the test
- #10: 500 retry behavior — covered by retry unit tests
