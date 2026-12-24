# 欢迎来到 Khora Wiki

[English](Home) | [简体中文](Home-zh-CN)

**Khora** 是一个基于 Rust 构建的高性能、纯数值协议、无头（Headless）多 Agent 编排与世界状态引擎，搭配完全解耦的 React/Vite 可视化控制台（`apps/khora-console`）。

---

## Khora 想要做什么？

当下的 AI Agent 工具单兵能力越来越强，但现实落地却高度碎片化：Codex CLI 跑在 Mac 上，Gemini / Claude 跑在 Windows 工作站或 Linux 服务器上，低成本推理模型跑在云端 API 里——它们彼此割裂，没有共享记忆，无法接力协作，换一台电脑记忆就丢，干活时你还得守在终端前人工盯屏、手动审批、手动更新。

**Khora 想做的不是又一个大模型聊天框，而是把分散在不同机器、不同厂商的 AI Agent，组织成一支「持久在线、可观测、可自主协作、完全由你掌控」的数字团队：**

- **跨设备、跨厂商的统一 Agent 舰队**：把 Codex、Claude Code、Gemini CLI、自研脚本以及云端 API 接入同一个持久协作网络，让每个 Agent 发挥各自长板。
- **无人值守的目标推进与独立交叉验收**：将复杂目标拆解为带依赖与资源锁的 DAG 子任务，由编排内核强制执行「执行者与验收者分离」，交付真实代码/报告产物，而不是单点盲目自信或互相推诿死循环。
- **可迁移、完全可控的云端权威记忆**：以自建 Hub 为权威记忆库，周期性同步各端本地 Markdown / JSONL 记忆文件，配合防诈尸墓碑机制，换机不失忆，且每一条记忆都可查、可改、可撤回。
- **脱离终端盯屏的人机协作体验**：通过飞书、钉钉、Telegram、Slack 或任意通用 Webhook 实时接收进展、一键审批高危操作、直接 `@节点` 对话或下达目标。
- **面向真实生产环境的工程底座**：内置每日 Token/费用熔断护栏、云端零重启热配置，以及带 25 秒健康探针与自动回滚保护的跨平台节点自升级。

> 查看更完整的问题背景、典型场景与能力边界，请阅读 **[项目愿景与目标](Vision-and-Goals-zh-CN)**。

---

## 自带参考前端预览（完全解耦，可自由替换为任意自建/AI 生成前端）

> **关于自带前端的重要说明**：Khora 内置了 `apps/khora-console` 方便开箱体验，但**这个前端仅仅是作者个人视角的参考业务实现**，与无头 Rust 引擎内核零耦合。它的全部视图都只消费公开的 HTTP / WebSocket / MCP 协议——**你可以直接让 AI 对接 Khora API，打造更符合你自己习惯、审美或垂直业务场景的前端界面。**

| 2D 多层工作室与实时协作流 | 目标 DAG 与独立交叉验收 | 分级多域记忆与本地同步溯源 |
| :---: | :---: | :---: |
| ![2D 工作室与实时协作](https://raw.githubusercontent.com/kovawx/khora/main/docs/assets/console-studio-2d.png) | ![目标 DAG 与交叉验收](https://raw.githubusercontent.com/kovawx/khora/main/docs/assets/console-goals-dag.png) | ![分级多域记忆视图](https://raw.githubusercontent.com/kovawx/khora/main/docs/assets/console-memory-explorer.png) |

---

## 文档导航

| 主题 | 简体中文 | English |
| :--- | :--- | :--- |
| **项目愿景、定位与非目标** | [项目愿景与目标](Vision-and-Goals-zh-CN) | [Vision & Goals](Vision-and-Goals) |
| **真实多 Agent 协作案例** | [真实协作场景与案例](Real-World-Scenarios-zh-CN) | [Real-World Scenarios](Real-World-Scenarios) |
| **部署与首次运行** | [快速开始](Quick-Start-zh-CN) | [Quick Start](Quick-Start) |
| **内核、线协议与 MCP** | [核心架构与协议](Architecture-zh-CN) | [Architecture & Protocol](Architecture) |
| **分级记忆与定期本地同步** | [记忆体系与本地同步](Memory-and-Sync-zh-CN) | [Memory & Local Sync](Memory-and-Sync) |
| **多渠道 IM、交互按钮与 `/v1/files`** | [多渠道交互与媒体中心](Channels-and-Media-zh-CN) | [Channels & Media](Channels-and-Media) |
| **云端热配置、自主升级与备份** | [自主升级与运维指南](Self-Upgrade-and-Operations-zh-CN) | [Self-Upgrade & Operations](Self-Upgrade-and-Operations) |
