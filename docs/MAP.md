# Where everything lives

purgable is a single Rust CLI. Use stable Rust, then run `cargo build --locked` at the root for a local binary. `cargo build --release --locked` puts the optimized binary in `target/release/purgable` for benchmark work.

| Area | First stop |
| --- | --- |
| CLI, policy and review | [`src/cli.rs`](../src/cli.rs) dispatches commands, [`config.rs`](../src/config.rs) loads policy, and [`purge.rs`](../src/purge.rs) runs interactive review. Actions and presentation are in [`action.rs`](../src/action.rs), [`prompt.rs`](../src/prompt.rs) and [`style.rs`](../src/style.rs). |
| Marking and discovery | [`marker.rs`](../src/marker.rs) owns the marker format; [`mark.rs`](../src/mark.rs) writes and lists markers; [`discovery.rs`](../src/discovery.rs), [`parallel.rs`](../src/parallel.rs) and [`size.rs`](../src/size.rs) find and measure candidates. |
| Filesystem mutations | [`src/dirfd.rs`](../src/dirfd.rs) and [`shred.rs`](../src/shred.rs) enforce removal boundaries. Read [why the walker and removal work this way](filesystem/safety-and-performance.md) first. |

Tests are beside the code in each module, with shared fixtures in [`test_support.rs`](../src/test_support.rs). CI runs a Linux lint and test gate and a release-mode matrix on Linux and macOS. Its rows install different Rust targets, but the test command does not pass `--target`; a green run does not by itself prove native test execution on both Mac architectures. [The benchmark guide](../BENCHMARKS.md) and the manual [benchmark workflow](../.github/workflows/benchmark.yml) are separate from CI. For release changes, check both the package version in `Cargo.toml` and the displayed `VERSION` in `src/cli.rs`; the [tag workflow](../.github/workflows/release.yml) handles artifacts and the Homebrew formula.
