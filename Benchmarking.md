# Benchmarking

## Benchmark Tool

Script:

```text
scripts/benchmark_cpp_vs_ramws.sh
```

Purpose:

- Compare clean native C++ build vs clean build in RAMWS workspace.
- Default project: DuckDB (`https://github.com/duckdb/duckdb.git`).

## What It Measures

1. Native build wall time.
2. `ramws up` wall time (pool create/mount + sync-in).
3. RAMWS workspace build wall time.
4. Derived speedups:
   - `native / ramws_build`
   - `native / (ramws_up + ramws_build)`

## Default Benchmark Flow

1. Clone source cache (DuckDB by default).
2. Create clean native copy and clean RAMWS copy from `git archive`.
3. Initialize isolated RAMWS home/config in benchmark directory.
4. Override user config pool volume name and pool size.
5. Run native configure+build.
6. Run `ramws up` in RAMWS copy.
7. Build same target in workspace.
8. Emit logs and `result.json`.
9. Cleanup pool/workspace on exit.

## Usage

```sh
cargo build --release
scripts/benchmark_cpp_vs_ramws.sh
```

Common options:

```sh
scripts/benchmark_cpp_vs_ramws.sh --jobs 8
scripts/benchmark_cpp_vs_ramws.sh --pool-size-gib 6
scripts/benchmark_cpp_vs_ramws.sh --ref <tag-or-commit>
scripts/benchmark_cpp_vs_ramws.sh --work-dir /tmp/ramws-bench
scripts/benchmark_cpp_vs_ramws.sh --cleanup
```

## Result Artifact

`result.json` includes:

- project metadata (`repo_url`, `ref`, commit, target)
- environment (`generator`, jobs, pool name, pool size)
- timings (`native_build_seconds`, `ramws_up_seconds`, `ramws_build_seconds`, `ramws_total_seconds`)
- speedup ratios
- artifact log paths

## Interpreting Results

No speedup is possible in some cases, especially when:

- Build is CPU-bound, not disk-bound.
- Native storage is already very fast for this workload.
- RAM pressure or thermal throttling reduces CPU clocks.
- `ramws up` overhead dominates short builds.

For fair comparisons, run multiple times and compare medians.
