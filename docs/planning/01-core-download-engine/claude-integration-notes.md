# Integration Notes

Analysis of Opus review suggestions and decisions on what to integrate.

## Integrating

### #1 Connection Pool Race Conditions → INTEGRATING
The TOCTOU race is real. Switching to `tokio::sync::Mutex` for pool mutations and adding `tokio::sync::Notify` for stream availability notification. Short critical sections make Mutex appropriate.

### #2 + #5 HTTP/1.1 Fallback Underspecified → INTEGRATING
HTTP/1.1 path needs concrete design. Adding: separate pool behavior (1 connection = 1 in-flight request), HTTP/1.1 `SendRequest` is NOT Clone so each connection handles one request at a time, and the `"http1"` feature flag on hyper.

### #3 buffer_size Unused → INTEGRATING
Repurposing `buffer_size` as the value for `initial_stream_window_size` on the HTTP/2 builder. This gives it a real effect on performance.

### #4 Dedup + Naming Interaction → INTEGRATING
Documenting that duplicate URLs share the same file path. For Sequential naming, the index tracks unique download order, not input position. Adding explicit API contract documentation.

### #6 content_hash Always Computed → INTEGRATING
Making `content_hash` an `Option<String>`. Only compute when naming strategy is ContentHash, or write_metadata/write_summary is true.

### #7 DNS Negative Caching → INTEGRATING
Adding negative caching with shorter TTL (30s). Prevents thundering herd on bad hostnames.

### #8 Retry Must Re-acquire Connections → INTEGRATING (CRITICAL)
This is a correctness bug. The retry loop must call `pool.acquire(host)` on each attempt, not reuse a captured sender. Restructuring the orchestrator's fan-out closure.

### #9 Filename Collision Race → INTEGRATING
Using `OpenOptions::create_new(true)` for atomic file creation instead of check-then-write.

### #13 User-Agent Config → INTEGRATING
Adding `user_agent: String` to Config with default `"imgdl/0.1"`.

### #14 IndexMap Dependency → INTEGRATING
Adding `indexmap = "2"` to dependencies.

### #15 wiremock No HTTP/2 → INTEGRATING
Using an in-process hyper HTTP/2 server for multiplexing tests. Keeping wiremock for general HTTP/1.1 testing.

### #16 Missing Time Dependency → INTEGRATING
Adding `chrono = "0.4"` for ISO 8601 timestamps in metadata.

### #19 Persistent Downloader Struct → INTEGRATING
Major API change but clearly the right call. Connection pool and DNS cache should persist across batches. Changing from `download_batch()` free function to `Downloader::new(config)` + `downloader.download_batch(urls, output_dir)`.

### #20 HTTP Redirect Handling → INTEGRATING
Adding redirect following (max 5 hops) to transport.rs. 3xx responses follow the Location header. Redirects do not count as retries.

### #21 Accept Headers → INTEGRATING
Setting `Accept: image/*` and not sending `Accept-Encoding` (we don't handle decompression).

## NOT Integrating

### #10 Backpressure Between Download and Write → NOTED ONLY
Fine for stated batch sizes (500 * 500KB = 250MB worst case). Adding a comment documenting peak memory formula.

### #11 tokio::fs Blocking Pool → NOTED ONLY
Acceptable for the use case. Will note the constraint but not add a separate write semaphore for v1.

### #12 FileHeader Naming → KEEPING CURRENT NAME
The name is clear in context of the NamingStrategy enum. Not worth a rename.

### #17 Serialize on DownloadError → ACKNOWLEDGED
String payloads avoid the issue. No change needed, just a constraint to be aware of.

### #18 Graceful Shutdown / CancellationToken → DEFERRING
Over-engineering for v1. JoinSet drop cancels tasks. Partially written files are an acceptable edge case. Can add CancellationToken later if needed.
