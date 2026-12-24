# 典型协作模式与场景

[English](Real-World-Scenarios) | [简体中文](Real-World-Scenarios-zh-CN)

本文记录 Khora 在跨设备多 Agent 团队中的典型编排模式与运行机制（基于 3 节点跨平台研发拓扑抽象）。

## 参考团队拓扑

| 节点角色 | 运行环境 | 权重定位 (`dispatch_weight`) | 职责边界 |
| :--- | :--- | :---: | :--- |
| **节点 A（研发构建）** | Windows 工作站 / 本地 CLI | 主力 (`> 50`) | 核心代码修改、本地构建缓存复用、原生回归测试 |
| **节点 B（架构验收）** | macOS 节点 / 本地 CLI | 主力 (`> 50`) | 架构审查、独立拉取验证、跨平台验收与发布核对 |
| **节点 C（轻量协管）** | 常驻主机或云端 API | 被动 (`<= 50`) | 状态摘要、日常问答、闲时记忆提纯；不承接重型开发/编译子任务 |

---

## 模式一：跨机故障转移 + 记忆驱动防冲突交接

当持有本地未提交修改的节点发生中断并触发故障转移时，Khora 通过**长期记忆召回 + 共享产物核对 + 节点间通信**避免跨机重复开发与分支冲突。

```mermaid
sequenceDiagram
    participant A as 节点 A (Windows)
    participant Hub as Khora Hub
    participant B as 节点 B (macOS)

    A--xHub: 重型编译阶段中断，回合异常退出
    Hub->>B: 触发自动故障转移 + 注入召回记忆
    B->>Hub: 读取共享产物 (khora_artifact_get) 并核对远端 Git 基线
    Note over B: 命中记忆规则：未提交现场独占于节点 A，<br/>禁止双端并发修改代码
    B->>A: 调用 khora_speak 交回已核对检查点并唤醒续跑
    A->>A: 在原工作区继续收尾，避免重复改写与分支分叉
```

涉及能力：
- 自动故障转移与回退队列（`sweep_goal_boards` / `recover_subtask_after_turn_done`）
- 长期记忆自动召回与共享产物库（`khora_artifact_put` / `khora_artifact_get`）
- 节点间显式协作通信（`khora_speak`）
- 进程树感知编译看门狗（从根源降低重型链接静默误杀概率）

---

## 模式二：无人值守 Goal DAG + 强制独立交叉验收

适用于定时巡检、缺陷修复与预发版构建流水线：

1. **依赖推进**：上游子任务全部进入 `Done` 后，下游集成/汇总子任务自动从 `Pending` 转为 `Ready`。
2. **互斥资源锁**：声明相同 `resource_locks` 的子任务自动串行，避免并发占用同一仓库或构建目录。
3. **强制独立验收**：执行者调用 `khora_subtask_complete` 后状态进入 `InReview`，Hub 强制路由给另一主力节点独立核验 Commit SHA 与测试证据，验收方调用 `khora_subtask_verify` 后闭环。
4. **条件通知**：仅在存在真实变更、发布或阻塞时通过 `khora_notify_human` 推送至 IM，无变动则静默完成。

---

## 模式三：角色权重分层与零风暴记忆提纯

- **被动节点保护**：只要空间内存在非下线的主力节点（`weight > 50`），无主或故障转移子任务均显式绑定主力节点，绝不通过低价通用路由泄漏至轻量节点（`weight <= 50`）。
- **低噪长期记忆**：
  - 后台提纯策略支持按指定模型、指定节点或闲时节点运行；
  - 提纯提示词注入目标节点现有热记忆 Top 摘要（`existing_memories`）对照去重，并显式过滤瞬时任务进度、单次 SHA 快照与节点升级日志；
  - SQLite 入库层对剥离 `[分类]` 后的摘要做词元/中文 bigram 相似度检测，自动合并强化近重复卡片。

---

## 模式四：非阻塞双通道执行与离岗优雅排空

- **双通道并发**：`khora-adapter` 将 `goal_subtask` / `goal_subtask_verify` 调度至隔离的 `BackgroundWorker` 槽（`KHORA_MAX_BG_WORKERS`，默认 `2`），保留独立 `Interactive` 通道即时响应人类 IM/控制台查询，并在交互上下文中自动附带当前活跃 Worker 耗时摘要。
- **离岗交接（`drain`）**：节点离线前调用 `POST /v1/nodes/{id}/drain` 停止接新单并排空在途任务，交接完成后发送 IM 确认通知；节点异常断线重连后，Hub 根据权威 `in_flight_turn_ids` 快照清理僵尸回合。

---

## 参见

- [项目愿景与设计目标](Vision-and-Goals-zh-CN)
- [核心架构与协议](Architecture-zh-CN)
- [记忆体系与本地同步](Memory-and-Sync-zh-CN)
- [多渠道交互与媒体中心](Channels-and-Media-zh-CN)
