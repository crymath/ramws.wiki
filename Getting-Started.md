# Getting Started

## Prerequisites

- macOS (managed RAM pools are macOS-only in v1).
- Rust toolchain (`1.93.1` used in CI; minimum compatible is `1.85`).
- Standard macOS disk tools available in PATH:
  - `hdiutil`
  - `diskutil`

## Build

```sh
cargo build --release
```

Binary path:

```sh
./target/release/ramws
```

## First-Time Setup in a Project

From your repository root:

```sh
ramws init
```

This writes `.ramws.toml` with defaults.

## Bring Up a Workspace

```sh
ramws up
```

What happens:

1. Resolve active pool name (`--pool` override, else project config pool, else user default).
2. Ensure pool exists.
   - Managed pool: auto-create if missing.
   - External pool: ensure directory exists.
3. Resolve deterministic workspace path from layout template.
4. Create workspace and manifest if needed.
5. Run sync-in (`orig -> workspace`).
6. Print absolute workspace path.

## Workflows

### Interactive shell

```sh
ramws shell
```

Behavior:

1. Equivalent to `up` + `sync in`.
2. Spawns `$SHELL -i` in workspace.
3. Sets env vars:
   - `RAMWS_ACTIVE=1`
   - `RAMWS_ORIG_ROOT=<original project root>`
   - `RAMWS_WS_ROOT=<workspace root>`
   - `RAMWS_POOL=<pool name>`
4. On shell exit, computes `sync out` plan and applies `sync_on_exit` policy.

If `sync_on_exit=ask` and stdin is non-interactive, command fails intentionally.

### One command run

```sh
ramws run -- cmake --build build --parallel
```

Same lifecycle as `shell`, but runs one command instead of interactive shell.

## Explicit Sync

```sh
ramws sync in
ramws sync out
```

- `sync in`: original -> workspace and updates baseline snapshot in manifest.
- `sync out`: workspace -> original with conflict detection against baseline.

## Cleanup

```sh
# remove this project workspace
ramws destroy

# remove all workspaces in pool and detach managed pool
ramws destroy --all
```

## Example: C++ Project Loop

```sh
ramws init
ramws up
ramws run -- cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
ramws run -- cmake --build build --parallel
ramws status
```
