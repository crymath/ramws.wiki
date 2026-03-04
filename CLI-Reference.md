# CLI Reference

## Command Surface

```text
ramws init [--force]
ramws up [--pool NAME]
ramws shell [--pool NAME]
ramws run [--pool NAME] -- <cmd...>
ramws sync in [--pool NAME]
ramws sync out [--pool NAME]
ramws status [--pool NAME]
ramws destroy [--pool NAME] [--all]
ramws admin pool create [--pool NAME]
ramws admin pool destroy [--pool NAME] [--force]
```

## `ramws init`

Creates `.ramws.toml` in discovered project root.

- Refuses to overwrite without `--force`.
- Root discovery walks upward until `.ramws.toml` or `.git` is found.

Example:

```sh
ramws init --force
```

## `ramws up`

Ensures pool and workspace are ready, performs sync-in, prints workspace path.

Output behavior:

- stderr: sync summary (`+created ~updated -deleted`)
- stdout: workspace absolute path

## `ramws shell`

Lifecycle wrapper for interactive shell:

1. `up`
2. spawn `$SHELL -i` in workspace
3. apply sync-on-exit policy

Exit code:

- returns shell exit code, unless command-level error happens before return.

`sync_on_exit` behavior:

- `ask`: prompt `Sync back? [y/N] ...`
- `always`: apply sync-out automatically
- `never`: do not sync-out; print reminder

## `ramws run -- <cmd...>`

Same lifecycle as `shell`, but executes provided command.

Example:

```sh
ramws run -- cargo test
```

## `ramws sync in|out`

- `in`: sync original project to workspace and refresh baseline snapshot.
- `out`: sync workspace back to original with conflict detection.

Output format:

```text
sync In: +N ~N -N
sync Out: +N ~N -N[, skipped_conflicts=N]
```

## `ramws status`

Shows:

- pool name
- pool kind and root/mount info
- resolved workspace path
- manifest path and workspace id
- last sync in/out timestamps (human-readable + epoch)
- approximate workspace size (`workspace_bytes_approx`)

Timestamp formatting:

- Uses local `date -r <epoch> "+%Y-%m-%d %H:%M:%S %Z"` when available.
- Falls back to `epoch=<seconds>` if formatting fails.

## `ramws destroy`

Without `--all`:

- removes workspace for current project in selected pool.
- removes corresponding workspace registry record.

With `--all`:

- removes all known workspaces in selected pool (from registry).
- if pool is `managed_ramdisk`, also detaches the pool.

## `ramws admin pool create`

Explicitly creates (or ensures) selected pool.

- Works with managed and external pools.
- Prints pool root, and for managed pool prints device + mountpoint.

## `ramws admin pool destroy`

Explicitly destroys selected managed pool.

- For `external_dir`, this returns an error (unsupported by design).
- `--force` allows force-detach fallback on `hdiutil detach` failure.

## Pool Selection Priority

When `--pool` is optional, active pool name resolves in this order:

1. CLI `--pool`
2. project config `[workspace].pool`
3. user config `[defaults].pool` (only if project pool string is empty)
