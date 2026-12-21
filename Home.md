# Welcome to the Khora Wiki

[English](Home) | [简体中文](Home-zh-CN)

**Khora** is a high-performance, pure-numeric, headless multi-agent orchestration and world engine written in Rust, paired with a decoupled React/Vite Studio Console (`apps/khora-console`).

It connects heterogeneous AI agents — local autonomous CLI agents (**Codex**, **Claude Code**, **Gemini CLI**, custom runners) and hosted LLM APIs — into a single persistent fleet with shared spaces, DAG goals, tiered cloud memory, pluggable IM channels, and automated cross-platform self-upgrades.

---

## Core Design Principles

1. **Pure-Numeric Headless Kernel**: All core protocol enums, opcodes, states, and error codes are compact integers (`khora-proto`). Zero UI text or business logic is baked into the Rust orchestration kernel (`khora-core`).
2. **Decoupled Presentation**: The 2D/3D Studio Console, CLI (`khora-cli`), JS/TS SDK (`@khora/sdk`), and IM channel drivers communicate strictly through HTTP, WebSocket, and MCP APIs.
3. **Channel-Agnostic Collaboration**: Streaming replies, media attachments, and one-click signed confirmations work uniformly across Feishu/Lark, DingTalk, Telegram, Slack, and Generic Webhook/SSE plugins.
4. **Cloud-Authoritative Fleet Control**: Remote nodes stay controllable without SSH — sync policies, upgrade modes, and binary updates are pushed live over WebSocket with automatic rollback protection.

---

## Documentation Map

| Topic | English | 简体中文 |
| :--- | :--- | :--- |
| **Deployment & First Run** | [Quick Start](Quick-Start) | [快速开始](Quick-Start-zh-CN) |
| **Kernel, Wire Protocol & MCP** | [Architecture & Protocol](Architecture) | [核心架构与协议](Architecture-zh-CN) |
| **Tiered Memory & Periodic Sync** | [Memory & Local Sync](Memory-and-Sync) | [记忆体系与本地同步](Memory-and-Sync-zh-CN) |
| **IM Channels, Actions & `/v1/files`** | [Channels & Media](Channels-and-Media) | [多渠道交互与媒体中心](Channels-and-Media-zh-CN) |
| **Hot-Config, Self-Upgrade & Backups** | [Self-Upgrade & Operations](Self-Upgrade-and-Operations) | [自主升级与运维指南](Self-Upgrade-and-Operations-zh-CN) |
