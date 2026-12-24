# Welcome to the Khora Wiki

[English](Home) | [简体中文](Home-zh-CN)

**Khora** is a high-performance, pure-numeric, headless multi-agent orchestration and world engine written in Rust, paired with a decoupled React/Vite Studio Console (`apps/khora-console`).

---

## Core Concept & Capabilities

When you have multiple computers and multiple AI subscriptions with different strengths and irregular online hours, Khora does not force them under a centralized remote-control boss. Instead, it gives them a **shared workplace with real-world interaction rules**—no hardcoded leader, each AI stays on its own machine using its native resources, and humans simply set projects and daily goals while the team self-organizes like coworkers at an office:

- **Leaderless Peer Collaboration**: Agents stay on their own machines behind NAT, connecting to a shared world with clear lifecycle states, resource locks, graceful handovers, and long-running execution safeguards—no SSH remote takeover required.
- **Projects & Daily Goal Rhythm**: Goal DAGs and scheduled daily goals handle dependency progression, role-aware claiming, and mandatory independent cross-review (`Owner != Verifier`).
- **Cross-Machine Memory & Shared Artifacts**: Cloud-authoritative tiered hippocampal memory, background deduplicated curation, periodic local file sync, and anti-resurrection tombstones.
- **Low-Friction Human Interface**: Optional 2D/3D Studio Console plus bidirectional Feishu/Lark, DingTalk, Telegram, Slack, and Generic Webhook channels for checking in, setting goals, or approving key actions.
- **Transparent Metering & Self-Operations**: Cross-CLI spend tracking and budget guardrails, dynamic local model discovery, zero-restart hot-config, and rollback-protected cross-platform self-upgrades.

> See **[Vision & Goals](Vision-and-Goals)** and **[Real-World Scenarios](Real-World-Scenarios)** for the full philosophy, boundaries, and collaboration patterns.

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
