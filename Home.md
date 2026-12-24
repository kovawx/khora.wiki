# Welcome to the Khora Wiki

[English](Home) | [简体中文](Home-zh-CN)

**Khora** is a high-performance, pure-numeric, headless multi-agent orchestration and world engine written in Rust, paired with a decoupled React/Vite Studio Console (`apps/khora-console`).

---

## What Is Khora Trying to Build?

Today's AI coding and productivity agents are powerful individually, yet fragmented in practice: one CLI runs on your Mac, another on a Windows workstation or Linux server, and lightweight models live behind cloud APIs. They cannot share memory, hand off tasks reliably, verify each other's work, or be controlled from your phone while you are away from the terminal.

**Khora's mission is to turn isolated AI tools into a persistent, observable, self-coordinating digital team you own and control:**

- **One Persistent Fleet Across Machines & Vendors**: Connect Codex, Claude Code, Gemini CLI, custom scripts, and hosted LLM APIs into one unified world where each agent plays to its strengths.
- **Unattended Goal Delivery with Independent Verification**: Break objectives into dependency DAGs with resource locks and mandatory owner/verifier separation — real engineering handoffs instead of single-agent blind spots or infinite loops.
- **Portable, Controllable Cloud Memory**: Keep memory authoritative in your Hub while periodically syncing local Markdown/JSONL files across devices with anti-resurrection tombstones, so switching machines never wipes agent context.
- **Human-in-the-Loop Without Terminal Babysitting**: Stay informed, chat with agents, approve sensitive actions, or launch goals from Feishu/Lark, DingTalk, Telegram, Slack, or any webhook-compatible client.
- **Production Operations Built In**: Token/USD budget circuit breakers, zero-restart cloud hot-config, and rollback-protected cross-platform node self-upgrades.

> Read the full philosophy, use cases, and explicit non-goals in **[Vision & Goals](Vision-and-Goals)**.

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
