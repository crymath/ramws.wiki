# Pool Management (macOS)

## Managed RAM Pool Lifecycle

Managed pools use macOS disk-image tooling:

1. `hdiutil attach -nomount -plist ram://<sectors>`
2. `diskutil eraseVolume <filesystem> <volume_name> <device>`
3. optional `nobrowse` remount flow
4. state persisted under app state directory

All parsing is plist-based for command outputs that support plist.

## Create Flow (implemented)

Input: `ManagedRamdiskPoolConfig`

1. Compute bytes from `size_gib` and convert to sectors using `ceil(bytes / 512)`.
2. Run `hdiutil attach -nomount -plist ram://<sectors>` (+ extra args).
3. Parse `system-entities[].dev-entry` and accept first match for `/dev/diskN`.
4. Validate device format (`/dev/disk` + digits only).
5. Run `diskutil eraseVolume ...` on that device.
6. Query `diskutil info -plist /Volumes/<volume_name>` and read:
   - `MountPoint`
   - `DeviceIdentifier` (stored as mounted slice/device)
7. Query `diskutil info -plist <device>` and validate:
   - `VirtualOrPhysical == "Virtual"`
   - `BusProtocol == "Disk Image"`
8. If `nobrowse=true`:
   - `diskutil unmount <mountpoint>`
   - `diskutil mount nobrowse <mounted_device>`
   - re-query mountpoint
9. Persist managed pool state `<state>/pools/<pool>.toml`.

## Destroy Flow (implemented)

1. Acquire pool lock file `<state>/locks/pool-<name>.lock`.
2. Attempt `diskutil unmount <mountpoint>`.
3. If that fails, fallback to `diskutil unmountDisk <device>`.
4. Run `hdiutil detach <device>`.
5. If detach fails and `--force` set, retry with `hdiutil detach <device> -force`.
6. Delete persisted pool state file.

## External Pool Behavior

For `external_dir` pools:

- `ensure/create`: `create_dir_all(path)`
- `destroy`: intentionally rejected by admin destroy command

## Idempotency

Managed `ensure_pool` and `create_pool` both return existing mounted state when valid state exists and mountpoint path still exists.

## State Paths

On this macOS implementation, state currently resolves under:

```text
~/Library/Application Support/dev.ramws.ramws/
```

Subdirectories:

- `pools/`
- `workspaces/`
- `locks/`

## Capacity and Failure Behavior

- Pool capacity is fixed by `size_gib` at creation.
- If workspace writes exceed pool filesystem capacity, file operations fail with no-space errors from OS/filesystem.
- If total memory pressure is high, macOS may compress/swap memory; RAM disks are not a guarantee of speedup under pressure.
