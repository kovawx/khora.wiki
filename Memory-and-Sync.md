# Memory & Local Sync

[English](Memory-and-Sync) | [简体中文](Memory-and-Sync-zh-CN)

Khora uses the Hub SQLite database as the **authoritative memory vault**—providing both a shared factual baseline for cross-machine collaboration and a durable experience store for model self-growth across deliveries—while keeping local Markdown/JSONL files synchronized across CLI agents (Codex, Claude Code, Gemini CLI, etc.).

---

## Memory Model

### 1. Scopes (`MemScope`)
- **`0` (`Private`)**: Owned by a single `node_id` (personal lessons, preferences, workspace notes).
- **`1` (`SpaceShared`)**: Shared across members of a specific workspace (`space_id`).
- **`2` (`GlobalShared`)**: Organization-wide shared knowledge accessible across spaces.

### 2. Tiers (`MemTier`)
- **`0` (`Hot`)**: Actively recalled and injected into turn context.
- **`1` (`Warm`)**: Retained for targeted search (`khora_mem_search`) and consolidation.
- **`2` (`ColdArchive`)**: Frozen/archived; excluded from active recall and treated as revoked for local sync.

---

## Cloud-Authoritative Periodic Local Sync

### Sync Modes (`SyncMode`)
- **`0` (`HubManaged`)**: Strict cloud-authoritative pull. Local files mirror cloud cards; local edits are **never** pushed back to Hub.
- **`1` (`AgentLocal`)**: Local-first upload to Hub.
- **`2` (`Bidirectional`)**: Controlled two-way sync with content-hash deduplication and tombstone enforcement (recommended default).

### How Periodic Multi-File Sync Works
1. **Triggers**: Runs automatically on node connect, after every completed turn, on a configurable background timer (`KHORA_SYNC_INTERVAL_SEC`, default `300s`), or immediately on demand via `POST /v1/nodes/{id}/sync-now`.
2. **Multi-File & Directory Scanning**:
   - Primary mirror file: `KHORA_PRIVATE_MEMORY_FILE` (e.g. `~/.khora-sync/<node_id>/MEMORY.md`).
   - Additional files/directories: `KHORA_PRIVATE_MEMORY_PATHS` (scans `*.md` and `*.jsonl`, skips fenced code blocks and files > 1 MiB).
   - Read-only team projection: `KHORA_SHARED_CONTEXT_FILE` (projects `SpaceShared` + optional `GlobalShared` cards).
3. **Provenance Tagging**: Every locally synced entry is tagged with `local_sync`, `host:<hostname>`, and `file:<filename>` so operators can filter **☁️ Cloud** vs **💻 Local Sync** in Console's Memory Explorer.
4. **Anti-Resurrection Tombstones**:
   - When an operator deletes a locally synced card or freezes it to `ColdArchive (2)` in the Console, Hub records its content hash as revoked.
   - On the next sync cycle, Hub returns `revoked_hashes` in `MemorySyncRes`, and `khora-adapter` prunes those entries from the local mirror and ignores them in future uploads — deleted memories **never come back**.

---

## Background Curation & Deduplication

- **Configurable Curation Policy**: Run background distillation via a designated model, a designated node, or an idle helper node without crowding active turn contexts.
- **Context-Aware Deduplication**: The curator receives the target node's existing top hot memory summaries (`existing_memories`) to skip rephrased duplicates and filter out ephemeral ticket status, one-off commit SHAs, or node version logs.
- **SQLite Near-Duplicate Merging**: Before inserting a new card, SQLite strips leading `[Category]` tags and computes lexical/CJK bigram similarity, reinforcing matching existing cards instead of creating duplicates.

---

## Telemetry & Cloud Hot-Config

- Inspect per-node live sync telemetry via `GET /v1/memory/sync-status` (also shown in the Console Memory view header).
- Override any node's `sync_mode`, `sync_interval_sec`, `include_global`, or `private_memory_paths` (supports `~/`) live from **Console → Settings → Node Self-Upgrade & Hot-Config** with zero restarts.
