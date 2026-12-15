# Benchmarks

`just bench` builds a release extension and runs `test_throughput.py` against a
local server through the Python API. That is the number this library is judged
on, and it is deliberately the only benchmark layer: everything expensive
happens below the binding, so a micro-benchmark of a single Rust function would
mostly measure criterion.

`just bench-compare` saves the run and fails if the mean regresses by more than
10% against the previous save — useful in a `git bisect` or before a release.

## Rules

- **Build release first.** `just bench` does it for you. A debug extension is
  20-50x slower and every number from it is noise.
- **Benchmark against the local server**, not a public host, unless you are
  specifically measuring TLS or DNS. Public origins add variance that swamps the
  effect you are looking for.
- **Report before and after**, on the same machine, in the PR.

## Why this goes through `_download_images_plaintext`

The production transport always negotiates TLS, so it cannot talk to a local
HTTP origin — see `docs/known-gaps.md`. Everything being measured here
(orchestration, concurrency caps, pooling, buffer handling, disk writes) is the
same code path; only the TLS layer is bypassed. When that gap closes, switch the
benchmark to `imgdl.download_images` and delete this section.
