# Code Review: Section 01 - Config

CRITICAL ISSUE - Lossy type cast in buffer_size to stream_window_size mapping:

At line 165 of config.rs, the implementation casts `config.buffer_size` (usize) to `u32` with `as u32`. The Python-side field `buffer_size` is `usize` (64 bits on most platforms), while the core's `stream_window_size` is `u32`. If a user passes a value larger than u32::MAX (4,294,967,295), this silently truncates via wrapping. This should use `u32::try_from(config.buffer_size)` with a proper error, or the Python-side type should be `u32` to match.

SEMANTIC MISMATCH - buffer_size vs stream_window_size naming confusion:

The plan's field mapping table says Python `buffer_size` maps to core `buffer_size` with 'Direct copy'. But the core struct has no `buffer_size` field - it has `stream_window_size`. The implementation correctly maps to `stream_window_size`, but the plan is incorrect. This deserves documentation.

SIGNATURE DEVIATION - python_config_to_core return type:

The plan specifies `-> PyResult<imgdl_core::Config>`, but the implementation returns `imgdl_core::Config` directly. This means if future sections expect to call this function and handle errors via `?`, they will need a signature change.

MINOR - No validation for negative/zero timeout values:

The constructor performs no validation on numeric fields. A user could pass `connect_timeout_secs = -1.0`, which would cause `Duration::from_secs_f64` to panic. Basic range checks should be added.

MINOR - Removed placeholder functions from lib.rs:

The `hello()` and `add()` example functions were removed. These referenced core functions that don't exist, so they couldn't compile.

TEST COVERAGE - Tests are solid but could be more defensive:

One gap: no test verifies the error message content for invalid naming strategies.
