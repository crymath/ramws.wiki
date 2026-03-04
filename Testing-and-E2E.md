# Testing and E2E

## Test Layers

### Core unit tests

Covers:

- config defaults and project root discovery
- workspace path rendering and collision handling
- sync planning, apply behavior, and conflict detection
- plist parse behavior for managed pool attach output

### CLI integration tests

Current integration tests cover `init` behavior:

- creates `.ramws.toml`
- refuses overwrite without `--force`

## Managed Pool E2E Test

Location: managed backend test module.

Characteristics:

- `#[ignore]` by default.
- Guarded by `RAMWS_E2E=1`.
- Creates a real RAM disk pool and destroys it.

Run explicitly:

```sh
RAMWS_E2E=1 cargo test -p ramws-core managed_pool_e2e_when_explicitly_enabled -- --ignored --nocapture
```

## Full Test Commands

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

## CI

Current GitHub Actions workflow runs on `macos-latest` and executes:

1. format check
2. clippy with warnings denied
3. workspace tests

Toolchain in CI workflow: Rust `1.93.1`.
