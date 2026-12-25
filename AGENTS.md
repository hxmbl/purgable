# Working on purgable

Keep discovery separate from removal. The destructive review path lives in `src/shred.rs`. Keep the walk's unlink calls relative to the inspected directory descriptor, and preserve the link checks on deferred work. Never descend through a symlinked subdirectory. Use disposable fixtures, never a real cleanup target. See [docs/MAP.md](docs/MAP.md) for code and the safety rationale.

## Verify

Use stable Rust. For a small marker or removal change, start with `cargo test marker::tests` or `cargo test shred::tests` and `cargo fmt --check`. For behavior changes run `cargo fmt --check`, `cargo clippy -- -D warnings` and `cargo test`; for filesystem changes also run `cargo test --release --locked`, as in the [platform matrix](.github/workflows/ci.yml). Benchmark only if changing traversal, sizing or destructive throughput; use the generated fixtures in [BENCHMARKS.md](BENCHMARKS.md).

Be professionally curious: understand why the code is this way before changing it.
