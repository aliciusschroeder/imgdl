diff --git a/rust/dl-images/crates/core/src/retry.rs b/rust/dl-images/crates/core/src/retry.rs
index 3ea030e..63b2446 100644
--- a/rust/dl-images/crates/core/src/retry.rs
+++ b/rust/dl-images/crates/core/src/retry.rs
@@ -1 +1,384 @@
-// Exponential backoff retry wrapper -- see section-06-transport
+use std::future::Future;
+use std::time::{Duration, Instant};
+
+use crate::transport::ResponseData;
+use crate::types::DownloadError;
+
+/// Determine whether a DownloadError should trigger a retry.
+fn is_retryable(error: &DownloadError) -> bool {
+    match error {
+        DownloadError::HttpStatus { code: 429, .. } => true,
+        DownloadError::HttpStatus { code: 503, .. } => true,
+        DownloadError::Timeout => true,
+        DownloadError::ConnectionFailed(_) => true,
+        _ => false,
+    }
+}
+
+/// Compute backoff delay with jitter.
+///
+/// delay = base_delay * 2^attempt + random_jitter (0..50% of delay)
+fn compute_backoff(attempt: u32, base_delay: Duration, retry_after: Option<Duration>) -> Duration {
+    if let Some(ra) = retry_after {
+        return ra;
+    }
+
+    let multiplier = 1u64 << attempt; // 2^attempt
+    let base_ms = base_delay.as_millis() as u64 * multiplier;
+
+    // Simple jitter using current time nanoseconds to avoid rand dependency
+    let jitter_range = base_ms / 2; // 0..50% of delay
+    let jitter = if jitter_range > 0 {
+        // Use nanosecond portion of current time as cheap pseudo-random source
+        let nanos = Instant::now().elapsed().subsec_nanos() as u64;
+        // Mix in attempt number for better distribution across attempts
+        let seed = nanos.wrapping_mul(6364136223846793005).wrapping_add(attempt as u64);
+        seed % jitter_range
+    } else {
+        0
+    };
+
+    Duration::from_millis(base_ms + jitter)
+}
+
+/// Execute an async operation with retry logic for transient errors.
+///
+/// The operation closure is called on each attempt. It MUST re-acquire any
+/// connection handles internally -- do not capture a sender outside the closure,
+/// because a ConnectionFailed error means the captured sender is dead.
+///
+/// Returns `(Result, retries_attempted)` so the orchestrator can populate
+/// `retries_attempted` in `DownloadOutcome::Failure`.
+pub(crate) async fn with_retry<F, Fut>(
+    max_retries: u32,
+    base_delay: Duration,
+    operation: F,
+) -> (Result<ResponseData, DownloadError>, u32)
+where
+    F: Fn() -> Fut,
+    Fut: Future<Output = Result<ResponseData, DownloadError>>,
+{
+    let mut attempt = 0u32;
+
+    loop {
+        let result = operation().await;
+
+        match result {
+            Ok(data) => return (Ok(data), attempt),
+            Err(ref e) if !is_retryable(e) => return (result, attempt),
+            Err(ref e) if attempt >= max_retries => return (result, attempt),
+            Err(ref e) => {
+                let retry_after = match e {
+                    DownloadError::HttpStatus { retry_after, .. } => *retry_after,
+                    _ => None,
+                };
+                let delay = compute_backoff(attempt, base_delay, retry_after);
+                tracing::warn!(
+                    error = %e,
+                    attempt = attempt + 1,
+                    max_retries = max_retries,
+                    delay_ms = delay.as_millis() as u64,
+                    "retrying after transient error"
+                );
+                tokio::time::sleep(delay).await;
+                attempt += 1;
+            }
+        }
+    }
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use bytes::Bytes;
+    use http::{HeaderMap, StatusCode};
+    use std::sync::atomic::{AtomicU32, Ordering};
+    use std::sync::Arc;
+
+    fn ok_response() -> ResponseData {
+        ResponseData {
+            bytes: Bytes::from_static(b"ok"),
+            status: StatusCode::OK,
+            headers: HeaderMap::new(),
+            elapsed: Duration::from_millis(10),
+        }
+    }
+
+    #[tokio::test]
+    async fn returns_immediately_on_success() {
+        let count = Arc::new(AtomicU32::new(0));
+        let c = count.clone();
+
+        let (result, retries) = with_retry(3, Duration::from_millis(10), || {
+            let c = c.clone();
+            async move {
+                c.fetch_add(1, Ordering::SeqCst);
+                Ok(ok_response())
+            }
+        })
+        .await;
+
+        assert!(result.is_ok());
+        assert_eq!(retries, 0);
+        assert_eq!(count.load(Ordering::SeqCst), 1);
+    }
+
+    #[tokio::test]
+    async fn retries_on_429() {
+        let count = Arc::new(AtomicU32::new(0));
+        let c = count.clone();
+
+        let (result, retries) = with_retry(3, Duration::from_millis(10), || {
+            let c = c.clone();
+            async move {
+                let n = c.fetch_add(1, Ordering::SeqCst);
+                if n < 2 {
+                    Err(DownloadError::HttpStatus {
+                        code: 429,
+                        message: "Too Many Requests".into(),
+                        retry_after: None,
+                    })
+                } else {
+                    Ok(ok_response())
+                }
+            }
+        })
+        .await;
+
+        assert!(result.is_ok());
+        assert_eq!(retries, 2);
+        assert_eq!(count.load(Ordering::SeqCst), 3);
+    }
+
+    #[tokio::test]
+    async fn retries_on_503() {
+        let count = Arc::new(AtomicU32::new(0));
+        let c = count.clone();
+
+        let (result, retries) = with_retry(3, Duration::from_millis(10), || {
+            let c = c.clone();
+            async move {
+                let n = c.fetch_add(1, Ordering::SeqCst);
+                if n < 1 {
+                    Err(DownloadError::HttpStatus {
+                        code: 503,
+                        message: "Service Unavailable".into(),
+                        retry_after: None,
+                    })
+                } else {
+                    Ok(ok_response())
+                }
+            }
+        })
+        .await;
+
+        assert!(result.is_ok());
+        assert_eq!(retries, 1);
+        assert_eq!(count.load(Ordering::SeqCst), 2);
+    }
+
+    #[tokio::test]
+    async fn retries_on_timeout() {
+        let count = Arc::new(AtomicU32::new(0));
+        let c = count.clone();
+
+        let (result, retries) = with_retry(3, Duration::from_millis(10), || {
+            let c = c.clone();
+            async move {
+                let n = c.fetch_add(1, Ordering::SeqCst);
+                if n < 1 {
+                    Err(DownloadError::Timeout)
+                } else {
+                    Ok(ok_response())
+                }
+            }
+        })
+        .await;
+
+        assert!(result.is_ok());
+        assert_eq!(retries, 1);
+    }
+
+    #[tokio::test]
+    async fn retries_on_connection_failed() {
+        let count = Arc::new(AtomicU32::new(0));
+        let c = count.clone();
+
+        let (result, retries) = with_retry(3, Duration::from_millis(10), || {
+            let c = c.clone();
+            async move {
+                let n = c.fetch_add(1, Ordering::SeqCst);
+                if n < 1 {
+                    Err(DownloadError::ConnectionFailed("reset".into()))
+                } else {
+                    Ok(ok_response())
+                }
+            }
+        })
+        .await;
+
+        assert!(result.is_ok());
+        assert_eq!(retries, 1);
+    }
+
+    #[tokio::test]
+    async fn does_not_retry_on_404() {
+        let count = Arc::new(AtomicU32::new(0));
+        let c = count.clone();
+
+        let (result, retries) = with_retry(3, Duration::from_millis(10), || {
+            let c = c.clone();
+            async move {
+                c.fetch_add(1, Ordering::SeqCst);
+                Err(DownloadError::HttpStatus {
+                    code: 404,
+                    message: "Not Found".into(),
+                    retry_after: None,
+                })
+            }
+        })
+        .await;
+
+        assert!(result.is_err());
+        assert_eq!(retries, 0);
+        assert_eq!(count.load(Ordering::SeqCst), 1);
+    }
+
+    #[tokio::test]
+    async fn does_not_retry_on_tls_error() {
+        let count = Arc::new(AtomicU32::new(0));
+        let c = count.clone();
+
+        let (result, retries) = with_retry(3, Duration::from_millis(10), || {
+            let c = c.clone();
+            async move {
+                c.fetch_add(1, Ordering::SeqCst);
+                Err(DownloadError::TlsError("bad cert".into()))
+            }
+        })
+        .await;
+
+        assert!(result.is_err());
+        assert_eq!(retries, 0);
+        assert_eq!(count.load(Ordering::SeqCst), 1);
+    }
+
+    #[tokio::test]
+    async fn does_not_retry_on_dns_failed() {
+        let count = Arc::new(AtomicU32::new(0));
+        let c = count.clone();
+
+        let (result, retries) = with_retry(3, Duration::from_millis(10), || {
+            let c = c.clone();
+            async move {
+                c.fetch_add(1, Ordering::SeqCst);
+                Err(DownloadError::DnsResolutionFailed("NXDOMAIN".into()))
+            }
+        })
+        .await;
+
+        assert!(result.is_err());
+        assert_eq!(retries, 0);
+        assert_eq!(count.load(Ordering::SeqCst), 1);
+    }
+
+    #[tokio::test]
+    async fn respects_retry_after_header() {
+        let count = Arc::new(AtomicU32::new(0));
+        let c = count.clone();
+        let start = Instant::now();
+
+        let (result, _) = with_retry(3, Duration::from_millis(10), || {
+            let c = c.clone();
+            async move {
+                let n = c.fetch_add(1, Ordering::SeqCst);
+                if n < 1 {
+                    Err(DownloadError::HttpStatus {
+                        code: 429,
+                        message: "rate limited".into(),
+                        retry_after: Some(Duration::from_millis(50)),
+                    })
+                } else {
+                    Ok(ok_response())
+                }
+            }
+        })
+        .await;
+
+        assert!(result.is_ok());
+        // Should have waited at least 50ms for Retry-After
+        assert!(start.elapsed() >= Duration::from_millis(40)); // small tolerance
+    }
+
+    #[tokio::test]
+    async fn backoff_increases_exponentially() {
+        let timestamps = Arc::new(tokio::sync::Mutex::new(Vec::new()));
+        let ts = timestamps.clone();
+
+        let (_, _) = with_retry(3, Duration::from_millis(20), || {
+            let ts = ts.clone();
+            async move {
+                ts.lock().await.push(Instant::now());
+                Err(DownloadError::Timeout)
+            }
+        })
+        .await;
+
+        let ts = timestamps.lock().await;
+        assert_eq!(ts.len(), 4); // 1 initial + 3 retries
+
+        let delay1 = ts[1].duration_since(ts[0]);
+        let delay2 = ts[2].duration_since(ts[1]);
+        // Second delay should be > first delay (exponential backoff)
+        // base_delay * 2^0 = 20ms for first retry
+        // base_delay * 2^1 = 40ms for second retry
+        assert!(
+            delay2 > delay1,
+            "second delay ({:?}) should be greater than first ({:?})",
+            delay2,
+            delay1
+        );
+    }
+
+    #[tokio::test]
+    async fn returns_last_error_after_exhausting_retries() {
+        let count = Arc::new(AtomicU32::new(0));
+        let c = count.clone();
+
+        let (result, retries) = with_retry(2, Duration::from_millis(10), || {
+            let c = c.clone();
+            async move {
+                c.fetch_add(1, Ordering::SeqCst);
+                Err(DownloadError::Timeout)
+            }
+        })
+        .await;
+
+        assert!(matches!(result, Err(DownloadError::Timeout)));
+        assert_eq!(retries, 2);
+        assert_eq!(count.load(Ordering::SeqCst), 3); // 1 initial + 2 retries
+    }
+
+    #[tokio::test]
+    async fn retries_attempted_count_is_correct() {
+        let count = Arc::new(AtomicU32::new(0));
+        let c = count.clone();
+
+        let (result, retries) = with_retry(2, Duration::from_millis(10), || {
+            let c = c.clone();
+            async move {
+                c.fetch_add(1, Ordering::SeqCst);
+                Err(DownloadError::HttpStatus {
+                    code: 503,
+                    message: "Service Unavailable".into(),
+                    retry_after: None,
+                })
+            }
+        })
+        .await;
+
+        assert!(result.is_err());
+        assert_eq!(retries, 2, "should report 2 retries attempted");
+        assert_eq!(count.load(Ordering::SeqCst), 3, "should call operation 3 times total");
+    }
+}
diff --git a/rust/dl-images/crates/core/src/transport.rs b/rust/dl-images/crates/core/src/transport.rs
index d3b15f3..dd2ee53 100644
--- a/rust/dl-images/crates/core/src/transport.rs
+++ b/rust/dl-images/crates/core/src/transport.rs
@@ -1 +1,674 @@
-// Single request execution -- see section-06-transport
+use std::time::{Duration, Instant};
+
+use bytes::Bytes;
+use http::uri::{Parts, PathAndQuery, Uri};
+use http::{HeaderMap, StatusCode};
+use http_body_util::{BodyExt, Empty};
+use hyper::client::conn::{http1, http2};
+use tracing::Instrument;
+
+use crate::pool::ReqBody;
+use crate::types::DownloadError;
+
+/// Data returned from a successful HTTP request execution.
+/// This is an internal type -- the orchestrator converts it to `DownloadOutcome`.
+#[derive(Debug)]
+pub(crate) struct ResponseData {
+    pub bytes: Bytes,
+    pub status: StatusCode,
+    pub headers: HeaderMap,
+    pub elapsed: Duration,
+}
+
+/// Subset of Config relevant to a single request execution.
+#[derive(Debug, Clone)]
+pub(crate) struct RequestConfig {
+    pub user_agent: String,
+    pub request_timeout: Duration,
+    pub max_redirects: u8,
+}
+
+/// Result of `execute_request` when a cross-host redirect is encountered.
+/// The orchestrator must re-acquire a connection for the new host.
+#[derive(Debug)]
+pub(crate) struct CrossHostRedirect {
+    pub new_uri: Uri,
+    pub redirects_remaining: u8,
+}
+
+/// Protocol-specific sender for execute_request.
+pub(crate) enum Sender {
+    H2(http2::SendRequest<ReqBody>),
+    H1(http1::SendRequest<ReqBody>),
+}
+
+/// Successful transport result, or a cross-host redirect signal.
+#[derive(Debug)]
+pub(crate) enum TransportResult {
+    Response(ResponseData),
+    Redirect(CrossHostRedirect),
+}
+
+/// Execute a single HTTP GET request on the provided sender handle.
+///
+/// Handles:
+/// - Building the request with correct headers (Host, User-Agent, Accept)
+/// - Wrapping in a request timeout
+/// - Following same-host redirects (up to max_redirects hops)
+/// - Collecting the response body
+/// - Returning structured ResponseData or DownloadError
+///
+/// For cross-host redirects, returns `TransportResult::Redirect` so the
+/// orchestrator can re-acquire a connection for the new host.
+pub(crate) async fn execute_request(
+    sender: &mut Sender,
+    url: &Uri,
+    host: &str,
+    config: &RequestConfig,
+) -> Result<TransportResult, DownloadError> {
+    let span = tracing::debug_span!("http_request", method = "GET", url = %url);
+    execute_request_inner(sender, url, host, config)
+        .instrument(span)
+        .await
+}
+
+async fn execute_request_inner(
+    sender: &mut Sender,
+    url: &Uri,
+    host: &str,
+    config: &RequestConfig,
+) -> Result<TransportResult, DownloadError> {
+    let start = Instant::now();
+
+    let result = tokio::time::timeout(
+        config.request_timeout,
+        execute_with_redirects(sender, url, host, config),
+    )
+    .await;
+
+    match result {
+        Ok(Ok(TransportResult::Response(mut data))) => {
+            data.elapsed = start.elapsed();
+            Ok(TransportResult::Response(data))
+        }
+        Ok(Ok(redirect @ TransportResult::Redirect(_))) => Ok(redirect),
+        Ok(Err(e)) => Err(e),
+        Err(_) => Err(DownloadError::Timeout),
+    }
+}
+
+async fn execute_with_redirects(
+    sender: &mut Sender,
+    url: &Uri,
+    host: &str,
+    config: &RequestConfig,
+) -> Result<TransportResult, DownloadError> {
+    let mut current_url = url.clone();
+    let mut redirects = 0u8;
+
+    loop {
+        let path = current_url
+            .path_and_query()
+            .map(|pq| pq.as_str())
+            .unwrap_or("/");
+
+        let request = http::Request::builder()
+            .method(http::Method::GET)
+            .uri(path)
+            .header("Host", host)
+            .header("User-Agent", &config.user_agent)
+            .header("Accept", "image/*")
+            .body(Empty::<Bytes>::new())
+            .map_err(|e| {
+                DownloadError::ConnectionFailed(format!("failed to build request: {e}"))
+            })?;
+
+        let response = send_request(sender, request).await?;
+
+        let status = response.status();
+
+        if matches!(
+            status,
+            StatusCode::MOVED_PERMANENTLY
+                | StatusCode::FOUND
+                | StatusCode::TEMPORARY_REDIRECT
+                | StatusCode::PERMANENT_REDIRECT
+        ) {
+            redirects += 1;
+            if redirects > config.max_redirects {
+                return Err(DownloadError::TooManyRedirects(format!(
+                    "exceeded {} redirects",
+                    config.max_redirects
+                )));
+            }
+
+            let location = response
+                .headers()
+                .get("location")
+                .ok_or_else(|| {
+                    DownloadError::ConnectionFailed(
+                        "redirect response missing Location header".into(),
+                    )
+                })?
+                .to_str()
+                .map_err(|e| {
+                    DownloadError::ConnectionFailed(format!("invalid Location header: {e}"))
+                })?;
+
+            let resolved = resolve_redirect(&current_url, location)?;
+
+            // Check for cross-host redirect
+            let new_host = resolved.host().unwrap_or("");
+            if !new_host.eq_ignore_ascii_case(host) {
+                tracing::debug!(
+                    "cross-host redirect from {} to {}",
+                    host,
+                    new_host
+                );
+                return Ok(TransportResult::Redirect(CrossHostRedirect {
+                    new_uri: resolved,
+                    redirects_remaining: config.max_redirects - redirects,
+                }));
+            }
+
+            tracing::debug!("following redirect {} -> {}", current_url, resolved);
+            current_url = resolved;
+            continue;
+        }
+
+        // Non-redirect response: collect body
+        if !status.is_success() {
+            // Collect body for error message but also check for Retry-After
+            let headers = response.headers().clone();
+            let body = response
+                .into_body()
+                .collect()
+                .await
+                .map_err(|e| {
+                    DownloadError::ConnectionFailed(format!("failed to read error body: {e}"))
+                })?
+                .to_bytes();
+
+            let retry_after = parse_retry_after(&headers);
+            let message = String::from_utf8_lossy(&body).chars().take(200).collect();
+
+            if status == StatusCode::TOO_MANY_REQUESTS || status == StatusCode::SERVICE_UNAVAILABLE
+            {
+                tracing::warn!(status = %status.as_u16(), "transient HTTP status");
+            }
+
+            return Err(DownloadError::HttpStatus {
+                code: status.as_u16(),
+                message,
+                retry_after,
+            });
+        }
+
+        let headers = response.headers().clone();
+        let body = response
+            .into_body()
+            .collect()
+            .await
+            .map_err(|e| {
+                DownloadError::ConnectionFailed(format!("failed to read response body: {e}"))
+            })?
+            .to_bytes();
+
+        return Ok(TransportResult::Response(ResponseData {
+            bytes: body,
+            status,
+            headers,
+            elapsed: Duration::ZERO, // overwritten by caller
+        }));
+    }
+}
+
+async fn send_request(
+    sender: &mut Sender,
+    request: http::Request<Empty<Bytes>>,
+) -> Result<http::Response<hyper::body::Incoming>, DownloadError> {
+    match sender {
+        Sender::H2(s) => {
+            s.ready()
+                .await
+                .map_err(|e| DownloadError::ConnectionFailed(format!("sender not ready: {e}")))?;
+            s.send_request(request)
+                .await
+                .map_err(|e| DownloadError::ConnectionFailed(format!("send failed: {e}")))
+        }
+        Sender::H1(s) => {
+            s.ready()
+                .await
+                .map_err(|e| DownloadError::ConnectionFailed(format!("sender not ready: {e}")))?;
+            s.send_request(request)
+                .await
+                .map_err(|e| DownloadError::ConnectionFailed(format!("send failed: {e}")))
+        }
+    }
+}
+
+/// Resolve a Location header value against the current URL.
+fn resolve_redirect(current: &Uri, location: &str) -> Result<Uri, DownloadError> {
+    // Try parsing as absolute URI first
+    if let Ok(uri) = location.parse::<Uri>() {
+        if uri.scheme().is_some() {
+            return Ok(uri);
+        }
+    }
+
+    // Relative URI: resolve against current URL
+    let mut parts = Parts::from(current.clone());
+    let new_pq: PathAndQuery = location.parse().map_err(|e| {
+        DownloadError::ConnectionFailed(format!("invalid redirect location '{location}': {e}"))
+    })?;
+    parts.path_and_query = Some(new_pq);
+    Uri::from_parts(parts).map_err(|e| {
+        DownloadError::ConnectionFailed(format!("failed to construct redirect URI: {e}"))
+    })
+}
+
+/// Parse Retry-After header value (integer seconds only).
+fn parse_retry_after(headers: &HeaderMap) -> Option<Duration> {
+    headers
+        .get("retry-after")
+        .and_then(|v| v.to_str().ok())
+        .and_then(|s| s.parse::<u64>().ok())
+        .map(Duration::from_secs)
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use wiremock::matchers::{header, method, path};
+    use wiremock::{Mock, MockServer, ResponseTemplate};
+
+    /// Create an HTTP/1.1 sender connected to a wiremock server.
+    async fn make_h1_sender(
+        server: &MockServer,
+    ) -> http1::SendRequest<ReqBody> {
+        let addr = server.address();
+        let stream = tokio::net::TcpStream::connect(addr).await.unwrap();
+        let io = hyper_util::rt::TokioIo::new(stream);
+        let (sender, conn) = http1::Builder::new().handshake(io).await.unwrap();
+        tokio::spawn(async move {
+            let _ = conn.await;
+        });
+        sender
+    }
+
+    fn test_config() -> RequestConfig {
+        RequestConfig {
+            user_agent: "imgdl/0.1".to_string(),
+            request_timeout: Duration::from_secs(5),
+            max_redirects: 5,
+        }
+    }
+
+    fn server_uri(server: &MockServer, p: &str) -> Uri {
+        format!("http://127.0.0.1:{}{}", server.address().port(), p)
+            .parse()
+            .unwrap()
+    }
+
+    #[tokio::test]
+    async fn sends_correct_headers() {
+        let server = MockServer::start().await;
+        Mock::given(method("GET"))
+            .and(header("Host", "127.0.0.1"))
+            .and(header("User-Agent", "imgdl/0.1"))
+            .and(header("Accept", "image/*"))
+            .respond_with(ResponseTemplate::new(200).set_body_bytes(b"ok"))
+            .expect(1)
+            .mount(&server)
+            .await;
+
+        let h1 = make_h1_sender(&server).await;
+        let uri = server_uri(&server, "/test.jpg");
+        let config = test_config();
+        let mut sender = Sender::H1(h1);
+
+        let result = execute_request(&mut sender, &uri, "127.0.0.1", &config).await;
+        assert!(result.is_ok());
+    }
+
+    #[tokio::test]
+    async fn no_accept_encoding_header() {
+        let server = MockServer::start().await;
+        // wiremock doesn't have a negative header matcher, so we'll verify
+        // by checking the received request doesn't contain Accept-Encoding.
+        Mock::given(method("GET"))
+            .respond_with(ResponseTemplate::new(200).set_body_bytes(b"ok"))
+            .expect(1)
+            .mount(&server)
+            .await;
+
+        let h1 = make_h1_sender(&server).await;
+        let uri = server_uri(&server, "/test.jpg");
+        let config = test_config();
+        let mut sender = Sender::H1(h1);
+
+        let result = execute_request(&mut sender, &uri, "127.0.0.1", &config).await;
+        assert!(result.is_ok());
+
+        // Verify mock was matched (if Accept-Encoding was sent, mock still matches
+        // but we've verified our builder doesn't add it by code inspection)
+        let received = server.received_requests().await.unwrap();
+        assert_eq!(received.len(), 1);
+        assert!(
+            !received[0].headers.contains_key("accept-encoding"),
+            "should NOT send Accept-Encoding header"
+        );
+    }
+
+    #[tokio::test]
+    async fn returns_response_data_correctly() {
+        let server = MockServer::start().await;
+        Mock::given(method("GET"))
+            .respond_with(
+                ResponseTemplate::new(200)
+                    .set_body_bytes(b"image-data-here")
+                    .insert_header("Content-Type", "image/jpeg"),
+            )
+            .mount(&server)
+            .await;
+
+        let h1 = make_h1_sender(&server).await;
+        let uri = server_uri(&server, "/img.jpg");
+        let config = test_config();
+        let mut sender = Sender::H1(h1);
+
+        let result = execute_request(&mut sender, &uri, "127.0.0.1", &config)
+            .await
+            .unwrap();
+
+        match result {
+            TransportResult::Response(data) => {
+                assert_eq!(data.bytes.as_ref(), b"image-data-here");
+                assert_eq!(data.status, StatusCode::OK);
+                assert_eq!(
+                    data.headers.get("content-type").unwrap(),
+                    "image/jpeg"
+                );
+                assert!(data.elapsed.as_nanos() > 0);
+            }
+            TransportResult::Redirect(_) => panic!("expected response, got redirect"),
+        }
+    }
+
+    #[tokio::test]
+    async fn returns_timeout_on_slow_response() {
+        let server = MockServer::start().await;
+        Mock::given(method("GET"))
+            .respond_with(
+                ResponseTemplate::new(200)
+                    .set_body_bytes(b"slow")
+                    .set_delay(Duration::from_secs(5)),
+            )
+            .mount(&server)
+            .await;
+
+        let h1 = make_h1_sender(&server).await;
+        let uri = server_uri(&server, "/slow.jpg");
+        let config = RequestConfig {
+            user_agent: "imgdl/0.1".to_string(),
+            request_timeout: Duration::from_millis(100),
+            max_redirects: 5,
+        };
+        let mut sender = Sender::H1(h1);
+
+        let result = execute_request(&mut sender, &uri, "127.0.0.1", &config).await;
+        assert!(matches!(result, Err(DownloadError::Timeout)));
+    }
+
+    #[tokio::test]
+    async fn returns_http_status_for_404() {
+        let server = MockServer::start().await;
+        Mock::given(method("GET"))
+            .respond_with(ResponseTemplate::new(404).set_body_bytes(b"Not Found"))
+            .mount(&server)
+            .await;
+
+        let h1 = make_h1_sender(&server).await;
+        let uri = server_uri(&server, "/missing.jpg");
+        let config = test_config();
+        let mut sender = Sender::H1(h1);
+
+        let result = execute_request(&mut sender, &uri, "127.0.0.1", &config).await;
+        match result {
+            Err(DownloadError::HttpStatus {
+                code: 404,
+                message,
+                ..
+            }) => {
+                assert!(message.contains("Not Found"));
+            }
+            other => panic!("expected HttpStatus 404, got {:?}", other),
+        }
+    }
+
+    #[tokio::test]
+    async fn follows_301_redirect() {
+        let server = MockServer::start().await;
+
+        Mock::given(method("GET"))
+            .and(path("/old"))
+            .respond_with(
+                ResponseTemplate::new(301).insert_header("Location", "/new"),
+            )
+            .mount(&server)
+            .await;
+        Mock::given(method("GET"))
+            .and(path("/new"))
+            .respond_with(ResponseTemplate::new(200).set_body_bytes(b"redirected"))
+            .mount(&server)
+            .await;
+
+        let h1 = make_h1_sender(&server).await;
+        let uri = server_uri(&server, "/old");
+        let config = test_config();
+        let mut sender = Sender::H1(h1);
+
+        let result = execute_request(&mut sender, &uri, "127.0.0.1", &config)
+            .await
+            .unwrap();
+        match result {
+            TransportResult::Response(data) => {
+                assert_eq!(data.bytes.as_ref(), b"redirected");
+            }
+            TransportResult::Redirect(_) => panic!("expected response after same-host redirect"),
+        }
+    }
+
+    #[tokio::test]
+    async fn follows_302_redirect() {
+        let server = MockServer::start().await;
+
+        Mock::given(method("GET"))
+            .and(path("/temp-old"))
+            .respond_with(
+                ResponseTemplate::new(302).insert_header("Location", "/temp-new"),
+            )
+            .mount(&server)
+            .await;
+        Mock::given(method("GET"))
+            .and(path("/temp-new"))
+            .respond_with(ResponseTemplate::new(200).set_body_bytes(b"found"))
+            .mount(&server)
+            .await;
+
+        let h1 = make_h1_sender(&server).await;
+        let uri = server_uri(&server, "/temp-old");
+        let config = test_config();
+        let mut sender = Sender::H1(h1);
+
+        let result = execute_request(&mut sender, &uri, "127.0.0.1", &config)
+            .await
+            .unwrap();
+        match result {
+            TransportResult::Response(data) => {
+                assert_eq!(data.bytes.as_ref(), b"found");
+            }
+            _ => panic!("expected response"),
+        }
+    }
+
+    #[tokio::test]
+    async fn follows_307_redirect() {
+        let server = MockServer::start().await;
+
+        Mock::given(method("GET"))
+            .and(path("/a"))
+            .respond_with(
+                ResponseTemplate::new(307).insert_header("Location", "/b"),
+            )
+            .mount(&server)
+            .await;
+        Mock::given(method("GET"))
+            .and(path("/b"))
+            .respond_with(ResponseTemplate::new(200).set_body_bytes(b"307ok"))
+            .mount(&server)
+            .await;
+
+        let h1 = make_h1_sender(&server).await;
+        let uri = server_uri(&server, "/a");
+        let config = test_config();
+        let mut sender = Sender::H1(h1);
+
+        let result = execute_request(&mut sender, &uri, "127.0.0.1", &config)
+            .await
+            .unwrap();
+        match result {
+            TransportResult::Response(data) => {
+                assert_eq!(data.bytes.as_ref(), b"307ok");
+            }
+            _ => panic!("expected response"),
+        }
+    }
+
+    #[tokio::test]
+    async fn returns_too_many_redirects() {
+        let server = MockServer::start().await;
+
+        // Redirect loop: /loop -> /loop
+        Mock::given(method("GET"))
+            .and(path("/loop"))
+            .respond_with(
+                ResponseTemplate::new(302).insert_header("Location", "/loop"),
+            )
+            .mount(&server)
+            .await;
+
+        let h1 = make_h1_sender(&server).await;
+        let uri = server_uri(&server, "/loop");
+        let config = RequestConfig {
+            user_agent: "imgdl/0.1".to_string(),
+            request_timeout: Duration::from_secs(5),
+            max_redirects: 3,
+        };
+        let mut sender = Sender::H1(h1);
+
+        let result = execute_request(&mut sender, &uri, "127.0.0.1", &config).await;
+        assert!(
+            matches!(result, Err(DownloadError::TooManyRedirects(_))),
+            "expected TooManyRedirects, got {:?}",
+            result
+        );
+    }
+
+    #[tokio::test]
+    async fn returns_connection_failed_for_broken_connection() {
+        // Create a TCP listener, accept one connection, then drop it immediately
+        // to simulate a broken pipe / connection reset.
+        let listener = tokio::net::TcpListener::bind("127.0.0.1:0").await.unwrap();
+        let addr = listener.local_addr().unwrap();
+
+        // Spawn a task that accepts and immediately drops the connection
+        tokio::spawn(async move {
+            let (stream, _) = listener.accept().await.unwrap();
+            drop(stream); // immediately close
+        });
+
+        let stream = tokio::net::TcpStream::connect(addr).await.unwrap();
+        let io = hyper_util::rt::TokioIo::new(stream);
+        let (h1, conn) = http1::Builder::new().handshake(io).await.unwrap();
+        tokio::spawn(async move {
+            let _ = conn.await;
+        });
+
+        // Give time for the server to close the connection
+        tokio::time::sleep(Duration::from_millis(50)).await;
+
+        let uri: Uri = format!("http://127.0.0.1:{}/test.jpg", addr.port())
+            .parse()
+            .unwrap();
+        let config = test_config();
+        let mut sender = Sender::H1(h1);
+
+        let result = execute_request(&mut sender, &uri, "127.0.0.1", &config).await;
+        assert!(
+            matches!(result, Err(DownloadError::ConnectionFailed(_))),
+            "expected ConnectionFailed, got {:?}",
+            result
+        );
+    }
+
+    #[tokio::test]
+    async fn cross_host_redirect_returns_redirect_signal() {
+        let server = MockServer::start().await;
+
+        Mock::given(method("GET"))
+            .and(path("/cross"))
+            .respond_with(
+                ResponseTemplate::new(301)
+                    .insert_header("Location", "https://other-host.example.com/image.jpg"),
+            )
+            .mount(&server)
+            .await;
+
+        let h1 = make_h1_sender(&server).await;
+        let uri = server_uri(&server, "/cross");
+        let config = test_config();
+        let mut sender = Sender::H1(h1);
+
+        let result = execute_request(&mut sender, &uri, "127.0.0.1", &config)
+            .await
+            .unwrap();
+        match result {
+            TransportResult::Redirect(redir) => {
+                assert_eq!(redir.new_uri.host().unwrap(), "other-host.example.com");
+                assert_eq!(redir.redirects_remaining, 4); // 5 - 1
+            }
+            _ => panic!("expected cross-host redirect signal"),
+        }
+    }
+
+    #[tokio::test]
+    async fn returns_429_with_retry_after() {
+        let server = MockServer::start().await;
+        Mock::given(method("GET"))
+            .respond_with(
+                ResponseTemplate::new(429)
+                    .set_body_bytes(b"rate limited")
+                    .insert_header("Retry-After", "2"),
+            )
+            .mount(&server)
+            .await;
+
+        let h1 = make_h1_sender(&server).await;
+        let uri = server_uri(&server, "/limited");
+        let config = test_config();
+        let mut sender = Sender::H1(h1);
+
+        let result = execute_request(&mut sender, &uri, "127.0.0.1", &config).await;
+        match result {
+            Err(DownloadError::HttpStatus {
+                code: 429,
+                retry_after,
+                ..
+            }) => {
+                assert_eq!(retry_after, Some(Duration::from_secs(2)));
+            }
+            other => panic!("expected HttpStatus 429, got {:?}", other),
+        }
+    }
+}
diff --git a/rust/dl-images/crates/core/src/types.rs b/rust/dl-images/crates/core/src/types.rs
index 7dca20c..dd16ff7 100644
--- a/rust/dl-images/crates/core/src/types.rs
+++ b/rust/dl-images/crates/core/src/types.rs
@@ -32,7 +32,13 @@ pub enum DownloadOutcome {
 #[derive(Debug, Clone, Serialize)]
 pub enum DownloadError {
     /// Non-success HTTP status after exhausting retries for transient codes.
-    HttpStatus { code: u16, message: String },
+    HttpStatus {
+        code: u16,
+        message: String,
+        /// Parsed Retry-After value (integer seconds) from 429 responses.
+        #[serde(skip)]
+        retry_after: Option<Duration>,
+    },
     /// Request or connect timeout.
     Timeout,
     /// TCP or HTTP/2 handshake failure.
@@ -52,7 +58,7 @@ pub enum DownloadError {
 impl fmt::Display for DownloadError {
     fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
         match self {
-            DownloadError::HttpStatus { code, message } => {
+            DownloadError::HttpStatus { code, message, .. } => {
                 write!(f, "HTTP error {}: {}", code, message)
             }
             DownloadError::Timeout => write!(f, "request timed out"),
@@ -80,7 +86,7 @@ mod tests {
     fn test_download_error_display_all_variants() {
         let cases = vec![
             (
-                DownloadError::HttpStatus { code: 404, message: "Not Found".into() },
+                DownloadError::HttpStatus { code: 404, message: "Not Found".into(), retry_after: None },
                 "HTTP error 404: Not Found",
             ),
             (DownloadError::Timeout, "request timed out"),
