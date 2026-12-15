# Migrating off the in-monorepo imgdl

## What changed for consumers

**Nothing in the public API.** `import imgdl`, `imgdl.download_images`,
`imgdl.Config` and `imgdl.DownloadResult` are unchanged, with the same fields
and the same semantics.

Two additions: `imgdl.__version__`, and an `imgdl` console script.

## What changed for the parent repo

The monorepo depended on imgdl through a uv workspace member at
`rust/dl-images/release/imgdl`, whose contents were produced by unzipping a
wheel into git — `.so` and `.pyd` included — via `make release`. That member no
longer exists.

Replace it with a normal dependency.

**Option A — build from git** (needs a Rust toolchain wherever it installs):

```toml
# pyproject.toml
[project]
dependencies = ["imgdl"]

[tool.uv.sources]
imgdl = { git = "https://github.com/aliciusschroeder/imgdl", tag = "v0.2.0" }
```

**Option B — prebuilt wheel, no Rust toolchain** (right for Modal images and
anywhere the build cost is not worth paying):

```toml
[project]
dependencies = ["imgdl==0.2.0"]
```

resolved from PyPI, or pinned directly at a Release asset:

```toml
[tool.uv.sources]
imgdl = { url = "https://github.com/aliciusschroeder/imgdl/releases/download/v0.2.0/imgdl-0.2.0-cp310-abi3-manylinux_2_34_x86_64.whl" }
```

Then delete from the monorepo:

- `rust/dl-images/` in its entirety
- `rust/dl-images/release/imgdl` from `[tool.uv.workspace] members` and
  `[tool.uv.sources]`
- `scripts/check_imgdl_version.py` and the CI step that ran it
- the `imgdl_rust` / `imgdl_python` path filters and the `rust-tests` and
  `imgdl-integration-tests` jobs in `.github/workflows/ci.yml`
- `rust/dl-images/crates/python/tests` from `[tool.pytest.ini_options] testpaths`
- `rust/dl-images/release/imgdl/**` from the ruff `exclude` list

`IMGDL_VERSION` in `modal/dl-images/src/modal_dl_images/constants.py` should
become a read of `imgdl.__version__`, or be dropped — it existed to keep the
vendored copy in sync with the crate, and there is no vendored copy any more.

## What changed for developers

| Before | Now |
| --- | --- |
| `make setup-python && make test-python` | `just` then `just test` |
| `uv tool install maturin` (global) | dev dependency in `[dependency-groups]` |
| `LD_LIBRARY_PATH=...` before cargo | nothing — `crates/imgdl-py/build.rs` bakes an rpath |
| hardcoded `/home/alec/...` in `.vscode/settings.json` | no machine-specific paths anywhere |
| version in 6 files + a checker script | `[workspace.package] version`, `just bump` |
| `make release` unzips a wheel into git | `just wheel`, artifacts stay artifacts |
| `uv.lock` gitignored | both lockfiles committed |
| stubs regenerated ad hoc, gitignored | committed, drift-checked in CI |
| `imgdl.abi3.so` is the module | `imgdl._imgdl` behind an explicit `__init__.py` |
| crates `imgdl_core`, `imgdl_python` | `imgdl-core`, `imgdl-py` |

## Why the vendored `release/` directory had to go

It solved a real problem — a uv workspace cannot depend on a maturin project
that has not been built yet — but the cost compounded:

- Binary `.so` and `.pyd` files in git history, growing every release.
- The committed binaries were built on one developer's machine, for one
  platform pair, and nothing verified they matched the source.
- `make release` had to run before the workspace could even resolve, so a clean
  clone could not `uv sync`.
- Version drift across six files, papered over by a CI check that could only
  report the drift, not prevent it.

A standalone repo publishing real wheels removes the reason for it to exist.
