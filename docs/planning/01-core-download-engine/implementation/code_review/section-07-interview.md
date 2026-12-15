# Section 07 Code Review Interview

## Decisions

### #1 Panicked task URL lost (HIGH) -> Auto-fix
Track in-flight URLs so panicked tasks get `ConnectionFailed("task panicked")` instead of `Timeout`.

### #2 File collision handling (HIGH) -> User: Skip
User chose "Simple overwrite is fine" for v1. Not adding `resolve_collision_free_path`.

### #3 Duplicated connection lifecycle (MEDIUM) -> Auto-fix
Extract into helper function.

### #4 Redirect semaphore (MEDIUM) -> Let go
Cross-host redirects are rare edge case. Acceptable for v1.

### #5 Dead fields on Downloader (MEDIUM) -> Auto-fix
Remove `dns_cache` and `tls_config` fields since pool owns its own clones.

### #6 Hash truncation (LOW) -> Let go
Consistent 16-char truncation is fine.

### #7 plain_mode in production (LOW) -> Let go
Trivially cheap branch, not worth cfg(test) complexity.

### #8 Missing metadata/summary tests (LOW) -> Let go
Section-08 integration tests will cover.

### #9 Weak batch_timeout assertion (LOW) -> Auto-fix
Tighten to check for Timeout specifically.
