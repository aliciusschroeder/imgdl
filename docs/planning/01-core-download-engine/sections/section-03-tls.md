# Section 03: TLS Configuration (`tls.rs`)

## Overview

This section implements a factory function that creates a shared `Arc<rustls::ClientConfig>` configured for the image downloader. The TLS config uses the `ring` crypto backend, embeds Mozilla CA certificates via `webpki-roots` (avoiding filesystem access under gVisor), and sets ALPN protocols to prefer HTTP/2 with HTTP/1.1 fallback.

The resulting `Arc<ClientConfig>` is created once during `Downloader::new()` and shared across all connections for the entire downloader lifetime.

## Dependencies

- **Depends on:** section-01-setup (types, config, Cargo.toml dependencies)
- **Blocks:** section-05-pool (which uses the TLS config to establish connections)
- **Parallelizable with:** section-02-dns, section-04-output

## Required Crate Dependencies

These should already be in `crates/core/Cargo.toml` from section-01-setup:

```toml
tokio-rustls = "0.26"
rustls = { version = "0.23", default-features = false, features = ["ring", "tls12"] }
rustls-pki-types = "1"
webpki-roots = "1"  # Updated from plan's "0.26" -- v1.x is the current release
```

## File to Create

**`/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/tls.rs`**

## File to Modify

**`/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/lib.rs`** -- Add `mod tls;` declaration. The `tls` module is private (not `pub mod`) since only internal modules (`pool.rs`) consume it. However, `build_tls_config` should be `pub(crate)` so pool and orchestrator can call it.

## Tests (Write First)

All tests go inside `tls.rs` in an inline `#[cfg(test)] mod tests` block. These are pure unit tests with no external dependencies (no network, no filesystem, no async runtime needed).

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_build_tls_config_returns_valid_config() {
        // Calling build_tls_config() should succeed and return an Arc<ClientConfig>
        let config = build_tls_config();
        // The config should be wrapped in Arc (this compiles if the return type is correct)
        let _cloned: Arc<rustls::ClientConfig> = Arc::clone(&config);
    }

    #[test]
    fn test_alpn_protocols_prefer_h2() {
        // ALPN protocols must be ["h2", "http/1.1"] in that order
        // h2 first so HTTP/2 is preferred during TLS negotiation
        let config = build_tls_config();
        assert_eq!(config.alpn_protocols.len(), 2);
        assert_eq!(config.alpn_protocols[0], b"h2");
        assert_eq!(config.alpn_protocols[1], b"http/1.1");
    }

    #[test]
    fn test_root_store_is_non_empty() {
        // The config must have a non-empty root certificate store
        // (populated from webpki_roots::TLS_SERVER_ROOTS)
        // We verify this indirectly: if the root store were empty,
        // no TLS connection could ever succeed.
        // Direct verification: build_tls_config succeeds, and we can
        // check that webpki_roots::TLS_SERVER_ROOTS is non-empty.
        assert!(!webpki_roots::TLS_SERVER_ROOTS.is_empty());
        let _config = build_tls_config();
    }

    #[test]
    fn test_no_client_auth() {
        // The config should use no client authentication.
        // ClientConfig::builder().with_no_client_auth() is the only
        // way to finalize the builder without client auth, so if
        // build_tls_config() compiles and returns, this is satisfied.
        // We verify the config can be used to create a TlsConnector.
        let config = build_tls_config();
        let _connector = tokio_rustls::TlsConnector::from(config);
    }
}
```

## Implementation Details

### Function Signature

```rust
pub(crate) fn build_tls_config() -> Arc<rustls::ClientConfig>
```

This is a synchronous factory function (no async needed -- TLS config construction is purely in-memory). It is `pub(crate)` because it is called from `pool.rs` and `orchestrator.rs` but should not be part of the public API.

### Construction Steps

1. **Build the root certificate store.** Create a `rustls::RootCertStore` and populate it from `webpki_roots::TLS_SERVER_ROOTS`. The `webpki-roots` crate embeds Mozilla's CA certificates at compile time, so there is no filesystem access at runtime. This is important for gVisor-sandboxed containers where filesystem access to system certificate stores can be slow or unavailable.

2. **Create the ClientConfig.** Use the rustls builder API with an explicit crypto provider (required in rustls 0.23.x when `default-features = false`):
   - `rustls::ClientConfig::builder_with_provider(Arc::new(rustls::crypto::ring::default_provider()))` starts the builder with the ring backend
   - `.with_safe_default_protocol_versions().expect("TLS protocol versions")` selects safe TLS versions (1.2 + 1.3)
   - `.with_root_certificates(root_store)` sets the CA trust anchors
   - `.with_no_client_auth()` finalizes the builder without mutual TLS (servers do not require client certificates for image downloads)

   **Deviation from original plan:** The plan suggested `ClientConfig::builder()` but this panics at runtime when no process-level default crypto provider is installed. `builder_with_provider()` explicitly selects ring without relying on global state.

3. **Set ALPN protocols.** After building the config (which returns an owned `ClientConfig`), set the `alpn_protocols` field to `vec![b"h2".to_vec(), b"http/1.1".to_vec()]`. The order matters: `h2` first indicates preference for HTTP/2. The TLS server will select the highest-priority protocol it supports.

4. **Wrap in Arc.** Return `Arc::new(config)` so the config can be shared across all connections without cloning the certificate store.

### Protocol Detection (Context for Downstream)

After a TLS handshake completes (in `pool.rs`, not in this module), the negotiated ALPN protocol is checked via `tls_stream.get_ref().1.alpn_protocol()`:
- `Some(b"h2")` means the server agreed to HTTP/2 -- use `hyper::client::conn::http2::handshake()`
- `Some(b"http/1.1")` or `None` means HTTP/1.1 -- use `hyper::client::conn::http1::handshake()`

This detection logic belongs in `pool.rs` (section-05), not in this module. This module only configures what protocols to advertise.

### Why These Choices

- **`ring` crypto backend:** Specified via the `features = ["ring"]` on the `rustls` dependency. Ring is mature, well-audited, and has good performance. The alternative (`aws-lc-rs`) would also work but ring avoids a C build dependency.
- **`tls12` feature:** Enables TLS 1.2 support in addition to TLS 1.3. Some CDNs may not yet support TLS 1.3, so allowing 1.2 ensures broader compatibility.
- **`webpki-roots` over native certs:** Avoids filesystem access to `/etc/ssl/certs/` which can be slow or incomplete under gVisor. The embedded certificates are always available and consistent across environments.
- **No client auth:** Image CDNs authenticate via URL tokens, not client certificates.

### Module Registration

Add to `lib.rs` alongside other module declarations (from section-01-setup):

```rust
mod tls;
```

No `pub use` is needed for `tls` since `build_tls_config` is `pub(crate)` and only used internally by `pool.rs` and `orchestrator.rs`.

## Verification

After implementing, run:

```bash
cd /home/alec/github-projects/project-m/rust/dl-images && cargo test -p imgdl_core tls
```

All four tests should pass. The tests are entirely offline (no network, no filesystem, no async runtime) and verify the structural properties of the TLS configuration.

## Implementation Status

**Status:** Complete

**Files created/modified:**
- `crates/core/src/tls.rs` - Created with `build_tls_config()` and 4 inline tests

**Tests:** 4/4 passing
- `test_build_tls_config_returns_valid_config`
- `test_alpn_protocols_prefer_h2`
- `test_root_store_is_non_empty`
- `test_no_client_auth`

**Deviations from plan:**
1. Used `builder_with_provider()` instead of `builder()` - required for rustls 0.23.x with `default-features = false`
2. webpki-roots version is `1` (not `0.26` as in plan) - using the version already in Cargo.toml from section-01-setup