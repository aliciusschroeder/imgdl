# Code Review: Section 04 - Download Function

1. CRITICAL - Uses `py.detach()` — reviewer flagged this but it IS the correct PyO3 0.28 replacement for `allow_threads`. Tests pass with GIL release.

2. OK - No BatchError handling — the core API returns `Vec<DownloadResult>` not `Result<..., BatchError>`. Plan was wrong about core API.

3. OK - No `From<BatchError>` — BatchError doesn't exist in core crate. Correct to omit.

4. OK - No BatchError tests — nothing to test since type doesn't exist.

5. LOW - Missing RuntimeError in docstring. Minor documentation gap.

6. MEDIUM - Downloader created per call (new connection pool each time). Should cache/reuse.

7. MEDIUM - `Config::with_defaults()` duplicates default values from `#[pyo3(signature)]`.

8. LOW - Tests connect to real network (localhost:1). May be slow due to timeouts.

9. LOW - Unused imports.

10. OK - Module registration deferred to section-05 as planned.
