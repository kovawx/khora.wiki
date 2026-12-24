# Welcome to the Khora Wiki

[English](Home) | [简体中文](Home-zh-CN)

**Khora** is a high-performance, pure-numeric, headless multi-agent orchestration and world engine written in Rust, paired with a decoupled React/Vite Studio Console (`apps/khora-console`).

---

## What Is Khora Trying to Build?

Individual AI coding agents are already strong, yet running them on real machines quickly hits failures that stateless peer-to-peer protocols (like A2A) never address: a 25-minute Rust build gets killed by a naive stdout timeout or blocks chat for half an hour; a developer closes their MacBook behind NAT and leaves the office; memory balloons into duplicate ticket chatter; cost-based routing leaks heavy builds to cheap chat models; and every adapter upgrade requires SSHing across machines.

**Khora is a headless Multi-Agent Runtime OS and Engineering Control Plane for long-running local fleets—not just another A2A messaging wrapper:**

- **NAT-Friendly Persistent Runtime Control**: Local adapters dial out to your self-hosted Hub over persistent WebSockets with process-tree-aware build watchdogs, dual-lane non-blocking concurrency (chat never blocked by builds), graceful off-work `drain`, and zombie-turn cleanup on reconnect.
- **Role Stratification & Independent Verification**: Separate heavy builders from lightweight helpers via `dispatch_weight`, and drive unattended work through Goal DAGs with resource locks and mandatory `Owner != Verifier` cross-review.
- **Zero-Context-Storm Hippocampal Memory**: Self-hosted SQLite WAL authority with off-peak deduplicated curation, fuzzy near-duplicate merging, tiered recall, periodic local file sync, and anti-resurrection tombstones.
- **Actionable Human-in-the-Loop Over IM**: Go beyond passive alerts—chat, send files, drive follow-ups, and trigger crawler-safe signed approvals directly from Feishu/Lark, DingTalk, Telegram, Slack, or Generic Webhooks.
- **Production Cost Visibility & SSH-Free Operations**: Monotonic in-flight token/USD metering (even on cancelled turns), dynamic model discovery, budget circuit breakers, zero-restart hot-config, and rollback-protected `Idle`-window cross-platform self-upgrades.

> Read why Khora is not A2A, the 5 production problems it solves, and real fleet runs in **[Vision & Goals](Vision-and-Goals)** and **[Real-World Scenarios](Real-World-Scenarios)**.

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
