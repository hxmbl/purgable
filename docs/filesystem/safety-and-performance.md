# Why the walker and removal work this way

The named root may be a symlink because the user explicitly chose it. Descendants are different: the walker uses types read from the parent listing and queues only real directories. During traversal, ordinary entries are unlinked relative to an open directory descriptor; if a descendant directory cannot be opened as expected, the walk reports the error instead of retrying by full path. The batch that overwrites regular files and the deepest-first directory removal pass are separate from that descriptor-relative loop. The tests in [`shred.rs`](../../src/shred.rs) and [`dirfd.rs`](../../src/dirfd.rs) exercise the distinction between acting on a link and acting on its target.

The `PURGABLE` file records why a directory was marked. Clearing or shredding contents keeps the marker so the directory remains known. The `d` and `x` review actions remove the directory itself and therefore remove its marker too. Test the final filesystem state, not merely a success message.

## Traversal and throughput

`parallel::walk` passes the directory and its listing to a callback. Bulk operations use `parallel::for_each_chunk`. Because traversal is concurrent, collect and sort results before printing. Policy scans first collect structural matches, then measure them in one pass; if a candidate misses the minimum size, scan it again for nested matches. Skipping that last step changes what the user sees.

Read-only scans distribute traversal work across cores. Destructive review works on one selected directory at a time, so shredding gains throughput by batching file work inside that directory rather than by changing traversal order. On macOS APFS, earlier measurements found ordinary unlink largely limited by journal work, while per-file `fdatasync` benefited from concurrency. See [the benchmark guide](../../BENCHMARKS.md) for fixture generation and sample validation; it rejects destructive runs whose final on-disk counts are wrong. Use `PURGABLE_JOBS` (clamped to 1 through 64) to compare worker counts, or `cargo test benchmark_walk_load_balance -- --ignored` for the synthetic walk harness.
