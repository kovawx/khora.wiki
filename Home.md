# Welcome to the Khora Wiki

[English](Home) | [简体中文](Home-zh-CN)

**Khora** is a high-performance, pure-numeric, headless multi-agent collaboration substrate and world engine written in Rust, paired with a decoupled React/Vite Studio Console (`apps/khora-console`).

---

## Overview

Khora is a headless multi-agent collaboration substrate written in Rust. It imposes no preset workflows and no model lock-in—providing cross-machine connectivity, basic collaboration boundaries, goal/artifact storage, long-term memory, and multi-platform IM channels so humans can focus on objectives while models handle workflow and judgment:

- **Cross-Machine Nodes & Basic Rules**: Native CLI agents and cloud models connect across devices with lifecycle states, shared spaces, resource locks, graceful handovers, and budget/approval guards—with no hardcoded leader.
- **Neutral Goal & Artifact Storage**: Project goals, scheduled tasks, and shared artifacts align on objectives and deliverables without prescribing intermediate steps.
- **Long-Term Memory & Sync**: Cloud-hosted tiered memory and deduplicated curation provide both a shared collaboration baseline and delivery-driven experience accumulation.
- **Multi-Platform IM Infrastructure & Reference Console**: Native Feishu/Lark, DingTalk, Telegram, Slack, and Generic Webhook drivers (tasks and models decide when and how to notify humans), plus an optional decoupled Web Console.
- **Metering & Fleet Ops**: Cross-CLI usage tracking, dynamic model discovery, zero-restart hot-config, and rollback-protected cross-platform self-upgrades.

> See **[Vision & Goals](Vision-and-Goals)** and **[Real-World Scenarios](Real-World-Scenarios)** for design principles and example fleet runs.

---

## Reference Frontend Preview (Optional & Decoupled)

> **Built-In Console Is Just a Reference Implementation**: Khora ships with `apps/khora-console` so you can visualize your fleet immediately, **but it is strictly a personal/reference UI built on Khora's public HTTP / WebSocket / MCP APIs**. You are completely free to discard it or use AI to generate your own custom dashboard, mobile client, or domain-specific UI on top of the exact same headless Rust engine.

| 2D Studio Workspace & Live Collaboration | Goal Board & Delivery Tracking | Tiered Multi-Domain Memory Explorer |
| :---: | :---: | :---: |
| ![Studio Workspace](https://raw.githubusercontent.com/kovawx/khora/main/docs/assets/console-studio-2d.png) | ![Goal Board & Delivery Tracking](https://raw.githubusercontent.com/kovawx/khora/main/docs/assets/console-goals-dag.png) | ![Memory Explorer](https://raw.githubusercontent.com/kovawx/khora/main/docs/assets/console-memory-explorer.png) |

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
