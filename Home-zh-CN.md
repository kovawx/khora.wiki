# 欢迎来到 Khora Wiki

[English](Home) | [简体中文](Home-zh-CN)

**Khora** 是一个基于 Rust 构建的高性能、纯数值协议、无头（Headless）多 Agent 编排与世界状态引擎，搭配完全解耦的 React/Vite 可视化控制台（`apps/khora-console`）。

---

## Khora 想要做什么？

当下的 AI Agent 工具单兵能力越来越强，但真正投入长期本地研发后，痛点根本不在“怎么让两个接口互相发消息（A2A）”，而在**真实物理现场的失控**：Codex 跑在会合盖下班的 Mac 上，Gemini/Claude 跑在内网 NAT 后的 Windows 工作站上，一跑 20 分钟 Rust 编译就被超时误杀或卡死主对话，本地记忆很快变成重复流水账，便宜模型在故障转移时乱抢重活，换台机器失忆，账单和运维全靠人工 SSH 盯屏。

**Khora 是一个面向真实长时本地执行的多 Agent 运行时操作系统与工程控制平面（而非无状态 A2A 通信壳）：**

- **NAT 穿透的持久跨机运行底座**：节点主动出站连向自建 Hub，内置进程树感知编译看门狗、双通道非阻塞并发、离岗优雅排空（`drain`）与重连僵尸回合清理，编译半小时照样秒回消息。
- **异构分层与防自审目标交付**：用 `dispatch_weight` 严格隔离主力研发节点与轻量协管助手，通过带依赖、资源锁和强制「执行者 ≠ 验收者」的目标 DAG 自动推进并交叉验收。
- **零上下文风暴的海马体记忆治理**：云端 SQLite WAL 权威托管 + 闲时去重提纯 + 模糊近重复合并 + 本地文件同步与防诈尸墓碑，长期运行依然保持高信噪比，绝不撑爆提示词。
- **脱离终端盯屏的闭环人机协作**：在飞书、钉钉、Telegram、Slack 或通用 Webhook 中直接对话推进、收发图片文件、一键签名审批，而不只是收一条死告警。
- **生产级账单透明与免 SSH 自运维**：跨 CLI 实时单调计量（强杀回合也不丢账）、动态零硬编码模型发现、预算硬熔断、云端零重启热配置，以及带 25 秒健康探针与自动回滚保护的跨平台空闲自升级。

> 详细了解为什么 Khora 不是 A2A、解决的 5 类生产硬问题与能力边界，请阅读 **[项目愿景与目标](Vision-and-Goals-zh-CN)** 与 **[真实协作场景与案例](Real-World-Scenarios-zh-CN)**。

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
