# State, Manifest, and Locking

## Workspace Local Manifest

Path:

```text
<workspace>/.ramws/manifest.json
```

Current schema:

- `project_root: String`
- `pool_name: String`
- `workspace_id: String` (UUID v4)
- `created_at: u64` (unix epoch seconds)
- `config_hash: Option<String>`
- `last_sync_in: Option<Snapshot>`
- `last_sync_in_at: Option<u64>`
- `last_sync_out_at: Option<u64>`

`last_sync_in` is the baseline used for sync-out conflict detection.

## Global Workspace Registry

Path:

```text
<state_dir>/workspaces/<workspace_id>.json
```

Each record tracks:

- workspace id
- project root
- pool name
- workspace root
- manifest path
- created timestamp
- last sync timestamps

Used by `destroy` and `destroy --all` for cleanup.

## Managed Pool State

Path:

```text
<state_dir>/pools/<pool_name>.toml
```

Contains:

- `pool_name`
- `device` (`/dev/diskN`)
- `volume_name`
- `mountpoint`
- `mounted_device` (device identifier used for mount/unmount)
- `created_at`

## Lock Files

Path:

```text
<state_dir>/locks/pool-<pool_name>.lock
```

Implementation uses `fd_lock::RwLock` write lock to serialize create/destroy operations per pool.

## Path Roots on macOS

With `ProjectDirs::from("dev", "ramws", "ramws")`, current runtime paths are under:

```text
~/Library/Application Support/dev.ramws.ramws/
```

Examples:

- user config: `.../config.toml`
- pools state: `.../pools/*.toml`
- workspace records: `.../workspaces/*.json`
- locks: `.../locks/*.lock`

## Workspace Path Resolution

Workspace path inside pool root is rendered from `layout` tokens:

- `${user}` from `$USER` (sanitized)
- `${project}` from canonical project folder name (sanitized)
- `${hash}` from stable hash of canonical project path

Collision handling:

- If target path already has manifest for a different project root, resolver appends `-<hash8>` suffix.
