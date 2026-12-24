# 核心架构与协议

[English](Architecture) | [简体中文](Architecture-zh-CN)

Khora 将纯粹的协作与规则内核与网络传输、前端展示、IM 渠道驱动以及 Agent 运行时彻底解耦，确保每一层都轻量、可测且领域无关。

---

## 系统拓扑

```mermaid
flowchart LR
    Console["Web 控制台 (React/Vite)"] -->|HTTP + WS /v1/ws/client| Khorad
    IM["IM 渠道 (飞书 / 钉钉 / Telegram / Slack / Generic)"] -->|Webhook / Stream / SSE| Khorad
    CLI["khora-cli / @khora/sdk"] -->|HTTP + WS| Khorad

    subgraph Hub["Khora Hub 服务端"]
        Khorad["khorad (HTTP/WS/MCP/渠道/媒体/制品分发)"]
        Core["khora-core (调度器 / 目标 DAG / 世界法则)"]
        Mem["khora-memory (SQLite WAL / 分级召回 / 墓碑)"]
        Khorad --> Core
        Core --> Mem
    end

    Adapter1["khora-adapter (Codex / Claude / Gemini)"] <-->|WS /v1/ws/node + MCP /v1/mcp| Khorad
    NodeAPI["khora-node (云端大模型 API)"] <-->|WS /v1/ws/node| Khorad
```

---

## Workspace Crate 职责

| Crate | 核心职责 | 关键不变量 |
| :--- | :--- | :--- |
| `khora-proto` | 线协议结构与纯数值枚举（`OpCode`、`ErrCode`、`LifecycleState`） | 零运行时/IO 依赖 |
| `khora-memory` | SQLite WAL 存储、分级召回、全文/向量检索、同步墓碑 | 持久化与确定性查询 |
| `khora-core` | 节点注册、空间路由、目标容器、审批门禁、世界规则、预算护栏 | 纯领域无关协作内核（不预设业务流程） |
| `khora-discovery` | 可选局域网 mDNS 信标与 Hub 自动发现 | 零外部守护依赖 |
| `khorad` | Axum HTTP/WS/MCP 服务、渠道驱动、`/v1/files`、`/v1/releases` | 严格三层 Bearer 鉴权 |
| `khora-adapter` | 跨平台 CLI Agent 桥接（双通道并发 + 进程树看门狗 + 记忆同步 + 原子自升级） | 不内嵌任何 LLM 编排循环 |
| `khora-node` | 多厂商大模型 API 原生节点守护进程 | 复用标准节点 WS 协议 |
| `khora-cli` / `khora-client` | 运维 CLI 与类型化 Rust 客户端 SDK | 便于脚本化运维与冒烟验证 |

---

## 纯数值线协议（`v=1`）

所有 WebSocket 帧共享紧凑的 JSON 信封格式：
```json
{ "v": 1, "op": 101, "seq": 1, "ref": null, "ts": 1797830000, "p": {} }
```

### OpCode 分段
- **`101–107` 节点生命周期与控制**：
  - `101` `NodeRegister`、`102` `NodeWelcome`、`103` `NodeHeartbeat`、`104` `NodeStateChange`、`105` `NodeMetaSync`、`106` `NodeOffboard`、`107` `NodeControl`（云端热策略同步、按需触发记忆同步、空闲窗口自主升级）。
- **`201–209` 回合与工具执行**：
  - `201` `ClientInput`、`202` `TurnDispatch`、`203` `TurnChunk`、`204` `TurnDone`、`205–208` 工具挂载与执行、`209` `ApprovalDecision`。
- **`301–305` 记忆操作**：
  - `301–304` `MemSearch` / `MemWrite`、`305` `MemTierUpdateReq`。
- **`401–407` 实时状态广播**：
  - 节点状态变更、空间成员变动、流式输出片段、待审批推送、指标变化、`ext_store` 文档更新与世界感官刺激。
- **`900` / `999`**：`Ack` / `Error`（纯数值 `ErrCode`，如 `1001` 鉴权失败、`1003` 载荷非法、`2001` 权限拒绝、`3002` 节点不可用）。

---

## 三层 Bearer 鉴权体系

| 角色 | 令牌前缀 | 权限范围 |
| :--- | :---: | :--- |
| **Admin** | `kha_` | 完全控制：节点签发、热配置下发、制品上传、渠道管理、审批与护栏调节 |
| **Client** | `khc_` | 控制台观测与常规协作：查看状态、空间对话、目标管理、审批确认 |
| **Node** | `khn_` | 严格绑定单一 `node_id`，用于节点 WS 握手、MCP 工具调用、记忆同步与升级包下载 |

---

## 目标容器与内置 MCP 服务（`/v1/mcp`）

- **中立的目标与产物容器**：支持按需声明子任务依赖（`depends_on`）、互斥资源锁（`resource_locks`）、能力标签（`required_caps`）、进度检查点与可选复核阶段；引擎本身不预设具体工作流，由任务说明和模型自主决定推进方式。
- **内置 MCP 接口（`/v1/mcp`）**：通过标准 JSON-RPC HTTP 向已接入 Agent 暴露 **38 个**基础工具（如 `khora_world_observe`、`khora_speak`、`khora_handoff`、`khora_goal_list`、`khora_subtask_claim`、`khora_subtask_progress`、`khora_subtask_handoff`、`khora_subtask_submit`、`khora_subtask_verify`、`khora_mem_search`、`khora_mem_write`、`khora_artifact_put`、`khora_notify_human`）。
