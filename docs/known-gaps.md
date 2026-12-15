# Known gaps and recommended next steps

Found while extracting this package into its own repository. None of these are
regressions — they were all present before, some of them hidden by the way the
old test suite was structured. Ordered by how much they cost.

## 1. `http://` URLs cannot succeed

`download_images` always negotiates TLS, whatever the URL scheme. The
orchestrator already derives port 80 for `http://`
(`crates/imgdl-core/src/orchestrator.rs`, the `unwrap_or` around line 272), but
that decision never reaches `ConnectionPool::connect`, which unconditionally
wraps the socket in a `TlsConnector`. A plain-HTTP URL fails with
`TLS error: received corrupt message of type InvalidContentType`.

`tests/test_offline_downloads.py::test_http_urls_fail_through_the_public_api`
pins this behaviour, so the day it is fixed the test starts failing and tells
you to delete it.

**Why it matters more than it looks.** It is the reason the Python test suite
had *no successful-download coverage at all*: with no way to point pytest at a
local origin, every offline test could only assert on connection failures
against `http://localhost:1`. `just cov-py` — Rust coverage attributable to the
Python API — was therefore near zero for the entire download path.

**Interim fix, already in place.** `imgdl._imgdl._download_images_plaintext`
exposes the pre-existing `Downloader::new_plain` to Python as an explicitly
test-only entry point, on its own process-global downloader so it cannot
disturb the production one. `tests/test_offline_downloads.py` uses it to
exercise the real orchestrator, pool, retry and output layers offline.

**Proper fix.** Thread a `tls: bool` derived from the URL scheme through
`ConnectionPool::acquire`/`connect` instead of the pool-wide `plain_mode` flag.
The pool key is already `(host, port)` and ports differ between schemes, so
mixed-scheme batches will not collide. Then delete
`_download_images_plaintext` and point the tests at the public API.

## 2. Configuration is first-call-wins, silently

The Tokio runtime and the `Downloader` live in `OnceLock`s. The first call in a
process fixes `runtime_threads`, pool sizing, timeouts, retry policy,
`write_metadata` and `write_summary` for the life of that process. A later call
with different values logs a `tracing::warn!` and is otherwise ignored — and
almost nobody has `tracing` subscribed in a Python process, so the warning goes
nowhere.

This is a defensible trade (rebuilding a thread pool and dropping warm
connections per call would dominate the runtime for the intended workload), but
it is currently invisible. Options, cheapest first:

- Emit a Python `RuntimeWarning` alongside the `tracing` warning, so it shows up
  under `-W error` and in pytest.
- Split the config into per-call settings (naming, metadata, summary, timeouts)
  and downloader-level settings (threads, pool), and honour the per-call ones.
- Expose an explicit `Downloader` object so callers who need two configurations
  can hold two instances.

`tests/test_offline_downloads.py::test_downloader_config_is_first_call_wins`
documents the current behaviour.

## 3. A 404 on a keep-alive connection can poison the rest of the batch

Observed while building the local test server: an HTTP/1.1 response carrying
`Connection: close` (which `http.server`'s `send_error` sends) left the pooled
connection in a state where subsequent requests in the same batch failed. The
test server was changed to send a well-formed 404 instead, which sidesteps it,
but the underlying question — does the pool notice a server-initiated close and
reopen? — is worth a targeted test in `crates/imgdl-core/tests/`.

## 4. Benchmarks go through the plaintext hook, and there are no Rust-level ones

`benches/test_throughput.py` needs an origin it can saturate. Because of gap 1
it cannot use a local HTTP server through the public API, so it runs through the
same plaintext hook. Once gap 1 is fixed this becomes a normal benchmark against
`http://127.0.0.1`.

There are deliberately no criterion micro-benchmarks: the hot functions
(`generate_filename`, `validate_response`, the retry classifier) are all
`pub(crate)`, so a bench target cannot reach them without either making them
public or adding a `bench` feature that re-exports them. Worth doing if a
specific function ever becomes suspect; not worth the compile-time cost of
carrying criterion for a number nobody reads.

## 5. Smaller things

- `crates/imgdl-core` is not published to crates.io. It is set up for it
  (`version` in `[workspace.dependencies]`, no `publish = false`), so if the
  engine is useful standalone, the release workflow needs a `cargo publish`
  step ordered before the wheel jobs.
- `clippy::pedantic` is not enabled. The tree currently produces ~430 pedantic
  warnings, mostly `uninlined_format_args` and `unwrap_used` in tests. Worth
  working through a module at a time; not worth blocking every PR on now.
  `Cargo.toml`'s `[workspace.lints.clippy]` has the one-line change.
- The crates are on edition 2021. Edition 2024 is a mechanical migration
  (`cargo fix --edition`) and would let `resolver = "3"` be implicit.
- `naming_strategy` is a `str` on the Python side. An enum or `Literal[...]` in
  the stub would make typos a type error instead of a runtime one.
