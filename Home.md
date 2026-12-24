# Welcome to the Khora Wiki

[English](Home) | [简体中文](Home-zh-CN)

**Khora** is a high-performance, pure-numeric, headless multi-agent orchestration and world engine written in Rust, paired with a decoupled React/Vite Studio Console (`apps/khora-console`).

---

## Core Capabilities

Khora is a **headless Multi-Agent Runtime and Control Plane** written in Rust for cross-machine, long-running local agent fleets:

- **Long-Running Local Execution Control**: NAT-friendly outbound persistent WebSockets, cross-platform process-tree build watchdogs, `Interactive` + `BackgroundWorker` dual-lane concurrency, graceful off-work `drain`, and authoritative zombie-turn pruning on reconnect.
- **Role-Stratified Scheduling & Independent Verification**: `dispatch_weight` passive-node protection, dependency-driven Goal DAGs with opaque `resource_locks`, and enforced `Owner != Verifier` cross-review.
- **Hippocampal Memory Governance**: Self-hosted SQLite WAL authority, `Hot`/`Warm`/`ColdArchive` tiered recall, background curation with `existing_memories` dedup + SQLite fuzzy near-duplicate merging, periodic local file sync, and anti-resurrection tombstones.
- **Pluggable IM & Media Control**: Native Feishu/Lark, DingTalk, Telegram, Slack, and Generic Webhook drivers supporting bidirectional streaming, media attachments, response-body rate-limit checks, and one-time signed action links.
- **Metering & Fleet Operations**: Monotonic in-flight token/USD accounting (settled even on cancelled turns), dynamic local model discovery, daily budget circuit breakers, zero-restart WS hot-config, and rollback-protected `Idle`-window self-upgrades.

> See **[Vision & Goals](Vision-and-Goals)** (including scope comparison with A2A) and **[Real-World Scenarios](Real-World-Scenarios)** for design details and collaboration patterns.

---

## Reference Frontend Preview (Optional & Decoupled)

> **Built-In Console Is Just a Reference Implementation**: Khora ships with `apps/khora-console` so you can visualize your fleet immediately, **but it is strictly a personal/reference UI built on Khora's public HTTP / WebSocket / MCP APIs**. You are completely free to discard it or use AI to generate your own custom dashboard, mobile client, or domain-specific UI on top of the exact same headless Rust engine.

| 2D Studio Workspace & Live Collaboration | Goal DAG & Independent Cross-Review | Tiered Multi-Domain Memory Explorer |
| :---: | :---: | :---: |
| ![Studio Workspace](https://raw.githubusercontent.com/kovawx/khora/main/docs/assets/console-studio-2d.png) | ![Goal DAG Kanban](https://raw.githubusercontent.com/kovawx/khora/main/docs/assets/console-goals-dag.png) | ![Memory Explorer](https://raw.githubusercontent.com/kovawx/khora/main/docs/assets/console-memory-explorer.png) |

---

## Documentation Map

| Topic | English | 简体中文 |
| :--- | :--- | :--- |
| **Why Khora? Vision & Non-Goals** | [Vision & Goals](Vision-and-Goals) | [项目愿景与目标](Vision-and-Goals-zh-CN) |
| **Real-World Multi-Agent Case Studies** | [Real-World Scenarios](Real-World-Scenarios) | [真实协作场景与案例](Real-World-Scenarios-zh-CN) |
| **Deployment & First Run** | [Quick Start](Quick-Start) | [快速开始](Quick-Start-zh-CN) |
| **Kernel, Wire Protocol & MCP** | [Architecture & Protocol](Architecture) | [核心架构与协议](Architecture-zh-CN) |
| **Tiered Memory & Periodic Sync** | [Memory & Local Sync](Memory-and-Sync) | [记忆体系与本地同步](Memory-and-Sync-zh-CN) |
| **IM Channels, Actions & `/v1/files`** | [Channels & Media](Channels-and-Media) | [多渠道交互与媒体中心](Channels-and-Media-zh-CN) |
| **Hot-Config, Self-Upgrade & Backups** | [Self-Upgrade & Operations](Self-Upgrade-and-Operations) | [自主升级与运维指南](Self-Upgrade-and-Operations-zh-CN) |
