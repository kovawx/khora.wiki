# 欢迎来到 Khora Wiki

[English](Home) | [简体中文](Home-zh-CN)

**Khora** 是一个基于 Rust 构建的高性能、纯数值协议、无头（Headless）多 Agent 编排与世界状态引擎，搭配完全解耦的 React/Vite 可视化控制台（`apps/khora-console`）。

---

## 概览

Khora 是一个用 Rust 写的无头多 Agent 协作底座，不预设固定工作流，也不绑定特定模型。它提供跨设备连接、基础规则边界、目标与产物容器、长期记忆和多平台 IM 通道，解放人的注意力，把具体流程和判断交给任务与模型：

- **跨设备节点接入与基础规则**：不同电脑上的 CLI Agent 和云端模型原生接入，提供状态机、共享空间、资源锁、离岗交接与预算/审批门禁，无固定中心领导。
- **中立的目标与产物容器**：提供项目目标、周期任务和共享产物存储，用来对齐目标与交付物，不写死中间步骤。
- **长期记忆与跨机同步**：云端分级记忆与后台去重提纯，既作为跨设备协作基础，也沉淀每次交付的经验供模型持续积累。
- **多平台 IM 双向通道与参考控制台**：原生提供飞书、钉钉、Telegram、Slack 及通用 Webhook 能力（何时通知、怎么汇报由任务和模型自主决定），附带一套可替换的解耦 Web 控制台。
- **透明计量与跨端运维**：跨 CLI 实时用量统计、动态模型发现、云端热配置与跨平台空闲自升级。

> 详细设计原则与实际运行案例，参见 **[项目愿景与目标](Vision-and-Goals-zh-CN)** 与 **[典型协作模式与场景](Real-World-Scenarios-zh-CN)**。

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
