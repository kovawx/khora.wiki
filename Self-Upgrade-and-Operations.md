# Self-Upgrade & Operations

[English](Self-Upgrade-and-Operations) | [简体中文](Self-Upgrade-and-Operations-zh-CN)

Khora manages multi-machine agent fleets (Windows, macOS, Linux) with zero-restart hot configuration and safe, rollback-protected self-upgrades.

---

## 1. Zero-Restart Cloud Hot-Config

Every connected `khora-adapter` reports its `adapter_version`, `target_triple`, `host_name`, optional `source_repo_dir`, and dynamically discovered active/available models (zero hardcoded model lists) on connect via `POST /v1/nodes/{id}/runtime-info`.

Key adapter runtime knobs:
- `KHORA_MAX_BG_WORKERS`: Max concurrent background worker slots (default `2`, range `1..=8`), keeping the interactive chat lane non-blocking during long local builds.
- `KHORA_BUILD_MAX_SILENT_SEC`: Max silent duration allowed while active child build processes (`cargo`, `rustc`, `go`, `npm`, etc.) remain alive (default `3600s`).

Administrators can update a node's policy live via **Console → Settings → Node Self-Upgrade & Hot-Config** or `PUT /v1/nodes/{id}/policy`:
```json
{
  "upgrade_policy": "idle_auto",
  "allow_source_build_fallback": true,
  "sync_mode": 2,
  "sync_interval_sec": 300,
  "include_global": true,
  "private_memory_paths": ["~/.codex/memories"]
}
```
Hub immediately pushes `OpCode::NodeControl (action="config_sync")` over WebSocket — the adapter applies the new timers, paths, and policies **in memory with zero restart**.

---

## 2. Hybrid Cross-Platform Self-Upgrade

### Upgrade Policies
- **`idle_auto`** *(default)*: Automatically upgrades when a newer release exists and the node has no active/queued turns.
- **`manual`**: Emits a channel-agnostic `node_upgrade_available` alert with a one-click `upgrade_node` action button; waits for operator approval.
- **`off`**: Disables automated upgrades.

### Hybrid Rollout Sources
1. **Binary Artifact (Primary)**: Upload prebuilt platform binaries to Hub via Console or `POST /v1/releases/adapter?version=...&target=...`. Nodes download over HTTP with Bearer auth and strict **SHA-256** verification.
2. **Source Build Fallback**: If no binary exists for a node's `target_triple` and `allow_source_build_fallback` is enabled on a dev machine with a local git + Cargo checkout (`KHORA_SOURCE_REPO_DIR`), `khora-adapter` runs `git pull --ff-only && cargo build --release --bin khora-adapter`.

### Anti-Brick Safety Flow
```mermaid
flowchart TD
    A["Idle Window Reached"] --> B["Download Binary (SHA-256) or Source Build"]
    B --> C["Run candidate --self-check (protocol & version)"]
    C -->|Fail| X["Delete temp file, keep running, report failed"]
    C -->|Pass| D["Atomic Swap (Unix rename / Windows .exe -> .prev)"]
    D --> E["Graceful WS Close + Spawn New Process"]
    E --> F{"New Process Writes NodeWelcome Health Marker within 25s?"}
    F -->|Yes| G["Old Process Exits 0; Hub Emits node_upgrade_completed"]
    F -->|No / Crash| H["Kill Unhealthy Child, Restore .prev, Reconnect & Emit node_upgrade_failed"]
```

---

## 3. Versioning, Releases & Backups

### SemVer Tag Conventions
- **Dev snapshots (`develop`)**: `v0.1.0-dev.{YYYYMMDDHHmm}` (GitHub Pre-release, aligned with `Cargo.toml`)
- **Release candidates**: `vX.Y.Z-rc.{N}` (GitHub Pre-release)
- **Stable releases (`main`)**: `vX.Y.Z` (GitHub Latest Stable)

Pushing any `v*` tag triggers `.github/workflows/release.yml` to build, `--self-check`, and publish Linux (`x86_64`), macOS (`aarch64` + `x86_64`), and Windows (`x86_64`) binaries with `SHA256SUMS.txt` and `adapter-manifest.json`.

### Zero-Downtime SQLite Backups
Schedule `deploy/backup-sqlite.sh` via cron:
```bash
# Compact daily state backup (strips regeneratable sprite blobs, runs PRAGMA quick_check)
KHORA_DB_PATH=./data/khora_hub.sqlite3 KHORA_BACKUP_DIR=./backups ./deploy/backup-sqlite.sh

# Full backup including all ext_store blobs
./deploy/backup-sqlite.sh --full
```
