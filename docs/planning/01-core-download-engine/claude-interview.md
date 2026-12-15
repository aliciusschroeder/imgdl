# Interview Transcript

## Q1: Retry Policy

**Question:** What retry policy should failed downloads use? For example: no retries (fail fast), fixed retry count with backoff, or retry only specific errors (e.g. 429/503 but not 404)?

**Answer:** Retry transient errors — retry 429, 503, timeouts, connection resets with exponential backoff (e.g. 3 attempts). Do not retry client errors like 404.

## Q2: HTTP/1.1 Fallback

**Question:** How important is HTTP/1.1 fallback? Research shows using hyper directly means managing protocol negotiation yourself. Should we negotiate via ALPN and fall back, or is it acceptable to fail if a host doesn't support HTTP/2?

**Answer:** Full ALPN fallback — negotiate via ALPN, use HTTP/2 if available, fall back to HTTP/1.1 transparently.

## Q3: Progress Reporting

**Question:** Should the batch download report progress as it runs, or just return final results? This affects the API shape significantly.

**Answer:** Final results only — return `Vec<DownloadResult>` when the entire batch completes.

## Q4: Content Validation

**Question:** Should downloaded images be validated after download? For example: check magic bytes match expected image format, verify content-length matches bytes received, reject zero-byte responses?

**Answer:** Basic validation — verify content-length matches, reject zero-byte responses, detect truncated downloads.

## Q5: Rate Limiting

**Question:** Should there be per-host rate limiting to avoid being blocked when downloading hundreds of images? The spec mentions ~10 hosts with hundreds of images.

**Answer:** Concurrency limit only — limit concurrent requests per host (e.g. 50-100 streams) but no explicit rate limiting. Only concurrency-based backpressure.

## Q6: Duplicate URLs and Result Ordering

**Question:** What should happen with duplicate URLs in a batch? And should the result order match input order?

**Answer:** Deduplicate, preserve input order — skip duplicate URLs (download once), return results in same order as input. Duplicates share the same result.

## Q7: DNS Resolution

**Question:** For DNS resolution, should we use a simple async resolver with caching, or integrate a full DNS library like hickory-dns? The spec mentions ~10 hosts, so DNS overhead is minimal.

**Answer:** Simple tokio resolve + HashMap cache — use `tokio::net` for initial resolution, cache in a HashMap with TTL. Sufficient for ~10 hosts.

## Q8: Connection Pool Size

**Question:** For the connection pool, the research found that multiple HTTP/2 connections per host can 2x throughput. Given the gVisor/netstack throughput limitations, should we support multiple connections per host?

**Answer:** Configurable pool size — let the user configure connections-per-host (1-N), auto-scale based on MAX_CONCURRENT_STREAMS.

## Q9: Logging and Tracing

**Question:** Should we add structured logging/tracing instrumentation? This is standard in async Rust projects and helps debugging in production (Modal).

**Answer:** Use the `tracing` crate with span-per-request instrumentation. Callers can configure subscriber (stdout, JSON, etc.).

## Q10: Batch Size Range

**Question:** What's a realistic batch size range to optimize for? The spec says 'hundreds' but want to confirm the upper bound for buffer pre-allocation and memory planning.

**Answer:** 100-500 images per batch. Pre-allocate buffer pool for ~500 concurrent small images.
