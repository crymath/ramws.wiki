# Troubleshooting and FAQ

## `sync_on_exit=ask` fails in CI/non-interactive shells

Expected. `ask` requires interactive stdin. Use one of:

- set `[lifecycle].sync_on_exit = "always"`
- set `[lifecycle].sync_on_exit = "never"`
- run explicit `ramws sync out`

## `status` timestamps looked like raw epoch before

Current implementation prints local human-readable time and keeps epoch in parentheses when date formatting succeeds.

Example:

```text
last_sync_in_at: 2026-03-04 12:44:45 PST (epoch=1772617885)
```

Fallback remains `epoch=<n>` if date formatting command fails.

## Why no performance improvement?

Common reasons:

- workload is CPU-bound
- internal SSD already performs well for this build pattern
- RAMWS startup/sync overhead outweighs gains for short builds

Use the benchmark script to isolate build-only vs `up+build` impact.

## How to make a benchmark more disk-bound

Try workloads with high I/O pressure:

- low parallelism (`--jobs` smaller) to reduce CPU saturation
- clean rebuilds with many translation units/object writes
- link-heavy or object-copy-heavy targets
- larger source trees and full clean builds

## Where is `config.toml`?

For this macOS implementation, typically:

```text
~/Library/Application Support/dev.ramws.ramws/config.toml
```

## How is pool size managed?

- Managed pool size is configured per pool via `size_gib`.
- Capacity is fixed at pool creation.
- If workspace exceeds pool capacity, filesystem writes fail with no-space errors.
- If total machine memory pressure is high, macOS can compress/swap, which may reduce performance.

## `admin pool destroy` fails on external pool

Expected by design. `admin pool destroy` is currently only for `managed_ramdisk` pools.

## Conflicts during `sync out`

If conflict policy is `abort`, command exits with conflict list summary.

Options:

- set `conflict_policy = "prefer_workspace"` to overwrite originals
- set `conflict_policy = "prefer_original"` to skip conflicting paths
- resolve manually and rerun
