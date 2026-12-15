# Code Review Interview: Section 04 - Output Layer

## Triage Summary

| # | Finding | Severity | Action |
|---|---------|----------|--------|
| 1 | Missing AsyncWriteExt in test | Critical | Auto-fix |
| 2 | URL fragment handling gaps | High | Auto-fix |
| 3 | Byte vs char truncation | High | Auto-fix |
| 4 | Misleading test name (uses_atomic_create_new) | Medium | Auto-fix (rename) |
| 5 | pub vs pub(crate) on functions | Medium | Let go - parent module constrains visibility |
| 6 | extract_host strips port | Medium | Let go - CDNs don't use non-standard ports |
| 7 | AVIF/HEIC, trivial tests | Low | Let go |

## Auto-fixes Applied

1. **AsyncWriteExt import:** Added `use tokio::io::AsyncWriteExt;` in naming.rs test module
2. **URL fragment stripping:** Updated `url_based_name`, `extension_from_url`, `file_header_name` to strip `#` fragments
3. **Char-safe truncation:** Changed `truncate_filename` to use `.char_indices()` for safe multi-byte handling
4. **Test rename:** Renamed `uses_atomic_create_new` to `writes_complete_content` to match actual behavior
