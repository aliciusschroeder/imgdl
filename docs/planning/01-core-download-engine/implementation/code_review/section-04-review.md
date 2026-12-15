# Code Review: Section 04 - Output Layer

## CRITICAL: Compilation Failure (AsyncWriteExt import in test)

The test `collision_handling_appends_numeric_suffix` calls `f1.write_all(b"first").await` but `AsyncWriteExt` was removed from imports. Needs re-adding in test module.

## HIGH: URL fragment handling

`url_based_name`, `extension_from_url`, and `file_header_name` only strip query params (`?`) but not URL fragments (`#fragment`).

## HIGH: truncate_filename byte vs character slicing

`truncate_filename` slices at byte index 200, which would panic on multi-byte UTF-8. Currently safe due to ASCII sanitization, but fragile.

## MEDIUM: writer.rs test `uses_atomic_create_new` is misleading

Test just does a basic write/read - doesn't test `create_new` behavior. `write_image` uses `tokio::fs::write` which overwrites.

## MEDIUM: `pub` vs `pub(crate)` on naming/writer functions

Functions are `pub` but parent module is `pub(crate)`, so effectively crate-private. Could be more explicit.

## MEDIUM: `extract_host` strips port numbers

Different ports on same host would be grouped together in per-host stats.

## LOW: AVIF vs HEIC false positive, duplicate URL parsing logic, trivial metadata tests
