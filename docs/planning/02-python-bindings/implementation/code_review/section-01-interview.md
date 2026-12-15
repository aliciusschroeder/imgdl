# Code Review Interview: Section 01 - Config

## User Decisions

### 1. buffer_size type cast (CRITICAL)
**Finding:** `buffer_size` was `usize` (64-bit) but core's `stream_window_size` is `u32`. `as u32` silently truncates.
**Decision:** Change Python-side type to `u32` to match core type.
**Applied:** Yes - changed field and constructor parameter to `u32`.

### 2. python_config_to_core return type (SIGNATURE DEVIATION)
**Finding:** Plan specifies `-> PyResult<Config>` but implementation returned `Config` directly.
**Decision:** Wrap in `PyResult` for forward compatibility.
**Applied:** Yes - function now returns `PyResult<imgdl_core::Config>`.

## Auto-fixes

### 3. Negative timeout validation
**Finding:** Negative `f64` values would cause `Duration::from_secs_f64` to panic.
**Fix:** Added validation in constructor rejecting negative values for `connect_timeout_secs`, `request_timeout_secs`, and `batch_timeout_secs`.
**Applied:** Yes.

### 4. Debug derive
**Finding:** Needed `#[derive(Debug)]` on Config for test ergonomics.
**Fix:** Added derive.
**Applied:** Yes.

## Let Go

### 5. Semantic mismatch documentation
The plan incorrectly says `buffer_size` maps to core `buffer_size`. The core has `stream_window_size`. Implementation correctly maps to it. Not worth blocking on plan inaccuracy.

### 6. Removed placeholder functions
`hello()` and `add()` referenced non-existent core functions. Had to be removed for compilation.

### 7. Error message content test
Cannot test PyO3 error message content without Python interpreter initialization. Dropped this test.
