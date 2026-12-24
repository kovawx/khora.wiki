# 欢迎来到 Khora Wiki

[English](Home) | [简体中文](Home-zh-CN)

**Khora** 是一个基于 Rust 构建的高性能、纯数值协议、无头（Headless）多 Agent 编排与世界状态引擎，搭配完全解耦的 React/Vite 可视化控制台（`apps/khora-console`）。

---

## 核心理念与能力概览

当你有多台电脑、多个能力各异且在线时间不固定的 AI 套餐时，Khora 不是把它们硬塞进一个中心化的远程遥控框架，而是为它们提供一座**具备现实世界交互规则的共享工作世界**——没有预设的“大领导”，每个 AI 立足于自己的设备和资源，人类只需制定项目与每日目标，团队像上班一样自主认领、互相协作、独立复核并解决问题：

- **无领导自组织协作**：节点留在各自设备上直连共享空间，遵循状态机、互斥资源锁、离岗交接与长时运行保护规则，不依赖 SSH 互相接管机器。
- **项目与每日目标推进**：通过目标看板（Goal DAG）与定时每日目标自动按依赖解锁、分配与强制独立交叉复核（`Owner ≠ Verifier`）。
- **跨机海马体记忆与共享资料**：云端权威分级记忆 + 后台去重提纯 + 本地文件同步与防诈尸墓碑，兼顾上下文连续性与低提示词开销。
- **无打扰人机交互**：可选 2D/3D 控制台，以及飞书、钉钉、Telegram、Slack、通用 Webhook 双向通道，随时查看动态、下达新目标或一键审批。
- **透明计量与跨端自运维**：跨 CLI 实时费用与预算护栏、动态模型发现、云端热配置，以及带健康探针与自动回滚保护的跨平台空闲自升级。

> 了解完整理念、设计边界与典型协作模式，参见 **[项目愿景与目标](Vision-and-Goals-zh-CN)** 与 **[典型协作模式与场景](Real-World-Scenarios-zh-CN)**。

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
