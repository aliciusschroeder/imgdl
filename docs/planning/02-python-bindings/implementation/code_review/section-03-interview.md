# Code Review Interview: Section 03 - Runtime

## Auto-fixes

### 1. Race condition between RUNTIME and RUNTIME_THREADS
**Finding:** Two separate OnceLocks could record mismatched state under concurrent access.
**Fix:** Combined into single `OnceLock<RuntimeState>` holding both runtime and thread count.
**Applied:** Yes.

### 2. SIGINT handler error logging
**Finding:** `ctrl_c().await` errors were silently swallowed.
**Fix:** Added `tracing::warn!` on the error path.
**Applied:** Yes.

### 3. spawn_sigint_handler smoke test
**Finding:** No test coverage for spawn_sigint_handler.
**Fix:** Added `test_spawn_sigint_handler_returns_uncancelled`.
**Applied:** Yes.

## Let Go

- **Zombie SIGINT handlers:** Low-risk, each CancellationFlag is cheap, and download_images() calls are infrequent.
- **Memory ordering:** SeqCst is simpler and negligible cost for a flag checked infrequently.
- **mod runtime premature:** Needed for cargo test, section-05 will find it already declared.
