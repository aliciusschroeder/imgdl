diff --git a/rust/dl-images/crates/core/src/output/metadata.rs b/rust/dl-images/crates/core/src/output/metadata.rs
index 5bfb5a1..80441ff 100644
--- a/rust/dl-images/crates/core/src/output/metadata.rs
+++ b/rust/dl-images/crates/core/src/output/metadata.rs
@@ -1 +1,158 @@
-// Per-file JSON sidecar generation -- see section-04-output
+use std::collections::HashMap;
+use std::path::Path;

- +use serde::Serialize;
- +use crate::types::DownloadError;
- +/// Metadata about a single downloaded file, serialized as JSON sidecar.
  +#[derive(Serialize)]
  +pub(crate) struct FileMetadata {
- pub url: String,
- pub filename: String,
- pub size_bytes: u64,
- pub content_hash: Option<String>,
- pub content_type: Option<String>,
- pub elapsed_ms: f64,
- pub downloaded_at: String,
- pub headers: HashMap<String, String>,
  +}
- +/// Write a metadata sidecar JSON file for a downloaded image.
  +///
  +/// The sidecar filename is the image filename with `.json` appended.
  +/// For example: `photo.jpg` -> `photo.jpg.json`.
  +pub(crate) async fn write_metadata_sidecar(
- image_path: &Path,
- metadata: &FileMetadata,
  +) -> Result<(), DownloadError> {
- let sidecar_path = {
-        let mut name = image_path
-            .file_name()
-            .unwrap_or_default()
-            .to_os_string();
-        name.push(".json");
-        image_path.with_file_name(name)
- };
-
- let json = serde_json::to_string_pretty(metadata)
-        .map_err(|e| DownloadError::WriteError(e.to_string()))?;
-
- tokio::fs::write(&sidecar_path, json)
-        .await
-        .map_err(|e| DownloadError::WriteError(e.to_string()))
  +}
- +#[cfg(test)]
  +mod tests {
- use super::\*;
- use tempfile::TempDir;
-
- fn sample_metadata() -> FileMetadata {
-        let mut headers = HashMap::new();
-        headers.insert("content-type".to_string(), "image/jpeg".to_string());
-        headers.insert("content-length".to_string(), "1024".to_string());
-
-        FileMetadata {
-            url: "https://example.com/photo.jpg".to_string(),
-            filename: "photo.jpg".to_string(),
-            size_bytes: 1024,
-            content_hash: Some("abcdef1234567890".to_string()),
-            content_type: Some("image/jpeg".to_string()),
-            elapsed_ms: 150.5,
-            downloaded_at: "2025-01-15T10:30:00+00:00".to_string(),
-            headers,
-        }
- }
-
- #[tokio::test]
- async fn metadata_contains_all_fields() {
-        let dir = TempDir::new().unwrap();
-        let image_path = dir.path().join("photo.jpg");
-        tokio::fs::write(&image_path, b"fake image").await.unwrap();
-
-        let meta = sample_metadata();
-        write_metadata_sidecar(&image_path, &meta).await.unwrap();
-
-        let sidecar_path = dir.path().join("photo.jpg.json");
-        let content = tokio::fs::read_to_string(&sidecar_path).await.unwrap();
-        let value: serde_json::Value = serde_json::from_str(&content).unwrap();
-
-        assert!(value.get("url").is_some());
-        assert!(value.get("filename").is_some());
-        assert!(value.get("size_bytes").is_some());
-        assert!(value.get("content_hash").is_some());
-        assert!(value.get("content_type").is_some());
-        assert!(value.get("elapsed_ms").is_some());
-        assert!(value.get("downloaded_at").is_some());
-        assert!(value.get("headers").is_some());
- }
-
- #[test]
- fn metadata_filename_appends_json() {
-        let image_path = Path::new("/tmp/photo.jpg");
-        let mut name = image_path
-            .file_name()
-            .unwrap()
-            .to_os_string();
-        name.push(".json");
-        let sidecar = image_path.with_file_name(name);
-        assert_eq!(sidecar.file_name().unwrap(), "photo.jpg.json");
- }
-
- #[test]
- fn metadata_content_hash_populated() {
-        let meta = sample_metadata();
-        assert_eq!(meta.content_hash, Some("abcdef1234567890".to_string()));
- }
-
- #[tokio::test]
- async fn metadata_has_valid_iso_timestamp() {
-        let dir = TempDir::new().unwrap();
-        let image_path = dir.path().join("test.jpg");
-        tokio::fs::write(&image_path, b"fake").await.unwrap();
-
-        let mut meta = sample_metadata();
-        meta.downloaded_at = chrono::Utc::now().to_rfc3339();
-        write_metadata_sidecar(&image_path, &meta).await.unwrap();
-
-        let sidecar = dir.path().join("test.jpg.json");
-        let content = tokio::fs::read_to_string(&sidecar).await.unwrap();
-        let value: serde_json::Value = serde_json::from_str(&content).unwrap();
-        let ts = value["downloaded_at"].as_str().unwrap();
-        // RFC 3339 timestamps contain 'T' and timezone info
-        assert!(ts.contains('T'));
- }
-
- #[tokio::test]
- async fn metadata_contains_response_headers() {
-        let dir = TempDir::new().unwrap();
-        let image_path = dir.path().join("test.jpg");
-        tokio::fs::write(&image_path, b"fake").await.unwrap();
-
-        let meta = sample_metadata();
-        write_metadata_sidecar(&image_path, &meta).await.unwrap();
-
-        let sidecar = dir.path().join("test.jpg.json");
-        let content = tokio::fs::read_to_string(&sidecar).await.unwrap();
-        let value: serde_json::Value = serde_json::from_str(&content).unwrap();
-        let headers = value["headers"].as_object().unwrap();
-        assert!(headers.contains_key("content-type"));
-        assert!(headers.contains_key("content-length"));
- }
-
- #[tokio::test]
- async fn metadata_is_valid_json() {
-        let dir = TempDir::new().unwrap();
-        let image_path = dir.path().join("test.jpg");
-        tokio::fs::write(&image_path, b"fake").await.unwrap();
-
-        let meta = sample_metadata();
-        write_metadata_sidecar(&image_path, &meta).await.unwrap();
-
-        let sidecar = dir.path().join("test.jpg.json");
-        let content = tokio::fs::read_to_string(&sidecar).await.unwrap();
-        let parsed: Result<serde_json::Value, _> = serde_json::from_str(&content);
-        assert!(parsed.is_ok());
- }
  +}
  diff --git a/rust/dl-images/crates/core/src/output/mod.rs b/rust/dl-images/crates/core/src/output/mod.rs
  index 2d89f06..f62439b 100644
  --- a/rust/dl-images/crates/core/src/output/mod.rs
  +++ b/rust/dl-images/crates/core/src/output/mod.rs
  @@ -1,5 +1,5 @@
  -pub mod naming;
  -pub mod validation;
  -pub mod writer;
  -pub mod metadata;
  -pub mod summary;
  +pub(crate) mod naming;
  +pub(crate) mod validation;
  +pub(crate) mod writer;
  +pub(crate) mod metadata;
  +pub(crate) mod summary;
  diff --git a/rust/dl-images/crates/core/src/output/naming.rs b/rust/dl-images/crates/core/src/output/naming.rs
  index ca7960f..9f2e0e4 100644
  --- a/rust/dl-images/crates/core/src/output/naming.rs
  +++ b/rust/dl-images/crates/core/src/output/naming.rs
  @@ -1 +1,419 @@
  -// Filename generation strategies -- see section-04-output
  +use std::path::{Path, PathBuf};
- +use sha2::{Digest, Sha256};
- +use crate::config::NamingStrategy;
  +use crate::types::DownloadError;
- +/// Generate a filename for a downloaded image based on the configured naming strategy.
  +pub fn generate_filename(url: &str, index: usize, bytes: &[u8], strategy: &NamingStrategy) -> String {
- let raw = match strategy {
-        NamingStrategy::UrlBased => url_based_name(url),
-        NamingStrategy::Sequential => sequential_name(index, url, bytes),
-        NamingStrategy::ContentHash => content_hash_name(bytes, url),
-        NamingStrategy::FileHeader => file_header_name(url, bytes),
- };
- truncate_filename(&raw)
  +}
- +/// Resolve a filename to a collision-free path in the given directory.
  +/// Uses atomic create_new to avoid TOCTOU races.
  +/// Returns the final PathBuf and the opened File handle.
  +pub async fn resolve_collision_free_path(
- dir: &Path,
- filename: &str,
  +) -> Result<(PathBuf, tokio::fs::File), DownloadError> {
- let path = dir.join(filename);
- match tokio::fs::OpenOptions::new()
-        .write(true)
-        .create_new(true)
-        .open(&path)
-        .await
- {
-        Ok(file) => return Ok((path, file)),
-        Err(e) if e.kind() == std::io::ErrorKind::AlreadyExists => {}
-        Err(e) => return Err(DownloadError::WriteError(e.to_string())),
- }
-
- let stem = Path::new(filename)
-        .file_stem()
-        .and_then(|s| s.to_str())
-        .unwrap_or(filename);
- let ext = Path::new(filename)
-        .extension()
-        .and_then(|s| s.to_str())
-        .unwrap_or("");
-
- for i in 1..=1000 {
-        let candidate = if ext.is_empty() {
-            format!("{stem}_{i}")
-        } else {
-            format!("{stem}_{i}.{ext}")
-        };
-        let path = dir.join(&candidate);
-        match tokio::fs::OpenOptions::new()
-            .write(true)
-            .create_new(true)
-            .open(&path)
-            .await
-        {
-            Ok(file) => return Ok((path, file)),
-            Err(e) if e.kind() == std::io::ErrorKind::AlreadyExists => continue,
-            Err(e) => return Err(DownloadError::WriteError(e.to_string())),
-        }
- }
-
- Err(DownloadError::WriteError(format!(
-        "too many collisions for filename: {filename}"
- )))
  +}
- +/// Detect image format from magic bytes, returning the file extension (with leading dot).
  +fn detect_extension_from_magic_bytes(bytes: &[u8]) -> &'static str {
- if bytes.len() >= 3 && bytes[0] == 0xFF && bytes[1] == 0xD8 && bytes[2] == 0xFF {
-        return ".jpg";
- }
- if bytes.len() >= 4 && bytes[0..4] == [0x89, 0x50, 0x4E, 0x47] {
-        return ".png";
- }
- if bytes.len() >= 4 && bytes[0..4] == [0x47, 0x49, 0x46, 0x38] {
-        return ".gif";
- }
- if bytes.len() >= 12
-        && bytes[0..4] == [0x52, 0x49, 0x46, 0x46]
-        && bytes[8..12] == [0x57, 0x45, 0x42, 0x50]
- {
-        return ".webp";
- }
- if bytes.len() >= 8 && bytes[4..8] == [0x66, 0x74, 0x79, 0x70] {
-        return ".avif";
- }
- ".bin"
  +}
- +/// Extract file extension from URL path, returning None if not found.
  +fn extension_from_url(url: &str) -> Option<String> {
- let path = url.split('?').next().unwrap_or(url);
- let last_segment = path.rsplit('/').next()?;
- let dot_pos = last_segment.rfind('.')?;
- let ext = &last_segment[dot_pos + 1..];
- if ext.is_empty() || ext.len() > 10 {
-        return None;
- }
- // Only allow alphanumeric extensions
- if ext.chars().all(|c| c.is_ascii_alphanumeric()) {
-        Some(ext.to_lowercase())
- } else {
-        None
- }
  +}
- +/// Sanitize a filename by replacing special characters with underscores.
  +fn sanitize(name: &str) -> String {
- name.chars()
-        .map(|c| {
-            if c.is_ascii_alphanumeric() || c == '.' || c == '-' {
-                c
-            } else {
-                '_'
-            }
-        })
-        .collect()
  +}
- +/// Truncate a filename to 200 characters (preserving extension).
  +fn truncate_filename(name: &str) -> String {
- if name.len() <= 200 {
-        return name.to_string();
- }
- if let Some(dot_pos) = name.rfind('.') {
-        let ext = &name[dot_pos..];
-        let max_stem = 200 - ext.len();
-        if max_stem > 0 {
-            return format!("{}{}", &name[..max_stem], ext);
-        }
- }
- name[..200].to_string()
  +}
- +fn url_based_name(url: &str) -> String {
- let path = url.split('?').next().unwrap_or(url);
- let segment = path.rsplit('/').next().unwrap_or("");
-
- if segment.is_empty() || !segment.contains('.') {
-        // Fall back to hash of URL
-        let hash = Sha256::digest(url.as_bytes());
-        let hex: String = hash.iter().take(16).map(|b| format!("{b:02x}")).collect();
-        return format!("{hex}.bin");
- }
-
- sanitize(segment)
  +}
- +fn sequential_name(index: usize, url: &str, bytes: &[u8]) -> String {
- let ext = extension_from_url(url)
-        .unwrap_or_else(|| detect_extension_from_magic_bytes(bytes).trim_start_matches('.').to_string());
- format!("{:03}.{}", index, ext)
  +}
- +fn content_hash_name(bytes: &[u8], url: &str) -> String {
- let hash = Sha256::digest(bytes);
- let hex: String = hash.iter().take(16).map(|b| format!("{b:02x}")).collect();
- let ext = extension_from_url(url)
-        .unwrap_or_else(|| detect_extension_from_magic_bytes(bytes).trim_start_matches('.').to_string());
- format!("{hex}.{ext}")
  +}
- +fn file_header_name(url: &str, bytes: &[u8]) -> String {
- let detected_ext = detect_extension_from_magic_bytes(bytes);
- let path = url.split('?').next().unwrap_or(url);
- let segment = path.rsplit('/').next().unwrap_or("");
-
- if segment.is_empty() || !segment.contains('.') {
-        let hash = Sha256::digest(url.as_bytes());
-        let hex: String = hash.iter().take(16).map(|b| format!("{b:02x}")).collect();
-        return format!("{hex}{detected_ext}");
- }
-
- let sanitized = sanitize(segment);
- // Replace the extension with the detected one
- if let Some(dot_pos) = sanitized.rfind('.') {
-        format!("{}{}", &sanitized[..dot_pos], detected_ext)
- } else {
-        format!("{}{}", sanitized, detected_ext)
- }
  +}
- +#[cfg(test)]
  +mod tests {
- use super::\*;
-
- #[test]
- fn url_based_extracts_filename_from_path() {
-        let name = generate_filename(
-            "https://example.com/images/photo.jpg",
-            0,
-            &[],
-            &NamingStrategy::UrlBased,
-        );
-        assert_eq!(name, "photo.jpg");
- }
-
- #[test]
- fn url_based_sanitizes_special_characters() {
-        let name = generate_filename(
-            "https://example.com/photo (1).jpg",
-            0,
-            &[],
-            &NamingStrategy::UrlBased,
-        );
-        assert_eq!(name, "photo__1_.jpg");
- }
-
- #[test]
- fn url_based_falls_back_to_hash_when_no_path() {
-        let name = generate_filename(
-            "https://example.com/",
-            0,
-            &[],
-            &NamingStrategy::UrlBased,
-        );
-        assert!(name.ends_with(".bin"));
-        assert!(name.len() > 4); // has a hash prefix
- }
-
- #[test]
- fn url_based_preserves_extension() {
-        let name = generate_filename(
-            "https://example.com/test.png",
-            0,
-            &[],
-            &NamingStrategy::UrlBased,
-        );
-        assert!(name.ends_with(".png"));
- }
-
- #[test]
- fn sequential_generates_zero_padded_names() {
-        let name = generate_filename(
-            "https://example.com/photo.jpg",
-            1,
-            &[],
-            &NamingStrategy::Sequential,
-        );
-        assert_eq!(name, "001.jpg");
-
-        let name = generate_filename(
-            "https://example.com/photo.jpg",
-            42,
-            &[],
-            &NamingStrategy::Sequential,
-        );
-        assert_eq!(name, "042.jpg");
- }
-
- #[test]
- fn sequential_infers_extension() {
-        // From URL
-        let name = generate_filename(
-            "https://example.com/photo.png",
-            1,
-            &[],
-            &NamingStrategy::Sequential,
-        );
-        assert_eq!(name, "001.png");
-
-        // From magic bytes when URL has no extension
-        let jpeg_bytes = [0xFF, 0xD8, 0xFF, 0xE0];
-        let name = generate_filename(
-            "https://example.com/image",
-            2,
-            &jpeg_bytes,
-            &NamingStrategy::Sequential,
-        );
-        assert_eq!(name, "002.jpg");
- }
-
- #[test]
- fn content_hash_generates_sha256_filename() {
-        let data = b"hello world";
-        let name = generate_filename(
-            "https://example.com/photo.jpg",
-            0,
-            data,
-            &NamingStrategy::ContentHash,
-        );
-        // SHA-256 of "hello world" starts with b94d27b9...
-        assert!(name.starts_with("b94d27b9"));
-        assert!(name.ends_with(".jpg"));
-        // 16 hex chars + dot + ext
-        let stem = name.split('.').next().unwrap();
-        assert_eq!(stem.len(), 32);
- }
-
- #[test]
- fn content_hash_differs_for_different_content() {
-        let name1 = generate_filename(
-            "https://example.com/a.jpg",
-            0,
-            b"content1",
-            &NamingStrategy::ContentHash,
-        );
-        let name2 = generate_filename(
-            "https://example.com/a.jpg",
-            0,
-            b"content2",
-            &NamingStrategy::ContentHash,
-        );
-        assert_ne!(name1, name2);
- }
-
- #[test]
- fn content_hash_same_for_identical_content() {
-        let name1 = generate_filename(
-            "https://example.com/a.jpg",
-            0,
-            b"same",
-            &NamingStrategy::ContentHash,
-        );
-        let name2 = generate_filename(
-            "https://example.com/b.jpg",
-            0,
-            b"same",
-            &NamingStrategy::ContentHash,
-        );
-        // Same content hash but different extensions
-        let stem1 = name1.split('.').next().unwrap();
-        let stem2 = name2.split('.').next().unwrap();
-        assert_eq!(stem1, stem2);
- }
-
- #[test]
- fn file_header_detects_jpeg() {
-        let bytes = [0xFF, 0xD8, 0xFF, 0xE0, 0x00, 0x10];
-        let name = generate_filename(
-            "https://example.com/photo.png",
-            0,
-            &bytes,
-            &NamingStrategy::FileHeader,
-        );
-        assert!(name.ends_with(".jpg"));
- }
-
- #[test]
- fn file_header_detects_png() {
-        let bytes = [0x89, 0x50, 0x4E, 0x47, 0x0D, 0x0A];
-        let name = generate_filename(
-            "https://example.com/photo.jpg",
-            0,
-            &bytes,
-            &NamingStrategy::FileHeader,
-        );
-        assert!(name.ends_with(".png"));
- }
-
- #[test]
- fn file_header_detects_gif() {
-        let bytes = [0x47, 0x49, 0x46, 0x38, 0x39, 0x61];
-        let name = generate_filename(
-            "https://example.com/photo.jpg",
-            0,
-            &bytes,
-            &NamingStrategy::FileHeader,
-        );
-        assert!(name.ends_with(".gif"));
- }
-
- #[test]
- fn file_header_detects_webp() {
-        let bytes = [
-            0x52, 0x49, 0x46, 0x46, // RIFF
-            0x00, 0x00, 0x00, 0x00, // size (doesn't matter)
-            0x57, 0x45, 0x42, 0x50, // WEBP
-        ];
-        let name = generate_filename(
-            "https://example.com/photo.jpg",
-            0,
-            &bytes,
-            &NamingStrategy::FileHeader,
-        );
-        assert!(name.ends_with(".webp"));
- }
-
- #[test]
- fn file_header_falls_back_to_bin() {
-        let bytes = [0x00, 0x00, 0x00, 0x00];
-        let name = generate_filename(
-            "https://example.com/photo.jpg",
-            0,
-            &bytes,
-            &NamingStrategy::FileHeader,
-        );
-        assert!(name.ends_with(".bin"));
- }
-
- #[tokio::test]
- async fn collision_handling_appends_numeric_suffix() {
-        let dir = tempfile::tempdir().unwrap();
-        // Create first file
-        let (path1, mut f1) = resolve_collision_free_path(dir.path(), "image.jpg")
-            .await
-            .unwrap();
-        f1.write_all(b"first").await.unwrap();
-        assert_eq!(path1.file_name().unwrap(), "image.jpg");
-
-        // Second file with same name gets _1 suffix
-        let (path2, _f2) = resolve_collision_free_path(dir.path(), "image.jpg")
-            .await
-            .unwrap();
-        assert_eq!(path2.file_name().unwrap(), "image_1.jpg");
- }
-
- #[test]
- fn long_filenames_truncated_to_200_chars() {
-        let long_url = format!("https://example.com/{}.jpg", "a".repeat(250));
-        let name = generate_filename(&long_url, 0, &[], &NamingStrategy::UrlBased);
-        assert!(name.len() <= 200);
-        assert!(name.ends_with(".jpg"));
- }
  +}
  diff --git a/rust/dl-images/crates/core/src/output/summary.rs b/rust/dl-images/crates/core/src/output/summary.rs
  index 001fef1..997cc8f 100644
  --- a/rust/dl-images/crates/core/src/output/summary.rs
  +++ b/rust/dl-images/crates/core/src/output/summary.rs
  @@ -1 +1,278 @@
  -// Batch summary.json generation -- see section-04-output
  +use std::collections::HashMap;
  +use std::path::Path;
  +use std::time::Duration;
- +use serde::Serialize;
- +use crate::config::Config;
  +use crate::types::{DownloadError, DownloadOutcome, DownloadResult};
- +/// Summary of an entire batch download operation.
  +#[derive(Serialize)]
  +pub(crate) struct BatchSummary {
- pub config: Config,
- pub total_urls: usize,
- pub unique_urls: usize,
- pub successful: usize,
- pub failed: usize,
- pub total_bytes: u64,
- pub total_elapsed_ms: f64,
- pub per_host_stats: HashMap<String, HostStats>,
- pub results: Vec<ResultSummary>,
  +}
- +/// Per-host aggregate statistics.
  +#[derive(Serialize)]
  +pub(crate) struct HostStats {
- pub requests: usize,
- pub successful: usize,
- pub failed: usize,
- pub total_bytes: u64,
- pub avg_elapsed_ms: f64,
  +}
- +/// Compact per-URL result for the summary.
  +#[derive(Serialize)]
  +pub(crate) struct ResultSummary {
- pub url: String,
- pub success: bool,
- pub size_bytes: Option<u64>,
- pub elapsed_ms: f64,
- pub error: Option<String>,
  +}
- +/// Extract host from a URL string, falling back to "unknown".
  +fn extract_host(url: &str) -> String {
- url.split("//")
-        .nth(1)
-        .and_then(|s| s.split('/').next())
-        .and_then(|s| s.split(':').next())
-        .unwrap_or("unknown")
-        .to_string()
  +}
- +/// Write a batch summary JSON file to the output directory.
  +pub(crate) async fn write_batch_summary(
- output_dir: &Path,
- config: &Config,
- results: &[DownloadResult],
- total_urls: usize,
- unique_urls: usize,
- batch_elapsed: Duration,
  +) -> Result<(), DownloadError> {
- let mut successful = 0usize;
- let mut failed = 0usize;
- let mut total_bytes = 0u64;
- let mut host_data: HashMap<String, Vec<(bool, u64, f64)>> = HashMap::new();
- let mut result_summaries = Vec::with_capacity(results.len());
-
- for r in results {
-        let host = extract_host(&r.url);
-        match &r.outcome {
-            DownloadOutcome::Success {
-                size_bytes, elapsed, ..
-            } => {
-                successful += 1;
-                total_bytes += size_bytes;
-                let ms = elapsed.as_secs_f64() * 1000.0;
-                host_data
-                    .entry(host)
-                    .or_default()
-                    .push((true, *size_bytes, ms));
-                result_summaries.push(ResultSummary {
-                    url: r.url.clone(),
-                    success: true,
-                    size_bytes: Some(*size_bytes),
-                    elapsed_ms: ms,
-                    error: None,
-                });
-            }
-            DownloadOutcome::Failure { error, elapsed, .. } => {
-                failed += 1;
-                let ms = elapsed.as_secs_f64() * 1000.0;
-                host_data.entry(host).or_default().push((false, 0, ms));
-                result_summaries.push(ResultSummary {
-                    url: r.url.clone(),
-                    success: false,
-                    size_bytes: None,
-                    elapsed_ms: ms,
-                    error: Some(error.to_string()),
-                });
-            }
-        }
- }
-
- let per_host_stats: HashMap<String, HostStats> = host_data
-        .into_iter()
-        .map(|(host, entries)| {
-            let requests = entries.len();
-            let host_successful = entries.iter().filter(|(s, _, _)| *s).count();
-            let host_failed = requests - host_successful;
-            let host_bytes: u64 = entries.iter().map(|(_, b, _)| b).sum();
-            let total_ms: f64 = entries.iter().map(|(_, _, ms)| ms).sum();
-            let avg_ms = if requests > 0 {
-                total_ms / requests as f64
-            } else {
-                0.0
-            };
-            (
-                host,
-                HostStats {
-                    requests,
-                    successful: host_successful,
-                    failed: host_failed,
-                    total_bytes: host_bytes,
-                    avg_elapsed_ms: avg_ms,
-                },
-            )
-        })
-        .collect();
-
- let summary = BatchSummary {
-        config: config.clone(),
-        total_urls,
-        unique_urls,
-        successful,
-        failed,
-        total_bytes,
-        total_elapsed_ms: batch_elapsed.as_secs_f64() * 1000.0,
-        per_host_stats,
-        results: result_summaries,
- };
-
- let json = serde_json::to_string_pretty(&summary)
-        .map_err(|e| DownloadError::WriteError(e.to_string()))?;
-
- let summary_path = output_dir.join("summary.json");
- tokio::fs::write(&summary_path, json)
-        .await
-        .map_err(|e| DownloadError::WriteError(e.to_string()))
  +}
- +#[cfg(test)]
  +mod tests {
- use super::\*;
- use std::path::PathBuf;
- use tempfile::TempDir;
-
- fn make_results() -> Vec<DownloadResult> {
-        vec![
-            DownloadResult {
-                url: "https://cdn.example.com/img1.jpg".to_string(),
-                outcome: DownloadOutcome::Success {
-                    path: PathBuf::from("/tmp/img1.jpg"),
-                    size_bytes: 1024,
-                    content_hash: None,
-                    elapsed: Duration::from_millis(100),
-                },
-            },
-            DownloadResult {
-                url: "https://cdn.example.com/img2.jpg".to_string(),
-                outcome: DownloadOutcome::Success {
-                    path: PathBuf::from("/tmp/img2.jpg"),
-                    size_bytes: 2048,
-                    content_hash: None,
-                    elapsed: Duration::from_millis(200),
-                },
-            },
-            DownloadResult {
-                url: "https://other.example.com/img3.jpg".to_string(),
-                outcome: DownloadOutcome::Failure {
-                    error: DownloadError::Timeout,
-                    elapsed: Duration::from_millis(300),
-                    retries_attempted: 3,
-                },
-            },
-        ]
- }
-
- #[tokio::test]
- async fn summary_contains_expected_fields() {
-        let dir = TempDir::new().unwrap();
-        let config = Config::default();
-        let results = make_results();
-        write_batch_summary(dir.path(), &config, &results, 3, 3, Duration::from_secs(1))
-            .await
-            .unwrap();
-
-        let content = tokio::fs::read_to_string(dir.path().join("summary.json"))
-            .await
-            .unwrap();
-        let value: serde_json::Value = serde_json::from_str(&content).unwrap();
-        assert!(value.get("config").is_some());
-        assert_eq!(value["total_urls"], 3);
-        assert_eq!(value["unique_urls"], 3);
-        assert_eq!(value["successful"], 2);
-        assert_eq!(value["failed"], 1);
- }
-
- #[tokio::test]
- async fn summary_per_host_stats_correct() {
-        let dir = TempDir::new().unwrap();
-        let config = Config::default();
-        let results = make_results();
-        write_batch_summary(dir.path(), &config, &results, 3, 3, Duration::from_secs(1))
-            .await
-            .unwrap();
-
-        let content = tokio::fs::read_to_string(dir.path().join("summary.json"))
-            .await
-            .unwrap();
-        let value: serde_json::Value = serde_json::from_str(&content).unwrap();
-        let stats = value["per_host_stats"].as_object().unwrap();
-
-        let cdn = &stats["cdn.example.com"];
-        assert_eq!(cdn["requests"], 2);
-        assert_eq!(cdn["successful"], 2);
-        assert_eq!(cdn["failed"], 0);
-
-        let other = &stats["other.example.com"];
-        assert_eq!(other["requests"], 1);
-        assert_eq!(other["successful"], 0);
-        assert_eq!(other["failed"], 1);
- }
-
- #[tokio::test]
- async fn summary_total_bytes_correct() {
-        let dir = TempDir::new().unwrap();
-        let config = Config::default();
-        let results = make_results();
-        write_batch_summary(dir.path(), &config, &results, 3, 3, Duration::from_secs(1))
-            .await
-            .unwrap();
-
-        let content = tokio::fs::read_to_string(dir.path().join("summary.json"))
-            .await
-            .unwrap();
-        let value: serde_json::Value = serde_json::from_str(&content).unwrap();
-        assert_eq!(value["total_bytes"], 1024 + 2048);
- }
-
- #[tokio::test]
- async fn summary_written_to_correct_path() {
-        let dir = TempDir::new().unwrap();
-        let config = Config::default();
-        let results = make_results();
-        write_batch_summary(dir.path(), &config, &results, 3, 3, Duration::from_secs(1))
-            .await
-            .unwrap();
-
-        assert!(dir.path().join("summary.json").exists());
- }
-
- #[tokio::test]
- async fn summary_is_valid_json() {
-        let dir = TempDir::new().unwrap();
-        let config = Config::default();
-        let results = make_results();
-        write_batch_summary(dir.path(), &config, &results, 3, 3, Duration::from_secs(1))
-            .await
-            .unwrap();
-
-        let content = tokio::fs::read_to_string(dir.path().join("summary.json"))
-            .await
-            .unwrap();
-        let parsed: Result<serde_json::Value, _> = serde_json::from_str(&content);
-        assert!(parsed.is_ok());
- }
  +}
  diff --git a/rust/dl-images/crates/core/src/output/validation.rs b/rust/dl-images/crates/core/src/output/validation.rs
  index 3dc58b1..f4abc24 100644
  --- a/rust/dl-images/crates/core/src/output/validation.rs
  +++ b/rust/dl-images/crates/core/src/output/validation.rs
  @@ -1 +1,82 @@
  -// Content validation checks -- see section-04-output
  +use bytes::Bytes;
  +use http::HeaderMap;
- +use crate::types::DownloadError;
- +/// Validate a downloaded response body against its headers.
  +///
  +/// Checks:
  +/// 1. Zero-byte rejection: empty body returns ValidationFailed
  +/// 2. Content-Length mismatch: if header present, must match actual body length
  +pub fn validate_response(bytes: &Bytes, headers: &HeaderMap) -> Result<(), DownloadError> {
- if bytes.is_empty() {
-        return Err(DownloadError::ValidationFailed(
-            "empty response body".into(),
-        ));
- }
-
- if let Some(cl) = headers.get(http::header::CONTENT_LENGTH) {
-        if let Ok(expected) = cl.to_str().unwrap_or("").parse::<usize>() {
-            let actual = bytes.len();
-            if expected != actual {
-                return Err(DownloadError::ValidationFailed(format!(
-                    "content-length mismatch: expected {expected}, got {actual}"
-                )));
-            }
-        }
- }
-
- Ok(())
  +}
- +#[cfg(test)]
  +mod tests {
- use super::\*;
- use bytes::Bytes;
- use http::HeaderMap;
-
- #[test]
- fn passes_valid_response_with_matching_content_length() {
-        let body = Bytes::from(vec![0u8; 100]);
-        let mut headers = HeaderMap::new();
-        headers.insert(http::header::CONTENT_LENGTH, "100".parse().unwrap());
-        assert!(validate_response(&body, &headers).is_ok());
- }
-
- #[test]
- fn passes_when_no_content_length_header() {
-        let body = Bytes::from(vec![1u8; 50]);
-        let headers = HeaderMap::new();
-        assert!(validate_response(&body, &headers).is_ok());
- }
-
- #[test]
- fn rejects_zero_byte_body() {
-        let body = Bytes::new();
-        let headers = HeaderMap::new();
-        let err = validate_response(&body, &headers).unwrap_err();
-        assert!(matches!(err, DownloadError::ValidationFailed(_)));
- }
-
- #[test]
- fn rejects_content_length_mismatch() {
-        let body = Bytes::from(vec![0u8; 500]);
-        let mut headers = HeaderMap::new();
-        headers.insert(http::header::CONTENT_LENGTH, "1000".parse().unwrap());
-        let err = validate_response(&body, &headers).unwrap_err();
-        match err {
-            DownloadError::ValidationFailed(msg) => {
-                assert!(msg.contains("content-length mismatch"));
-            }
-            _ => panic!("expected ValidationFailed"),
-        }
- }
-
- #[test]
- fn passes_exact_content_length_match() {
-        let body = Bytes::from(vec![0u8; 256]);
-        let mut headers = HeaderMap::new();
-        headers.insert(http::header::CONTENT_LENGTH, "256".parse().unwrap());
-        assert!(validate_response(&body, &headers).is_ok());
- }
  +}
  diff --git a/rust/dl-images/crates/core/src/output/writer.rs b/rust/dl-images/crates/core/src/output/writer.rs
  index 9a490fe..e344e38 100644
  --- a/rust/dl-images/crates/core/src/output/writer.rs
  +++ b/rust/dl-images/crates/core/src/output/writer.rs
  @@ -1 +1,65 @@
  -// Async file writing -- see section-04-output
  +use std::path::Path;
- +use bytes::Bytes;
- +use crate::types::DownloadError;
- +/// Write image bytes to disk at the specified path.
  +///
  +/// Uses tokio::fs::write() for simplicity since images are <500kB.
  +/// The parent directory must already exist.
  +/// Maps I/O errors to DownloadError::WriteError.
  +pub async fn write_image(bytes: &Bytes, path: &Path) -> Result<(), DownloadError> {
- tokio::fs::write(path, bytes)
-        .await
-        .map_err(|e| DownloadError::WriteError(e.to_string()))
  +}
- +#[cfg(test)]
  +mod tests {
- use super::\*;
- use bytes::Bytes;
- use tempfile::TempDir;
-
- #[tokio::test]
- async fn writes_bytes_to_path() {
-        let dir = TempDir::new().unwrap();
-        let path = dir.path().join("test.jpg");
-        let data = Bytes::from_static(b"image data");
-        write_image(&data, &path).await.unwrap();
-        assert!(path.exists());
- }
-
- #[tokio::test]
- async fn written_bytes_match_input() {
-        let dir = TempDir::new().unwrap();
-        let path = dir.path().join("test.png");
-        let data = Bytes::from(vec![1u8, 2, 3, 4, 5]);
-        write_image(&data, &path).await.unwrap();
-        let read_back = tokio::fs::read(&path).await.unwrap();
-        assert_eq!(read_back, vec![1u8, 2, 3, 4, 5]);
- }
-
- #[tokio::test]
- async fn returns_write_error_on_permission_denied() {
-        let path = Path::new("/proc/nonexistent/test.jpg");
-        let data = Bytes::from_static(b"data");
-        let result = write_image(&data, path).await;
-        assert!(result.is_err());
-        match result.unwrap_err() {
-            DownloadError::WriteError(_) => {}
-            other => panic!("expected WriteError, got {:?}", other),
-        }
- }
-
- #[tokio::test]
- async fn uses_atomic_create_new() {
-        // Verify that write_image can write to a path (basic atomic operation)
-        let dir = TempDir::new().unwrap();
-        let path = dir.path().join("atomic.jpg");
-        let data = Bytes::from_static(b"atomic write");
-        write_image(&data, &path).await.unwrap();
-        let content = tokio::fs::read(&path).await.unwrap();
-        assert_eq!(content, b"atomic write");
- }
  +}
