# 欢迎来到 Khora Wiki

[English](Home) | [简体中文](Home-zh-CN)

**Khora** 是一个基于 Rust 构建的高性能、纯数值协议、无头（Headless）多 Agent 编排与世界状态引擎，搭配完全解耦的 React/Vite 可视化控制台（`apps/khora-console`）。

---

## 核心能力概览

Khora 是一个面向跨设备、长时运行本地 Agent 的**无头多 Agent 运行时与控制平面**（基于 Rust 内核与纯数值协议），核心聚焦以下五类工程能力：

- **长时本地执行控制**：节点出站长连接（NAT 友好）、进程树感知编译看门狗、`Interactive` + `BackgroundWorker` 双通道并发、离岗优雅排空（`drain`）与重连僵尸回合清理。
- **异构调度与防自审交付**：`dispatch_weight` 角色权重分层（保护轻量助手不接重活）、带依赖与互斥资源锁的 Goal DAG、强制 `Owner ≠ Verifier` 独立交叉验收。
- **海马体记忆治理**：SQLite WAL 云端权威存储、`Hot`/`Warm`/`ColdArchive` 分级按需召回、带已有记忆去重对照的后台提纯 + SQLite 模糊合并、多端本地文件同步与防诈尸墓碑。
- **多渠道人机协作**：原生驱动飞书、钉钉、Telegram、Slack 与通用 Webhook，支持双向流式对话、媒体附件、限流响应核验与单次有效签名确认链接。
- **计量与跨端运维**：跨 CLI 单调在途 Token/费用计量（取消回合不丢账）、动态零硬编码模型发现、日预算熔断、WS 零重启热配置，以及空闲窗口 SHA-256 校验与 25s 握手失败自动回滚的自升级。

> 详细设计目标、与 A2A 的边界对比以及典型编排模式，参见 **[项目愿景与设计目标](Vision-and-Goals-zh-CN)** 与 **[典型协作模式与场景](Real-World-Scenarios-zh-CN)**。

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
