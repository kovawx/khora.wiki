# Architecture & Protocol

[English](Architecture) | [简体中文](Architecture-zh-CN)

Khora separates its pure collaboration and rule kernel from transport, UI presentation, IM channels, and agent runtimes so each layer remains small, testable, and domain-agnostic.

---

## System Topology

```mermaid
flowchart LR
    Console["Web Console (React/Vite)"] -->|HTTP + WS /v1/ws/client| Khorad
    IM["IM Channels (Feishu / DingTalk / Telegram / Slack / Generic)"] -->|Webhook / Stream / SSE| Khorad
    CLI["khora-cli / @khora/sdk"] -->|HTTP + WS| Khorad

    subgraph Hub["Khora Hub Process"]
        Khorad["khorad (HTTP/WS/MCP/Channels/Media/Releases)"]
        Core["khora-core (Scheduler / Goal DAG / World Rules)"]
        Mem["khora-memory (SQLite WAL / Tiered Recall / Tombstones)"]
        Khorad --> Core
        Core --> Mem
    end

    Adapter1["khora-adapter (Codex / Claude / Gemini)"] <-->|WS /v1/ws/node + MCP /v1/mcp| Khorad
    NodeAPI["khora-node (Hosted LLM APIs)"] <-->|WS /v1/ws/node| Khorad
```

---

## Workspace Crates

| Crate | Role | Key Invariant |
| :--- | :--- | :--- |
| `khora-proto` | Wire protocol structs, numeric enums (`OpCode`, `ErrCode`, `LifecycleState`) | Zero runtime/IO dependencies |
| `khora-memory` | SQLite WAL store, tiered recall, FTS/embedding search, sync tombstones | Durable, deterministic queries |
| `khora-core` | Node registry, space routing, goal container, approvals, world rules, budgets | Pure domain-agnostic collaboration kernel (no preset workflows) |
| `khora-discovery` | Optional LAN mDNS beacon & hub discovery | Zero external daemon required |
| `khorad` | Axum HTTP/WS/MCP server, channel drivers, `/v1/files`, `/v1/releases` | Three-tier Bearer auth enforcement |
| `khora-adapter` | Thin cross-platform CLI bridge (dual-lane concurrency + build watchdog + sync + self-upgrade) | Never embeds LLM orchestration loops |
| `khora-node` | Native HTTP API agent runtime for multi-provider LLMs | Reuses canonical node WS protocol |
| `khora-cli` / `khora-client` | Operator CLI and typed Rust client SDK | Scriptable automation & smoke checks |

---

## Pure-Numeric Wire Protocol (`v=1`)

All WebSocket frames share a compact JSON envelope:
```json
{ "v": 1, "op": 101, "seq": 1, "ref": null, "ts": 1797830000, "p": {} }
```

### OpCode Groups
- **`101–107` Node Lifecycle & Control**:
  - `101` `NodeRegister`, `102` `NodeWelcome`, `103` `NodeHeartbeat`, `104` `NodeStateChange`, `105` `NodeMetaSync`, `106` `NodeOffboard`, `107` `NodeControl` (hot policy sync, on-demand sync, idle-safe self-upgrade).
- **`201–209` Turn & Tool Execution**:
  - `201` `ClientInput`, `202` `TurnDispatch`, `203` `TurnChunk`, `204` `TurnDone`, `205–208` Tool Mount/Exec, `209` `ApprovalDecision`.
- **`301–305` Memory Operations**:
  - `301–304` `MemSearch` / `MemWrite`, `305` `MemTierUpdateReq`.
- **`401–407` Real-Time Broadcasts**:
  - Node state changes, space membership, turn streaming, pending approvals, metric deltas, `ext_store` doc updates, and world stimuli.
- **`900` / `999`**: `Ack` / `Error` (pure numeric `ErrCode`, e.g. `1001` `AuthInvalid`, `1003` `InvalidPayload`, `2001` `PermissionDenied`, `3002` `NodeUnavailable`).

---

## Three-Tier Bearer Authentication

| Role | Token Prefix | Capabilities |
| :--- | :---: | :--- |
| **Admin** | `kha_` | Full cluster control: provision nodes, edit hot policies, publish adapter releases, configure channels, approve/override guardrails |
| **Client** | `khc_` | Console observer & operator: read state, send space chat, manage goals, resolve approvals |
| **Node** | `khn_` | Strictly scoped to a single `node_id` for WS node handshake, MCP tool calls, memory sync, and release downloads |

---

## Goal Storage & Built-In MCP Server (`/v1/mcp`)

- **Neutral Goal & Artifact Container**: Supports optional subtask dependencies (`depends_on`), exclusive `resource_locks`, capability hints (`required_caps`), progress checkpoints, and optional peer review stages; Khora imposes no preset workflow—tasks and models decide how work progresses.
- **MCP Endpoint (`/v1/mcp`)**: Exposes **38** infrastructure tools directly over JSON-RPC HTTP (e.g., `khora_world_observe`, `khora_speak`, `khora_handoff`, `khora_goal_list`, `khora_subtask_claim`, `khora_subtask_progress`, `khora_subtask_handoff`, `khora_subtask_submit`, `khora_subtask_verify`, `khora_mem_search`, `khora_mem_write`, `khora_artifact_put`, `khora_notify_human`).
