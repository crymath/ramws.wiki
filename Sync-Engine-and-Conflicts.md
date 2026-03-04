# Sync Engine and Conflicts

## Scope

The sync engine is pure Rust and supports two directions:

- sync-in: original -> workspace
- sync-out: workspace -> original

## Scanner

Implemented by `scan_snapshot(root, ScanOptions)`.

Behavior:

- Uses `ignore::WalkBuilder`.
- `respect_gitignore=true` (default) keeps ignore rules enabled.
- `follow_symlinks` controls walker link-following.
- Applies glob excludes from config plus implicit `.ramws/**` exclusion.
- Uses `symlink_metadata` to distinguish files/dirs/symlinks without following symlinks.
- Skips special files (sockets/fifos/devices) with warnings.

Snapshot record format:

- `EntryType`: `file|dir|symlink`
- `FileMeta`: `size`, `mtime_secs`, `mtime_nanos`, `mode`, optional `blake3`
- `link_target` for symlinks

## Planner

Implemented by `plan_sync(src, dst, PlanOptions)`.

Rules:

1. Source path missing in destination -> `create`.
2. Type mismatch -> `update` (applier will replace as needed).
3. File metadata differs (`size`, `mtime`, `mode`) -> `update`.
4. If `hash_mode=blake3`, hash mismatch also triggers update.
5. Symlink target mismatch -> `update`.
6. Directory metadata mismatch -> `update`.
7. If `delete_extra=true`, destination-only paths are deleted.

Delete ordering is deepest-path-first to avoid parent-before-child deletion issues.

## Applier

Implemented by `apply_plan(src_root, dst_root, plan, ApplyOptions)`.

Behavior by entry type:

- Directory:
  - `create_dir_all`
  - best-effort set permissions
- File:
  - ensure parent exists
  - copy to temp file in same destination directory
  - set mode
  - atomic persist/rename to final path
  - optionally set mtime with `filetime`
- Symlink:
  - ensure parent exists
  - create symlink with same link target string

Replacement behavior:

- If destination exists but wrong type, it is removed first.

## Conflict Detection (`sync out`)

Baseline: `manifest.last_sync_in` (snapshot captured after successful sync-in).

Conflict condition for a path in create/update set:

1. original changed since baseline, and
2. workspace changed since baseline, and
3. original current entry != workspace current entry

Then conflict is recorded.

Policies:

- `abort`: fail sync-out if any conflicts.
- `prefer_workspace`: apply updates despite conflicts.
- `prefer_original`: skip conflicting create/update actions and continue.

When `prefer_original` skips conflicts, command output includes `skipped_conflicts=<n>`.

## Notes on `delete_extra`

`delete_extra` affects both directions because planner is generic. Keep this in mind when enabling it for sync-out.
