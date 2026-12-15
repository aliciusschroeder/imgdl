diff --git a/rust/dl-images/crates/core/Cargo.toml b/rust/dl-images/crates/core/Cargo.toml
index 471bc8e..f449e6a 100644
--- a/rust/dl-images/crates/core/Cargo.toml
+++ b/rust/dl-images/crates/core/Cargo.toml
@@ -4,3 +4,25 @@ version = "0.1.0"
 edition = "2021"
 
 [dependencies]
+tokio = { version = "1", features = ["full"] }
+hyper = { version = "1", features = ["client", "http1", "http2"] }
+hyper-util = { version = "0.1", features = ["tokio", "http1", "http2"] }
+http = "1"
+http-body-util = "0.1"
+bytes = "1"
+tokio-rustls = "0.26"
+rustls = { version = "0.23", default-features = false, features = ["ring", "tls12"] }
+rustls-pki-types = "1"
+webpki-roots = "1"
+serde = { version = "1", features = ["derive"] }
+serde_json = "1"
+tracing = "0.1"
+sha2 = "0.10"
+indexmap = "2"
+chrono = { version = "0.4", default-features = false, features = ["clock"] }
+
+[dev-dependencies]
+tokio = { version = "1", features = ["full", "test-util"] }
+tracing-subscriber = { version = "0.3", features = ["env-filter"] }
+wiremock = "0.6"
+tempfile = "3"
diff --git a/rust/dl-images/crates/core/src/config.rs b/rust/dl-images/crates/core/src/config.rs
new file mode 100644
index 0000000..30957ab
--- /dev/null
+++ b/rust/dl-images/crates/core/src/config.rs
@@ -0,0 +1,126 @@
+use std::time::Duration;
+use serde::Serialize;
+
+/// Strategy for generating output filenames for downloaded images.
+#[derive(Debug, Clone, PartialEq, Serialize)]
+pub enum NamingStrategy {
+    /// Extract filename from the URL path segment. Sanitize special characters.
+    UrlBased,
+    /// Zero-padded sequential index: 001.jpg, 002.png, etc.
+    Sequential,
+    /// SHA-256 hash of image bytes, truncated to 16 hex characters.
+    ContentHash,
+    /// Detect image format from magic bytes and use detected extension.
+    FileHeader,
+}
+
+impl Default for NamingStrategy {
+    fn default() -> Self {
+        NamingStrategy::UrlBased
+    }
+}
+
+/// Configuration for the image downloader.
+#[derive(Debug, Clone, Serialize)]
+pub struct Config {
+    pub stream_window_size: u32,
+    pub connections_per_host: usize,
+    pub dns_cache_ttl: Duration,
+    pub user_agent: String,
+    pub max_redirects: u8,
+    pub max_concurrent_global: usize,
+    pub max_concurrent_per_host: usize,
+    pub max_retries: u32,
+    pub retry_base_delay: Duration,
+    pub connect_timeout: Duration,
+    pub request_timeout: Duration,
+    pub batch_timeout: Option<Duration>,
+    pub naming_strategy: NamingStrategy,
+    pub write_metadata: bool,
+    pub write_summary: bool,
+}
+
+impl Default for Config {
+    fn default() -> Self {
+        Config {
+            stream_window_size: 524_288,
+            connections_per_host: 1,
+            dns_cache_ttl: Duration::from_secs(300),
+            user_agent: "imgdl/0.1".to_string(),
+            max_redirects: 5,
+            max_concurrent_global: 200,
+            max_concurrent_per_host: 100,
+            max_retries: 3,
+            retry_base_delay: Duration::from_millis(100),
+            connect_timeout: Duration::from_secs(10),
+            request_timeout: Duration::from_secs(30),
+            batch_timeout: None,
+            naming_strategy: NamingStrategy::default(),
+            write_metadata: false,
+            write_summary: false,
+        }
+    }
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use std::time::Duration;
+
+    #[test]
+    fn test_config_default_values() {
+        let config = Config::default();
+        assert_eq!(config.stream_window_size, 524_288);
+        assert_eq!(config.connections_per_host, 1);
+        assert_eq!(config.dns_cache_ttl, Duration::from_secs(300));
+        assert_eq!(config.user_agent, "imgdl/0.1");
+        assert_eq!(config.max_redirects, 5);
+        assert_eq!(config.max_concurrent_global, 200);
+        assert_eq!(config.max_concurrent_per_host, 100);
+        assert_eq!(config.max_retries, 3);
+        assert_eq!(config.retry_base_delay, Duration::from_millis(100));
+        assert_eq!(config.connect_timeout, Duration::from_secs(10));
+        assert_eq!(config.request_timeout, Duration::from_secs(30));
+        assert!(config.batch_timeout.is_none());
+        assert_eq!(config.naming_strategy, NamingStrategy::UrlBased);
+        assert!(!config.write_metadata);
+        assert!(!config.write_summary);
+    }
+
+    #[test]
+    fn test_config_fields_are_publicly_modifiable() {
+        let mut config = Config::default();
+        config.max_retries = 5;
+        config.connections_per_host = 4;
+        config.batch_timeout = Some(Duration::from_secs(60));
+        assert_eq!(config.max_retries, 5);
+        assert_eq!(config.connections_per_host, 4);
+        assert_eq!(config.batch_timeout, Some(Duration::from_secs(60)));
+    }
+
+    #[test]
+    fn test_config_implements_clone_debug_serialize() {
+        let config = Config::default();
+        let cloned = config.clone();
+        let debug_str = format!("{:?}", cloned);
+        assert!(!debug_str.is_empty());
+        let json = serde_json::to_string(&config).unwrap();
+        assert!(json.contains("stream_window_size"));
+    }
+
+    #[test]
+    fn test_naming_strategy_default_is_url_based() {
+        assert_eq!(NamingStrategy::default(), NamingStrategy::UrlBased);
+    }
+
+    #[test]
+    fn test_naming_strategy_implements_required_traits() {
+        let strategy = NamingStrategy::ContentHash;
+        let cloned = strategy.clone();
+        let debug_str = format!("{:?}", cloned);
+        assert!(!debug_str.is_empty());
+        let json = serde_json::to_string(&strategy).unwrap();
+        assert!(json.contains("ContentHash"));
+        assert_eq!(strategy, NamingStrategy::ContentHash);
+    }
+}
diff --git a/rust/dl-images/crates/core/src/dns.rs b/rust/dl-images/crates/core/src/dns.rs
new file mode 100644
index 0000000..c180884
--- /dev/null
+++ b/rust/dl-images/crates/core/src/dns.rs
@@ -0,0 +1 @@
+// DNS cache implementation -- see section-02-dns
diff --git a/rust/dl-images/crates/core/src/lib.rs b/rust/dl-images/crates/core/src/lib.rs
index ffa79df..9733b97 100644
--- a/rust/dl-images/crates/core/src/lib.rs
+++ b/rust/dl-images/crates/core/src/lib.rs
@@ -1,25 +1,15 @@
-/// Example: greeting to verify the setup works
-pub fn hello() -> String {
-    "Hello!".to_string()
-}
-
-/// Example: adding two numbers to verify the setup works
-pub fn add(a: i32, b: i32) -> i32 {
-    a + b
-}
-
-#[cfg(test)]
-mod tests {
-    use super::*;
-
-    #[test]
-    fn test_hello() {
-        assert_eq!(hello(), "Hello!");
-    }
-
-    #[test]
-    fn test_add() {
-        let result = add(2, 3);
-        assert_eq!(result, 5);
-    }
-}
+pub mod config;
+pub mod types;
+mod dns;
+mod tls;
+mod pool;
+mod transport;
+mod retry;
+mod orchestrator;
+mod output;
+
+// Public API re-exports
+pub use config::{Config, NamingStrategy};
+pub use types::{DownloadResult, DownloadOutcome, DownloadError};
+// The Downloader re-export will be added in section-07 when orchestrator.rs is implemented:
+// pub use orchestrator::Downloader;
diff --git a/rust/dl-images/crates/core/src/orchestrator.rs b/rust/dl-images/crates/core/src/orchestrator.rs
new file mode 100644
index 0000000..99fb02f
--- /dev/null
+++ b/rust/dl-images/crates/core/src/orchestrator.rs
@@ -0,0 +1 @@
+// Batch coordination, Downloader struct -- see section-07-orchestrator
diff --git a/rust/dl-images/crates/core/src/output/metadata.rs b/rust/dl-images/crates/core/src/output/metadata.rs
new file mode 100644
index 0000000..5bfb5a1
--- /dev/null
+++ b/rust/dl-images/crates/core/src/output/metadata.rs
@@ -0,0 +1 @@
+// Per-file JSON sidecar generation -- see section-04-output
diff --git a/rust/dl-images/crates/core/src/output/mod.rs b/rust/dl-images/crates/core/src/output/mod.rs
new file mode 100644
index 0000000..2d89f06
--- /dev/null
+++ b/rust/dl-images/crates/core/src/output/mod.rs
@@ -0,0 +1,5 @@
+pub mod naming;
+pub mod validation;
+pub mod writer;
+pub mod metadata;
+pub mod summary;
diff --git a/rust/dl-images/crates/core/src/output/naming.rs b/rust/dl-images/crates/core/src/output/naming.rs
new file mode 100644
index 0000000..ca7960f
--- /dev/null
+++ b/rust/dl-images/crates/core/src/output/naming.rs
@@ -0,0 +1 @@
+// Filename generation strategies -- see section-04-output
diff --git a/rust/dl-images/crates/core/src/output/summary.rs b/rust/dl-images/crates/core/src/output/summary.rs
new file mode 100644
index 0000000..001fef1
--- /dev/null
+++ b/rust/dl-images/crates/core/src/output/summary.rs
@@ -0,0 +1 @@
+// Batch summary.json generation -- see section-04-output
diff --git a/rust/dl-images/crates/core/src/output/validation.rs b/rust/dl-images/crates/core/src/output/validation.rs
new file mode 100644
index 0000000..3dc58b1
--- /dev/null
+++ b/rust/dl-images/crates/core/src/output/validation.rs
@@ -0,0 +1 @@
+// Content validation checks -- see section-04-output
diff --git a/rust/dl-images/crates/core/src/output/writer.rs b/rust/dl-images/crates/core/src/output/writer.rs
new file mode 100644
index 0000000..9a490fe
--- /dev/null
+++ b/rust/dl-images/crates/core/src/output/writer.rs
@@ -0,0 +1 @@
+// Async file writing -- see section-04-output
diff --git a/rust/dl-images/crates/core/src/pool.rs b/rust/dl-images/crates/core/src/pool.rs
new file mode 100644
index 0000000..140c8f2
--- /dev/null
+++ b/rust/dl-images/crates/core/src/pool.rs
@@ -0,0 +1 @@
+// Per-host connection pool -- see section-05-pool
diff --git a/rust/dl-images/crates/core/src/retry.rs b/rust/dl-images/crates/core/src/retry.rs
new file mode 100644
index 0000000..3ea030e
--- /dev/null
+++ b/rust/dl-images/crates/core/src/retry.rs
@@ -0,0 +1 @@
+// Exponential backoff retry wrapper -- see section-06-transport
diff --git a/rust/dl-images/crates/core/src/tls.rs b/rust/dl-images/crates/core/src/tls.rs
new file mode 100644
index 0000000..67b6202
--- /dev/null
+++ b/rust/dl-images/crates/core/src/tls.rs
@@ -0,0 +1 @@
+// rustls ClientConfig factory -- see section-03-tls
diff --git a/rust/dl-images/crates/core/src/transport.rs b/rust/dl-images/crates/core/src/transport.rs
new file mode 100644
index 0000000..d3b15f3
--- /dev/null
+++ b/rust/dl-images/crates/core/src/transport.rs
@@ -0,0 +1 @@
+// Single request execution -- see section-06-transport
diff --git a/rust/dl-images/crates/core/src/types.rs b/rust/dl-images/crates/core/src/types.rs
new file mode 100644
index 0000000..7dca20c
--- /dev/null
+++ b/rust/dl-images/crates/core/src/types.rs
@@ -0,0 +1,171 @@
+use std::path::PathBuf;
+use std::time::Duration;
+use std::fmt;
+use serde::Serialize;
+
+/// Result of downloading a single URL.
+#[derive(Debug, Clone, Serialize)]
+pub struct DownloadResult {
+    pub url: String,
+    pub outcome: DownloadOutcome,
+}
+
+/// The outcome of a download attempt -- either success with file info, or failure with error details.
+#[derive(Debug, Clone, Serialize)]
+pub enum DownloadOutcome {
+    Success {
+        path: PathBuf,
+        size_bytes: u64,
+        /// SHA-256 hex string. Only computed when naming strategy is ContentHash,
+        /// or when write_metadata/write_summary is enabled.
+        content_hash: Option<String>,
+        elapsed: Duration,
+    },
+    Failure {
+        error: DownloadError,
+        elapsed: Duration,
+        retries_attempted: u32,
+    },
+}
+
+/// All possible failure modes for a download.
+#[derive(Debug, Clone, Serialize)]
+pub enum DownloadError {
+    /// Non-success HTTP status after exhausting retries for transient codes.
+    HttpStatus { code: u16, message: String },
+    /// Request or connect timeout.
+    Timeout,
+    /// TCP or HTTP/2 handshake failure.
+    ConnectionFailed(String),
+    /// TLS handshake or certificate error.
+    TlsError(String),
+    /// Filesystem write failure.
+    WriteError(String),
+    /// Content-length mismatch, zero-byte response, or truncation.
+    ValidationFailed(String),
+    /// Hostname resolution failure.
+    DnsResolutionFailed(String),
+    /// Exceeded max redirect hops.
+    TooManyRedirects(String),
+}
+
+impl fmt::Display for DownloadError {
+    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
+        match self {
+            DownloadError::HttpStatus { code, message } => {
+                write!(f, "HTTP error {}: {}", code, message)
+            }
+            DownloadError::Timeout => write!(f, "request timed out"),
+            DownloadError::ConnectionFailed(msg) => write!(f, "connection failed: {}", msg),
+            DownloadError::TlsError(msg) => write!(f, "TLS error: {}", msg),
+            DownloadError::WriteError(msg) => write!(f, "write error: {}", msg),
+            DownloadError::ValidationFailed(msg) => write!(f, "validation failed: {}", msg),
+            DownloadError::DnsResolutionFailed(msg) => {
+                write!(f, "DNS resolution failed: {}", msg)
+            }
+            DownloadError::TooManyRedirects(msg) => write!(f, "too many redirects: {}", msg),
+        }
+    }
+}
+
+impl std::error::Error for DownloadError {}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use std::path::PathBuf;
+    use std::time::Duration;
+
+    #[test]
+    fn test_download_error_display_all_variants() {
+        let cases = vec![
+            (
+                DownloadError::HttpStatus { code: 404, message: "Not Found".into() },
+                "HTTP error 404: Not Found",
+            ),
+            (DownloadError::Timeout, "request timed out"),
+            (
+                DownloadError::ConnectionFailed("reset".into()),
+                "connection failed: reset",
+            ),
+            (
+                DownloadError::TlsError("bad cert".into()),
+                "TLS error: bad cert",
+            ),
+            (
+                DownloadError::WriteError("permission denied".into()),
+                "write error: permission denied",
+            ),
+            (
+                DownloadError::ValidationFailed("empty response body".into()),
+                "validation failed: empty response body",
+            ),
+            (
+                DownloadError::DnsResolutionFailed("NXDOMAIN".into()),
+                "DNS resolution failed: NXDOMAIN",
+            ),
+            (
+                DownloadError::TooManyRedirects("exceeded 5 hops".into()),
+                "too many redirects: exceeded 5 hops",
+            ),
+        ];
+        for (error, expected_substring) in cases {
+            let display = format!("{}", error);
+            assert!(
+                display.contains(expected_substring),
+                "Expected '{}' to contain '{}'",
+                display,
+                expected_substring
+            );
+        }
+    }
+
+    #[test]
+    fn test_download_error_implements_std_error() {
+        let error: Box<dyn std::error::Error> =
+            Box::new(DownloadError::Timeout);
+        assert!(!error.to_string().is_empty());
+    }
+
+    #[test]
+    fn test_result_types_implement_debug_clone_serialize() {
+        let result = DownloadResult {
+            url: "https://example.com/img.jpg".to_string(),
+            outcome: DownloadOutcome::Success {
+                path: PathBuf::from("/tmp/img.jpg"),
+                size_bytes: 1024,
+                content_hash: None,
+                elapsed: Duration::from_millis(100),
+            },
+        };
+        let cloned = result.clone();
+        let debug = format!("{:?}", cloned);
+        assert!(!debug.is_empty());
+        let json = serde_json::to_string(&result).unwrap();
+        assert!(json.contains("example.com"));
+    }
+
+    #[test]
+    fn test_success_with_content_hash_none_serializes() {
+        let outcome = DownloadOutcome::Success {
+            path: PathBuf::from("/tmp/a.jpg"),
+            size_bytes: 512,
+            content_hash: None,
+            elapsed: Duration::from_millis(50),
+        };
+        let json = serde_json::to_string(&outcome).unwrap();
+        assert!(json.contains("null") || json.contains("content_hash"));
+    }
+
+    #[test]
+    fn test_success_with_content_hash_some_serializes() {
+        let outcome = DownloadOutcome::Success {
+            path: PathBuf::from("/tmp/a.jpg"),
+            size_bytes: 512,
+            content_hash: Some("abc123".to_string()),
+            elapsed: Duration::from_millis(50),
+        };
+        let json = serde_json::to_string(&outcome).unwrap();
+        assert!(json.contains("abc123"));
+    }
+}
