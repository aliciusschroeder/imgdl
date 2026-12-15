# Code Review Interview: Section 04 - Download Function

## User Decisions

### 1. Downloader caching (MEDIUM)
**Finding:** New Downloader created per call defeats connection pooling.
**Decision:** Cache Downloader in OnceLock alongside runtime.
**Applied:** Yes - added `get_downloader()` to runtime.rs with OnceLock<Downloader>.

## Auto-fixes

### 2. Fast test timeouts
**Finding:** Tests connect to localhost:1 with default 10s timeout.
**Fix:** Created `fast_config()` helper with 0.5s timeouts and 0 retries.
**Applied:** Yes.

## Let Go

- **py.detach()** - Correct PyO3 0.28 API (reviewer was incorrect about this)
- **No BatchError** - Core API returns `Vec<DownloadResult>` directly, no BatchError type exists
- **Unused imports** - Will be cleaned in section-05/06
- **Duplicated defaults** - with_defaults() is simple and clear, not worth abstracting
- **Module registration empty** - Deferred to section-05 as planned
