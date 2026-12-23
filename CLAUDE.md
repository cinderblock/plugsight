# PlugSight — Development Guide

> Formerly "Device Manager++" (now the tagline). Published as **PlugSight**.

## Architecture

**Tauri v2** desktop app: Rust backend + SolidJS frontend.

- **Backend** (`src-tauri/src/`): Rust code using Win32 SetupAPI and WinRT DeviceWatcher for device enumeration and real-time PnP notifications.
- **Frontend** (`src/`): SolidJS + TypeScript + Tailwind CSS v4. Receives device events from the backend and renders an animated, grouped device tree.

## Key Design Decisions

- **WinRT DeviceWatcher** provides incremental Added/Removed/Updated events — never a full list refresh. This is the core innovation over the official Windows Device Manager.
- **Ghost entries**: Removed devices stay visible (faded) for 30 seconds by default so the user can see what disappeared. The toolbar selector ranges from Off (`GHOST_TIMEOUT_OFF`, -1: no ghosts) to Never (`GHOST_TIMEOUT_INDEFINITE`, 0).
- **Status badges** are 28px inline elements (not tiny 8px icon overlays like the official Windows Device Manager).
- **SolidJS** was chosen over React for fine-grained reactivity: when one device changes, only that one DOM node updates.

## Commands

```bash
# Development (starts Vite dev server + Rust backend with hot reload)
cargo tauri dev

# Production build (produces NSIS + MSI installers and portable EXE)
cargo tauri build

# Check Rust code only
cd src-tauri && cargo check

# Build frontend only
bun run build

# Frontend typecheck + unit tests (pure transforms in src/lib/*.test.ts)
bun run typecheck
bun run test

# Bump version across all config files (package.json, Cargo.toml, tauri.conf.json)
bun run version:bump patch          # or: minor, major, prerelease rc, 1.0.0
bun run version:bump patch --tag    # also commits "Release vX.Y.Z" and tags that commit (then push both)
bun run version:bump minor --dry-run  # preview without writing
```

The file map is [docs/architecture.md](docs/architecture.md). Keep it there: a new
or moved file gets its line in that file, not here.

## Conventions

- **Bun** for JS package management (not npm). `bun.lock` is committed and CI installs with `--frozen-lockfile`.
- **Tauri JS packages are pinned with `~`** to the same major.minor as their Rust crates (`@tauri-apps/plugin-updater` ↔ `tauri-plugin-updater`, etc.). `cargo tauri build` refuses mismatched minors, so bump each JS package and its crate together.
- Frontend: TypeScript strict mode, Prettier formatting
- Hover details use `src/components/HoverCard.tsx`, not `title=`
- Backend: Rust 2024 edition, `cargo fmt` + `cargo clippy`
- Path alias: `~/` maps to `src/` in TypeScript imports
- **Version** is stored in three places (`package.json`, `src-tauri/Cargo.toml`, `src-tauri/tauri.conf.json`) — always use `bun run version:bump` to update them together
- **Updater signing key**: public key is in `src-tauri/keys/updater.key.pub`; private key is gitignored and stored as `TAURI_SIGNING_PRIVATE_KEY` GitHub secret
