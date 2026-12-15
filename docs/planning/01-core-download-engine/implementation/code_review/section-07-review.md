# Review: Section 07 - Batch Orchestrator, Tracing, and Public API

## Summary

The implementation covers the core orchestrator logic, public API surface, and the `plain_mode` addition to the connection pool for testing. It follows the plan's five-phase structure and includes 14 tests. There are several findings.

---

## HIGH SEVERITY

### 1. Panicked task URL is silently lost, producing wrong error for non-timed-out batches

When a JoinSet task panics, the JoinError does not carry the URL string. The code logs the error but does NOT insert anything into `result_map`. In Phase 4, missing URLs are assumed to be timeouts (`DownloadError::Timeout`). The plan says panicked tasks should produce `DownloadError::ConnectionFailed("task panicked: ...")`.

### 2. `resolve_collision_free_path` from naming.rs is never used -- file overwrites possible

The orchestrator generates a filename and writes directly without collision detection. When two different URLs produce the same filename (e.g., two `photo.jpg` from different hosts with UrlBased naming), the second write silently overwrites the first.

---

## MEDIUM SEVERITY

### 3. Connection lifecycle logic duplicated between download_one and follow_cross_host_redirect

~30 lines of identical match-on-result/match-on-sender code appears in both methods. Should be extracted into a helper.

### 4. Cross-host redirect does not acquire per-host semaphore for new host

When a cross-host redirect occurs, the redirect target host gets unbounded concurrency. The original host's permit is held but the new host has no limit applied.

### 5. `#[allow(dead_code)]` on dns_cache and tls_config fields in Downloader

These fields are stored but never accessed - the pool owns its own Arc clones. Could be removed.

---

## LOW SEVERITY

### 6. Content hash truncated to 16 hex chars even for metadata (not just ContentHash naming)

For metadata sidecars, full SHA-256 would be more appropriate than the truncated 16-char version.

### 7. `plain_mode: bool` field in production ConnectionPool struct

The field and branch exist in production code. Could be behind `#[cfg(test)]` to avoid dead code in production.

### 8. Missing tests for write_metadata and write_summary paths

No test exercises `write_metadata = true` or `write_summary = true`.

### 9. batch_timeout test assertion is weak

Only checks for `Failure` variant, not specifically `DownloadError::Timeout`.
