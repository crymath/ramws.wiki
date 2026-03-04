# RAMWS Wiki

`ramws` is a macOS-first tool for per-project workspaces backed by fast storage pools. In v1, managed pools are RAM disks created with `hdiutil ram://...` and formatted via `diskutil`.

This wiki documents the current implementation in this repository.

## Who This Is For

- Developers who want faster edit/build/test loops in disposable workspace copies.
- Teams that need explicit, conflict-aware sync-back to the original project.
- Users who want both managed RAM pools and fixed external-directory pools.

## Core Concepts

- Pool: A named storage root.
  - `managed_ramdisk`: created and detached by `ramws` on macOS.
  - `external_dir`: existing directory managed by the user.
- Workspace: Deterministic per-project directory inside a pool.
- Manifest: Workspace-local state in `.ramws/manifest.json`.
- Registry: Global workspace index under the app state directory.

## Feature Set in v1

- Managed macOS RAM-disk pools (`hdiutil` + `diskutil`, plist parsing).
- External directory pools.
- `orig -> workspace` and `workspace -> orig` sync engine.
- Conflict detection using the last successful sync-in baseline.
- Lifecycle commands (`up`, `shell`, `run`, `sync`, `status`, `destroy`).
- Explicit admin controls for pool create/destroy.

## Start Here

- [Getting Started](Getting-Started)
- [CLI Reference](CLI-Reference)
- [Configuration Reference](Configuration-Reference)
- [Pool Management (macOS)](Pool-Management-macOS)
- [Sync Engine and Conflicts](Sync-Engine-and-Conflicts)
- [State, Manifest, and Locking](State-Manifest-and-Locking)
- [Architecture](Architecture)
- [Testing and E2E](Testing-and-E2E)
- [Benchmarking](Benchmarking)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)

## Quick Example

```sh
# in a repo
ramws init
ramws up
ramws shell
```

`ramws shell` performs `sync in`, starts an interactive shell in the workspace, then evaluates `sync_on_exit` policy (`ask|always|never`) when the shell exits.

## Implementation Snapshot

- Rust edition: `2024`
- Minimum Rust: `1.85`
- Toolchain in repo: `1.93.1`
- Workspace crates:
  - `crates/ramws-core` (library)
  - `crates/ramws` (CLI)
