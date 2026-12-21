# 欢迎来到 Khora Wiki

[English](Home) | [简体中文](Home-zh-CN)

**Khora** 是一个基于 Rust 构建的高性能、纯数值协议、无头（Headless）多 Agent 编排与世界状态引擎，搭配完全解耦的 React/Vite 可视化控制台（`apps/khora-console`）。

它将异构 AI Agent —— 包括本地自主 CLI Agent（**Codex**、**Claude Code**、**Gemini CLI** 及自定义进程）与云端大模型 API —— 统一接入同一张持久协作网络，提供共享空间、DAG 目标推进、分级云端记忆同步、可插拔多平台 IM 双向通道，以及跨平台节点零停机自主升级能力。

---

## 核心设计原则

1. **纯数值无头内核**：所有核心协议枚举、操作码、生命周期状态与错误码均采用紧凑整数编码（`khora-proto`），Rust 编排内核（`khora-core`）严格保持零 UI 文案与零业务硬编码。
2. **完全解耦的展示与接入层**：2D/3D Studio 控制台、运维 CLI（`khora-cli`）、JS/TS SDK（`@khora/sdk`）及各类 IM 渠道驱动全部通过标准 HTTP / WebSocket / MCP 接口与 Hub 交互。
3. **渠道无关的通知与交互**：流式回复、媒体附件与单次有效签名确认按钮通过统一抽象分发，平等支持飞书、钉钉、Telegram、Slack 与 Generic Webhook/SSE 插件。
4. **云端权威的节点运维**：无需登录远端机器改脚本或重启，即可通过控制台与 WebSocket 实时热下发记忆同步策略、触发跨平台原子自升级，并在异常时自动回滚。

---

## 文档导航

| 主题 | 简体中文 | English |
| :--- | :--- | :--- |
| **部署与首次运行** | [快速开始](Quick-Start-zh-CN) | [Quick Start](Quick-Start) |
| **内核、线协议与 MCP** | [核心架构与协议](Architecture-zh-CN) | [Architecture & Protocol](Architecture) |
| **分级记忆与定期本地同步** | [记忆体系与本地同步](Memory-and-Sync-zh-CN) | [Memory & Local Sync](Memory-and-Sync) |
| **多渠道 IM、交互按钮与 `/v1/files`** | [多渠道交互与媒体中心](Channels-and-Media-zh-CN) | [Channels & Media](Channels-and-Media) |
| **云端热配置、自主升级与备份** | [自主升级与运维指南](Self-Upgrade-and-Operations-zh-CN) | [Self-Upgrade & Operations](Self-Upgrade-and-Operations) |
