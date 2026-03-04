# Architecture

## Workspace Structure

```text
ramws/
  crates/
    ramws-core/
    ramws/
```

## `ramws-core` Responsibilities

- Config schema and file I/O.
- Pool models and pool manager.
- macOS managed RAM-disk backend.
- Workspace path resolution and manifest/registry persistence.
- Sync engine (scan/plan/apply/conflict).
- Utilities (command execution, locking, filesystem helpers, time).

## `ramws` Responsibilities

- CLI parsing (`clap`).
- Command orchestration.
- Logging initialization.
- Interactive prompt behavior for `sync_on_exit=ask`.
- Human-oriented command output.

## End-to-End Flow

### `up`

1. Load runtime context (paths, user config, project config).
2. Resolve pool name.
3. Ensure pool exists.
4. Resolve workspace path.
5. Ensure manifest and workspace registry entry.
6. Run sync-in.

### `shell`

1. Perform `up` logic + sync-in.
2. Spawn interactive shell in workspace with env variables.
3. Compute sync-out plan on exit.
4. Apply policy (`ask|always|never`).

### `run`

Same as `shell`, but execute explicit command.

## Safety Model

- No parsing of human-readable `hdiutil` output where plist is available.
- Managed pool device must pass virtual-disk checks before use.
- Pool operations are lock-serialized.
- Conflict policies are explicit and configurable.

## Non-Goals (v1)

- Non-macOS managed pool support.
- Continuous filesystem watching.
- Full rsync parity (ACL/xattr/sparse behavior).
- Automatic three-way merge conflict resolution.
