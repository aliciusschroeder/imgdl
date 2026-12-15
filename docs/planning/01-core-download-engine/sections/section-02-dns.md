Now I have all the context needed. Let me generate the section content.

# Section 02: DNS Cache (`dns.rs`)

## Overview

This section implements an async DNS resolver with a HashMap-based cache and TTL expiration. The DNS cache wraps `tokio::net::lookup_host()` and provides thread-safe concurrent access via `tokio::sync::RwLock`. It includes negative caching (30-second TTL for DNS failures) to prevent thundering herd effects when many URLs target a non-existent hostname.

This module is standalone with no dependencies on other `imgdl_core` modules except the `DownloadError` type from `types.rs` (created in section-01-setup). It is consumed by the connection pool (`pool.rs`, section-05) and the orchestrator (`orchestrator.rs`, section-07).

## Dependencies

**Depends on:** section-01-setup (for `DownloadError::DnsResolutionFailed` variant in `crates/core/src/types.rs`)

**Blocks:** section-05-pool, section-07-orchestrator

**Crate dependencies used:** `tokio` (sync, net, time features), `tracing`

These dependencies should already be in `crates/core/Cargo.toml` from section-01-setup:

```toml
tokio = { version = "1", features = ["full"] }
tracing = "0.1"
```

## File to Create

`/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/dns.rs`

Also ensure `lib.rs` declares the module (section-01-setup should have added `mod dns;` already, but verify).

## Tests (Write First)

All tests go in an inline `#[cfg(test)] mod tests` block at the bottom of `dns.rs`. Write these test stubs before implementing the resolver.

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use std::time::Duration;

    #[tokio::test]
    async fn resolve_returns_addresses_for_valid_hostname() {
        // Create a DnsCache with a reasonable TTL (e.g. 60s).
        // Call resolve("localhost", 80).
        // Assert the result is Ok and contains at least one SocketAddr.
    }

    #[tokio::test]
    async fn resolve_returns_cached_result_on_second_call() {
        // Create a DnsCache with a long TTL (e.g. 300s).
        // Call resolve("localhost", 80) twice.
        // Both calls should succeed. The second should return
        // the same addresses as the first (cache hit).
        // Optionally verify via timing: second call should be
        // significantly faster than the first.
    }

    #[tokio::test]
    async fn resolve_re_resolves_after_ttl_expires() {
        // Create a DnsCache with a very short TTL (e.g. 1ms).
        // Call resolve("localhost", 80) and store results.
        // Sleep for longer than the TTL.
        // Call resolve("localhost", 80) again.
        // The call should succeed (re-resolved, not stale).
        // Use tokio::time::sleep to advance past TTL.
    }

    #[tokio::test]
    async fn resolve_caches_dns_failures_with_shorter_ttl() {
        // Create a DnsCache with default TTL.
        // Call resolve() with a hostname guaranteed to fail
        // (e.g. "this-host-definitely-does-not-exist.invalid", 80).
        // Assert the result is Err(DnsResolutionFailed).
        // Call resolve() again immediately for the same host.
        // Assert it returns the same error (from the negative cache),
        // and returns much faster than the first call.
    }

    #[tokio::test]
    async fn resolve_returns_dns_resolution_failed_for_bad_hostname() {
        // Create a DnsCache.
        // Call resolve("nonexistent.invalid", 80).
        // Assert the result is Err and matches DnsResolutionFailed variant.
    }

    #[tokio::test]
    async fn resolve_works_for_different_hosts_independently() {
        // Create a DnsCache.
        // Resolve "localhost" on port 80.
        // Resolve "localhost" on port 443 (different port, same host).
        // Both should succeed independently.
        // Cache key is by host string only (port is appended during
        // lookup but the cache key is just the hostname).
    }

    #[tokio::test]
    async fn concurrent_resolve_calls_are_safe() {
        // Create a shared Arc<DnsCache>.
        // Spawn multiple tokio tasks all resolving the same host.
        // All tasks should complete without panic or deadlock.
        // All results should be Ok with the same addresses.
    }
}
```

## Implementation Details

### Struct Design

The `DnsCache` struct holds a `tokio::sync::RwLock`-protected `HashMap` mapping hostnames to cached entries, plus a configurable TTL and a fixed negative-cache TTL.

```rust
use std::collections::HashMap;
use std::net::SocketAddr;
use std::time::Duration;
use tokio::sync::RwLock;
use tokio::time::Instant;

use crate::types::DownloadError;

/// Thread-safe async DNS resolver with TTL-based caching.
///
/// Wraps `tokio::net::lookup_host()` and caches resolved addresses
/// per hostname. Designed for workloads with a small number of distinct
/// hosts (~10) where a full DNS library like hickory-dns is overkill.
pub struct DnsCache {
    cache: RwLock<HashMap<String, CacheEntry>>,
    ttl: Duration,
    negative_ttl: Duration,
}

struct CacheEntry {
    result: Result<Vec<SocketAddr>, String>,
    expires_at: Instant,
}
```

Key design decisions:

- **Cache key is the hostname string** (e.g., `"cdn.example.com"`), not `(host, port)`. The port is used when calling `lookup_host` but does not affect caching. DNS resolution returns addresses independent of port; the port is just attached to each `SocketAddr` in the result.
- **`CacheEntry::result` is a `Result`** to support both positive and negative caching in a single map. Positive entries store `Ok(Vec<SocketAddr>)`, negative entries store `Err(String)` with the error message.
- **`tokio::sync::RwLock`** is used (not `std::sync::RwLock`) because the critical section may be held across an `.await` point when upgrading from a read miss to a write. Most operations are reads (cache hits), so `RwLock` provides good concurrency. For ~10 hosts this is not performance-critical, but it is the correct async primitive.

### Constructor

```rust
impl DnsCache {
    /// Create a new DNS cache with the given positive TTL.
    /// Negative cache entries use a hardcoded 30-second TTL.
    pub fn new(ttl: Duration) -> Self
}
```

The negative TTL is hardcoded at 30 seconds. This prevents repeated resolution attempts against a bad hostname (e.g., when 100 URLs target a typo'd domain) while still allowing recovery if a DNS outage is transient.

### `resolve` Method

```rust
impl DnsCache {
    /// Resolve a hostname to socket addresses, using the cache.
    ///
    /// On cache hit (within TTL): returns cached addresses immediately.
    /// On cache miss or expired entry: calls tokio::net::lookup_host(),
    /// caches the result, and returns it.
    /// On resolution failure: caches the failure with a shorter TTL
    /// (negative caching) and returns DnsResolutionFailed.
    pub async fn resolve(
        &self,
        host: &str,
        port: u16,
    ) -> Result<Vec<SocketAddr>, DownloadError>
}
```

### Resolution Logic (Pseudocode)

1. **Read lock** the cache and look up the host.
2. If an entry exists and `Instant::now() < entry.expires_at`:
   - If `entry.result` is `Ok(addrs)`, clone and return `Ok(addrs)`. Log a `tracing::debug!` for the cache hit.
   - If `entry.result` is `Err(msg)`, return `Err(DownloadError::DnsResolutionFailed(msg.clone()))`. Log a `tracing::debug!` for the negative cache hit.
3. **Drop the read lock.** The entry is either missing or expired.
4. Call `tokio::net::lookup_host(format!("{host}:{port}"))` and collect the results into a `Vec<SocketAddr>`.
5. **Write lock** the cache.
6. On success: insert `CacheEntry { result: Ok(addrs.clone()), expires_at: Instant::now() + self.ttl }`. Log `tracing::debug!` for the cache miss / resolution. Return `Ok(addrs)`.
7. On failure: insert `CacheEntry { result: Err(error_message.clone()), expires_at: Instant::now() + self.negative_ttl }`. Log `tracing::warn!` for the DNS failure. Return `Err(DownloadError::DnsResolutionFailed(error_message))`.

### Tracing

Use `tracing::debug_span!("dns_resolve", host = %host)` to wrap the resolve operation. Inside the span:

- `tracing::debug!("dns cache hit")` on positive cache hit
- `tracing::debug!("dns negative cache hit")` on negative cache hit  
- `tracing::debug!(addrs = ?addrs, "dns resolved")` on successful resolution
- `tracing::warn!(error = %e, "dns resolution failed")` on failure

### Edge Cases

- **Concurrent misses for the same host:** Two tasks may both read-miss simultaneously, both resolve, and both try to write. This is harmless because the second write simply overwrites the first with an equally fresh entry. For ~10 hosts, adding a per-host resolution mutex is not worth the complexity.
- **Port handling:** The port is included in the `lookup_host` call (because `lookup_host` requires a `host:port` string) and appears in the returned `SocketAddr` values. If the same host is resolved with different ports, the cache returns addresses from whichever port was resolved last. This is acceptable because DNS resolution is port-independent; the caller uses the returned `SocketAddr` for TCP connection, and the port in the `SocketAddr` is what they need. However, if this becomes a concern, the cache key could be changed to `(host, port)`. For the current use case (all HTTPS on port 443), this is not an issue.
- **No background eviction:** With ~10 hosts, stale entries consume negligible memory. Eviction happens lazily when an expired entry is next accessed.

### Module Registration

Verify that `lib.rs` contains `mod dns;` (this should have been added in section-01-setup). The `DnsCache` is **not** re-exported in the public API -- it is an internal module used only by the connection pool and orchestrator within the crate.

---

## Implementation Notes

**Status:** Completed

**Deviations from plan:**
- Used `tracing::Instrument` trait with a `resolve_inner` pattern instead of `entered()` span, because `entered()` returns a non-`Send` type that cannot be held across await points. The behavioral result is identical -- the span wraps all log messages with the `host` field.
- Tests were fleshed out from plan stubs with concrete assertions (plan provided only pseudocode comments).

**Test results:** 7/7 tests passing.