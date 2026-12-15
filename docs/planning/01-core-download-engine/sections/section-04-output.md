# Section 04: Output Layer

## Overview

This section covers all five output-layer modules that handle file naming, content validation, file writing, per-file metadata sidecars, and batch summary generation. These modules live under `crates/core/src/output/` and are standalone utilities depending only on the types defined in section-01-setup (`Config`, `NamingStrategy`, `DownloadError`, `DownloadResult`, `DownloadOutcome`).

**Depends on:** section-01-setup (types, config, and Cargo.toml dependencies must exist)
**Blocks:** section-07-orchestrator, section-08-integration
**Parallelizable with:** section-02-dns, section-03-tls

## Files to Create

- `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/output/mod.rs`
- `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/output/naming.rs`
- `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/output/validation.rs`
- `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/output/writer.rs`
- `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/output/metadata.rs`
- `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/output/summary.rs`

## Files to Modify

- `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/lib.rs` -- add `mod output;` declaration

## Required Dependencies (from section-01-setup)

These must already be in `crates/core/Cargo.toml` (added by section-01-setup):

- `sha2 = "0.10"` -- SHA-256 for content-hash naming
- `serde = { version = "1", features = ["derive"] }` -- serialization for metadata/summary
- `serde_json = "1"` -- JSON output
- `chrono = { version = "0.4", default-features = false, features = ["clock"] }` -- ISO 8601 timestamps
- `bytes = "1"` -- `Bytes` type used in validation
- `http = "1"` -- `HeaderMap` type used in validation
- `tokio = { version = "1", features = ["full"] }` -- async file I/O
- `tempfile = "3"` (dev-dependency) -- isolated test directories

## Required Types (from section-01-setup)

The following types must exist in `crates/core/src/config.rs` and `crates/core/src/types.rs`:

```rust
// config.rs
pub enum NamingStrategy {
    UrlBased,
    Sequential,
    ContentHash,
    FileHeader,
}

pub struct Config {
    // ... including:
    pub naming_strategy: NamingStrategy,
    pub write_metadata: bool,    // default: false
    pub write_summary: bool,     // default: false
    // ... other fields
}

// types.rs
pub enum DownloadError {
    // ... including:
    ValidationFailed(String),
    WriteError(String),
    // ... other variants
}

pub struct DownloadResult {
    pub url: String,
    pub outcome: DownloadOutcome,
}

pub enum DownloadOutcome {
    Success {
        path: PathBuf,
        size_bytes: u64,
        content_hash: Option<String>,
        elapsed: Duration,
    },
    Failure {
        error: DownloadError,
        elapsed: Duration,
        retries_attempted: u32,
    },
}
```

---

## Tests

Tests are written first. Each submodule has inline `#[cfg(test)] mod tests` blocks.

### output/naming.rs Tests

```rust
#[cfg(test)]
mod tests {
    use super::*;

    // Test: UrlBased extracts filename from simple URL path
    // e.g. "https://example.com/images/photo.jpg" -> "photo.jpg"
    #[test]
    fn url_based_extracts_filename_from_path() { todo!() }

    // Test: UrlBased sanitizes special characters in filename
    // Non-alphanumeric chars except '.' and '-' become '_'
    // e.g. "photo (1).jpg" -> "photo__1_.jpg"
    #[test]
    fn url_based_sanitizes_special_characters() { todo!() }

    // Test: UrlBased falls back to URL hash when no path segment
    // e.g. "https://example.com/" -> hash-based name
    #[test]
    fn url_based_falls_back_to_hash_when_no_path() { todo!() }

    // Test: UrlBased preserves file extension
    #[test]
    fn url_based_preserves_extension() { todo!() }

    // Test: Sequential generates zero-padded filenames (001.jpg, 002.jpg)
    #[test]
    fn sequential_generates_zero_padded_names() { todo!() }

    // Test: Sequential infers extension from URL or magic bytes
    #[test]
    fn sequential_infers_extension() { todo!() }

    // Test: ContentHash generates SHA-256 based filename (16 hex chars)
    #[test]
    fn content_hash_generates_sha256_filename() { todo!() }

    // Test: ContentHash produces different names for different content
    #[test]
    fn content_hash_differs_for_different_content() { todo!() }

    // Test: ContentHash produces same name for identical content
    #[test]
    fn content_hash_same_for_identical_content() { todo!() }

    // Test: FileHeader detects JPEG from magic bytes (FF D8 FF)
    #[test]
    fn file_header_detects_jpeg() { todo!() }

    // Test: FileHeader detects PNG from magic bytes (89 50 4E 47)
    #[test]
    fn file_header_detects_png() { todo!() }

    // Test: FileHeader detects GIF from magic bytes (47 49 46 38)
    #[test]
    fn file_header_detects_gif() { todo!() }

    // Test: FileHeader detects WebP from magic bytes (52 49 46 46 ... 57 45 42 50)
    #[test]
    fn file_header_detects_webp() { todo!() }

    // Test: FileHeader falls back to .bin for unknown format
    #[test]
    fn file_header_falls_back_to_bin() { todo!() }

    // Test: Collision handling appends numeric suffix when file exists
    // Uses tokio::fs::OpenOptions::create_new(true) for atomic creation
    #[tokio::test]
    async fn collision_handling_appends_numeric_suffix() { todo!() }

    // Test: Very long filenames are truncated to 200 characters
    #[test]
    fn long_filenames_truncated_to_200_chars() { todo!() }
}
```

### output/validation.rs Tests

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use bytes::Bytes;
    use http::HeaderMap;

    // Test: passes for valid response with matching content-length
    #[test]
    fn passes_valid_response_with_matching_content_length() { todo!() }

    // Test: passes when no Content-Length header present
    #[test]
    fn passes_when_no_content_length_header() { todo!() }

    // Test: rejects zero-byte response body
    #[test]
    fn rejects_zero_byte_body() { todo!() }

    // Test: rejects content-length mismatch (header says 1000, got 500)
    #[test]
    fn rejects_content_length_mismatch() { todo!() }

    // Test: passes when content-length matches exactly
    #[test]
    fn passes_exact_content_length_match() { todo!() }
}
```

### output/writer.rs Tests

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use bytes::Bytes;
    use tempfile::TempDir;

    // Test: write_image() writes bytes to specified path
    #[tokio::test]
    async fn writes_bytes_to_path() { todo!() }

    // Test: written bytes match input exactly
    #[tokio::test]
    async fn written_bytes_match_input() { todo!() }

    // Test: returns WriteError on permission denied
    #[tokio::test]
    async fn returns_write_error_on_permission_denied() { todo!() }

    // Test: uses atomic create_new for collision safety
    #[tokio::test]
    async fn uses_atomic_create_new() { todo!() }
}
```

### output/metadata.rs Tests

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use tempfile::TempDir;

    // Test: metadata JSON contains all expected fields
    #[tokio::test]
    async fn metadata_contains_all_fields() { todo!() }

    // Test: metadata filename is image filename + .json
    #[test]
    fn metadata_filename_appends_json() { todo!() }

    // Test: metadata content_hash is populated when provided
    #[test]
    fn metadata_content_hash_populated() { todo!() }

    // Test: metadata downloaded_at is valid ISO 8601 timestamp
    #[tokio::test]
    async fn metadata_has_valid_iso_timestamp() { todo!() }

    // Test: metadata headers map contains response headers
    #[tokio::test]
    async fn metadata_contains_response_headers() { todo!() }

    // Test: metadata is valid JSON (deserializable)
    #[tokio::test]
    async fn metadata_is_valid_json() { todo!() }
}
```

### output/summary.rs Tests

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use tempfile::TempDir;

    // Test: summary JSON contains config, total_urls, unique_urls, successful, failed
    #[tokio::test]
    async fn summary_contains_expected_fields() { todo!() }

    // Test: summary per_host_stats has correct request counts per host
    #[tokio::test]
    async fn summary_per_host_stats_correct() { todo!() }

    // Test: summary total_bytes matches sum of successful download sizes
    #[tokio::test]
    async fn summary_total_bytes_correct() { todo!() }

    // Test: summary is written to output_dir/summary.json
    #[tokio::test]
    async fn summary_written_to_correct_path() { todo!() }

    // Test: summary is valid JSON (deserializable)
    #[tokio::test]
    async fn summary_is_valid_json() { todo!() }
}
```

---

## Implementation Details

### output/mod.rs

The module entry point declares and re-exports the five submodules. All submodules are `pub(crate)` -- they are used internally by the orchestrator but not exposed in the public API.

```rust
pub(crate) mod naming;
pub(crate) mod validation;
pub(crate) mod writer;
pub(crate) mod metadata;
pub(crate) mod summary;
```

### output/naming.rs -- Filename Generation

This module provides a single public function:

```rust
/// Generate a filename for a downloaded image based on the configured naming strategy.
///
/// - `url`: the original URL (used for UrlBased extraction and extension inference)
/// - `index`: the position in the batch (used for Sequential naming)
/// - `bytes`: the downloaded image bytes (used for ContentHash and FileHeader detection)
/// - `strategy`: which naming strategy to apply
pub fn generate_filename(
    url: &str,
    index: usize,
    bytes: &[u8],
    strategy: &NamingStrategy,
) -> String
```

**Strategy implementations:**

**UrlBased:** Parse the URL, extract the last path segment. Sanitize it by replacing any character that is not alphanumeric, `.`, or `-` with `_`. If the URL has no usable path segment (e.g., just `/` or empty), fall back to generating a hash of the full URL as the filename (use a truncated SHA-256 hex like ContentHash). Preserve the original file extension from the URL.

**Sequential:** Format as zero-padded three-digit index with extension: `format!("{:03}.{}", index, ext)`. The extension is inferred first from the URL path (extract the part after the last `.`), and if unavailable, from magic byte detection on the content.

**ContentHash:** Compute SHA-256 of the entire `bytes` slice using the `sha2` crate (`Sha256::digest(bytes)`). Truncate to the first 32 hex characters. Extension from URL or magic bytes. Example result: `a1b2c3d4e5f6a7b8.jpg`.

**FileHeader:** Detect the image format from the first 4-12 bytes of `bytes` using magic byte signatures. Replace the URL-derived extension with the detected one. Use the UrlBased filename stem but swap the extension. Magic byte table:

| Bytes                                           | Format    | Extension |
| ----------------------------------------------- | --------- | --------- |
| `FF D8 FF`                                      | JPEG      | `.jpg`    |
| `89 50 4E 47`                                   | PNG       | `.png`    |
| `47 49 46 38`                                   | GIF       | `.gif`    |
| `52 49 46 46 .... 57 45 42 50` (RIFF....WEBP)   | WebP      | `.webp`   |
| `00 00 00 .. 66 74 79 70` (...ftyp at offset 4) | AVIF/HEIC | `.avif`   |
| Anything else                                   | Unknown   | `.bin`    |

Provide a helper function for magic byte detection that is reused by both `FileHeader` and `Sequential` strategies:

```rust
/// Detect image format from magic bytes, returning the file extension (with leading dot).
fn detect_extension_from_magic_bytes(bytes: &[u8]) -> &'static str
```

Also provide a helper to extract the extension from a URL path:

```rust
/// Extract file extension from URL path, returning None if not found.
fn extension_from_url(url: &str) -> Option<String>
```

**Filename length truncation:** If the generated filename (before extension) exceeds 200 characters, truncate it to 200 characters. This prevents filesystem errors on systems with 255-byte filename limits.

**Collision handling:** This is handled at write time, not in `generate_filename`. The function in `writer.rs` (or a companion function here) uses `tokio::fs::OpenOptions::new().create_new(true).write(true).open(path)` for atomic file creation. If the open fails with `AlreadyExists`, append a numeric suffix and retry:

- `image.jpg` -> `image_1.jpg` -> `image_2.jpg` -> ...

Provide a public async function for collision-safe path resolution:

```rust
/// Resolve a filename to a collision-free path in the given directory.
/// Uses atomic create_new to avoid TOCTOU races.
/// Returns the final PathBuf and the opened File handle.
pub async fn resolve_collision_free_path(
    dir: &Path,
    filename: &str,
) -> Result<(PathBuf, tokio::fs::File), DownloadError>
```

### output/validation.rs -- Content Validation

A synchronous validation function that checks response data before writing to disk:

```rust
/// Validate a downloaded response body against its headers.
///
/// Checks:
/// 1. Zero-byte rejection: empty body returns ValidationFailed
/// 2. Content-Length mismatch: if header present, must match actual body length
///
/// Truncation detection is handled by hyper during body collection (connection
/// close before all bytes received surfaces as ConnectionFailed), so it does
/// not need to be checked here.
pub fn validate_response(
    bytes: &Bytes,
    headers: &HeaderMap,
) -> Result<(), DownloadError>
```

Implementation details:

- Check `bytes.len() == 0` first; return `DownloadError::ValidationFailed("empty response body".into())`.
- Check if `headers` contains a `content-length` header. If present, parse it to `usize`. If the parsed value differs from `bytes.len()`, return `DownloadError::ValidationFailed(format!("content-length mismatch: expected {expected}, got {actual}"))`.
- If no `Content-Length` header is present, or if all checks pass, return `Ok(())`.

This function is synchronous (no async needed) because it operates purely on in-memory data.

### output/writer.rs -- Async File Writing

```rust
/// Write image bytes to disk at the specified path.
///
/// Uses tokio::fs::write() for simplicity since images are <500kB.
/// The parent directory must already exist (created by the orchestrator at batch start).
/// Maps I/O errors to DownloadError::WriteError.
pub async fn write_image(
    bytes: &Bytes,
    path: &Path,
) -> Result<(), DownloadError>
```

Implementation: call `tokio::fs::write(path, bytes).await` and map any `std::io::Error` to `DownloadError::WriteError(err.to_string())`.

This is intentionally simple. The `Bytes` type is reference-counted, so passing it here does not copy data. For <500kB images, a single write call is efficient.

Note: the orchestrator (section-07) calls `resolve_collision_free_path` from `naming.rs` to get an open file handle with `create_new`, then writes directly to that handle rather than calling this `write_image` function with a path. However, `write_image` is still useful as a standalone utility for metadata and summary writing, and as a simpler path when collision handling is not needed.

### output/metadata.rs -- Per-File Metadata Sidecar

When `config.write_metadata` is true, a JSON sidecar file is written alongside each successfully downloaded image.

```rust
/// Metadata about a single downloaded file, serialized as JSON sidecar.
#[derive(Serialize)]
pub(crate) struct FileMetadata {
    pub url: String,
    pub filename: String,
    pub size_bytes: u64,
    pub content_hash: Option<String>,   // SHA-256 hex, computed when metadata is enabled
    pub content_type: Option<String>,   // From Content-Type response header
    pub elapsed_ms: f64,
    pub downloaded_at: String,          // ISO 8601 timestamp via chrono::Utc::now()
    pub headers: HashMap<String, String>, // Selected response headers
}
```

Provide a function to write the sidecar:

```rust
/// Write a metadata sidecar JSON file for a downloaded image.
///
/// The sidecar filename is the image filename with `.json` appended.
/// For example: `photo.jpg` -> `photo.jpg.json`.
///
/// The `headers` parameter should contain selected response headers
/// (Content-Type, Content-Length, ETag, Last-Modified, etc.).
pub(crate) async fn write_metadata_sidecar(
    image_path: &Path,
    metadata: &FileMetadata,
) -> Result<(), DownloadError>
```

Implementation:

- Compute the sidecar path: `image_path` with `.json` appended to the full filename (not replacing the extension -- `photo.jpg.json`, not `photo.json`).
- Serialize `metadata` with `serde_json::to_string_pretty()`.
- Write to disk with `tokio::fs::write()`.
- Map errors to `DownloadError::WriteError`.

The `downloaded_at` field should be set by the caller using `chrono::Utc::now().to_rfc3339()` at the time of download completion.

The `headers` field is a `HashMap<String, String>` of selected response headers. The caller (orchestrator) extracts relevant headers from the `HeaderMap` and converts them to string key-value pairs.

### output/summary.rs -- Batch Summary

When `config.write_summary` is true, a `summary.json` file is written to the output directory after all downloads in a batch complete.

```rust
/// Summary of an entire batch download operation.
#[derive(Serialize)]
pub(crate) struct BatchSummary {
    pub config: Config,           // The full config used (Config derives Serialize)
    pub total_urls: usize,        // Total input URLs (including duplicates)
    pub unique_urls: usize,       // Unique URLs after deduplication
    pub successful: usize,        // Count of successful downloads
    pub failed: usize,            // Count of failed downloads
    pub total_bytes: u64,         // Sum of all successfully downloaded bytes
    pub total_elapsed_ms: f64,    // Wall-clock time for the entire batch
    pub per_host_stats: HashMap<String, HostStats>,
    pub results: Vec<ResultSummary>,
}

/// Per-host aggregate statistics.
#[derive(Serialize)]
pub(crate) struct HostStats {
    pub requests: usize,
    pub successful: usize,
    pub failed: usize,
    pub total_bytes: u64,
    pub avg_elapsed_ms: f64,
}

/// Compact per-URL result for the summary.
#[derive(Serialize)]
pub(crate) struct ResultSummary {
    pub url: String,
    pub success: bool,
    pub size_bytes: Option<u64>,
    pub elapsed_ms: f64,
    pub error: Option<String>,
}
```

Provide a function to generate and write the summary:

```rust
/// Write a batch summary JSON file to the output directory.
///
/// Computes aggregate statistics from the download results and writes
/// `summary.json` to `output_dir`.
pub(crate) async fn write_batch_summary(
    output_dir: &Path,
    config: &Config,
    results: &[DownloadResult],
    total_urls: usize,
    unique_urls: usize,
    batch_elapsed: Duration,
) -> Result<(), DownloadError>
```

Implementation:

- Iterate over `results` to compute `successful`, `failed`, `total_bytes`.
- Group results by host (extract host from each URL) to build `per_host_stats`.
- For each `HostStats`, compute `avg_elapsed_ms` as the mean of individual elapsed times for that host.
- Build `results: Vec<ResultSummary>` as a compact representation of each `DownloadResult`.
- Serialize the `BatchSummary` with `serde_json::to_string_pretty()`.
- Write to `output_dir.join("summary.json")` via `tokio::fs::write()`.
- Map errors to `DownloadError::WriteError`.

### lib.rs Modification

Add the `output` module declaration to `lib.rs`. The output module is `pub(crate)` -- not exposed in the public API. Only the orchestrator (section-07) calls into it.

```rust
mod output;
```

This should be added alongside the other module declarations that section-01-setup creates. The output module will not be publicly re-exported.

---

## Implementation Notes

- All file paths in this section use absolute paths under `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/output/`.
- The `validate_response` function is synchronous and does not need `async` since it operates on in-memory `Bytes` and `HeaderMap`.
- The `generate_filename` function is also synchronous. Only the collision resolution (which touches the filesystem) is async.
- The `sha2` crate is used for both `ContentHash` naming and for computing `content_hash` in metadata. Use `sha2::Sha256` with `sha2::Digest` trait.
- The `chrono` crate is used only in `metadata.rs` for the `downloaded_at` field. Use `chrono::Utc::now().to_rfc3339()`.
- The `Config` struct must derive `Serialize` (done in section-01-setup) for inclusion in the batch summary.
- Magic byte detection should handle the case where `bytes` is shorter than the signature length (return `.bin` in that case).
- For WebP detection, check bytes 0-3 for `RIFF` and bytes 8-11 for `WEBP`.
- For AVIF/HEIC detection, check bytes 4-7 for `ftyp`.

## Implementation Status

**Status:** Complete

**Files created/modified:**

- `crates/core/src/output/mod.rs` - Module declarations (changed from `pub mod` to `pub(crate) mod`)
- `crates/core/src/output/naming.rs` - Filename generation with 4 strategies + collision handling
- `crates/core/src/output/validation.rs` - Content validation (zero-byte, content-length mismatch)
- `crates/core/src/output/writer.rs` - Async file writing via tokio::fs::write
- `crates/core/src/output/metadata.rs` - Per-file JSON sidecar generation
- `crates/core/src/output/summary.rs` - Batch summary with per-host stats

**Tests:** 36 new tests, all passing (57 total in crate)

**Deviations from plan:**

1. Added `strip_url_query_and_fragment()` helper to handle URL fragments (`#`) in addition to query params - the plan only mentioned query param stripping
2. `truncate_filename` uses `char_indices()` for safe multi-byte UTF-8 handling instead of byte slicing
3. `mod.rs` uses `pub(crate) mod` instead of plan's `pub mod` (aligns with plan's statement that output is internal-only)
4. writer.rs test `uses_atomic_create_new` renamed to `writes_complete_content` since `write_image` uses `tokio::fs::write`, not `create_new` (collision handling lives in `naming::resolve_collision_free_path`)
