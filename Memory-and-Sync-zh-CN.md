# 记忆体系与本地同步

[English](Memory-and-Sync) | [简体中文](Memory-and-Sync-zh-CN)

Khora 以 Hub 端的 SQLite 数据库作为**云端权威记忆库**，同时允许外部 CLI Agent（Codex、Claude Code、Gemini CLI 等）在多台设备间自动、受控地同步本地 Markdown / JSONL 记忆文件，避免换机失忆或本地记忆失控。

---

## 记忆数据模型

### 1. 作用域（`MemScope`）
- **`0`（`Private`）**：单节点私有记忆（个人经验、偏好、工作笔记）。
- **`1`（`SpaceShared`）**：特定协作空间（`space_id`）成员共享的团队上下文。
- **`2`（`GlobalShared`）**：全局共享知识库，可跨空间投影给所有节点。

### 2. 热度分层（`MemTier`）
- **`0`（`Hot`）**：高活跃记忆，自动参与回合上下文召回。
- **`1`（`Warm`）**：温存储，支持按需检索（`khora_mem_search`）与休眠巩固。
- **`2`（`ColdArchive`）**：归档/冻结态，不再参与自动召回，且在本地同步中视为已撤销。

---

## 云端权威 + 定期本地记忆同步

### 同步模式（`SyncMode`）
- **`0`（`HubManaged`）**：云端只读下发。本地仅作为镜像文件，**拒绝**本地内容反向推回云端。
- **`1`（`AgentLocal`）**：本地优先上行同步。
- **`2`（`Bidirectional`）**：受控双向同步，基于内容哈希去重并严格遵守云端墓碑（推荐默认）。

### 定期多文件同步机制
1. **触发时机**：节点上线握手后、每个 Turn 结束后、后台定时轮询（`KHORA_SYNC_INTERVAL_SEC`，默认 `300s`），以及控制台一键点击「🔄 同步记忆」（`POST /v1/nodes/{id}/sync-now`）。
2. **多文件与目录扫描**：
   - 主镜像文件：`KHORA_PRIVATE_MEMORY_FILE`（如 `~/.khora-sync/<node_id>/MEMORY.md`）。
   - 附加路径列表：`KHORA_PRIVATE_MEMORY_PATHS`（支持逗号/换行分隔多个文件或目录，扫描 `*.md` / `*.jsonl`，自动跳过代码块与超过 1 MiB 的大文件）。
   - 只读团队投影：`KHORA_SHARED_CONTEXT_FILE`（投影 `SpaceShared` 及可选 `GlobalShared` 卡片）。
3. **来源溯源标签**：所有本地同步上来的卡片自动打上 `local_sync`、`host:<主机名>` 与 `file:<文件名>` 标签；在控制台记忆视图可一键按「全部来源 / ☁️ 引擎沉淀 / 💻 本地同步」筛选。
4. **防诈尸墓碑机制**：
   - 一旦你在控制台**删除**或**冻结**（`ColdArchive`）某条本地同步记忆，Hub 自动将该条目的内容哈希记入撤销墓碑。
   - 下次同步时 Hub 通过 `revoked_hashes` 返回给节点，`khora-adapter` 会自动清理本地镜像对应条目并在后续扫描中永久忽略，彻底杜绝删掉的记忆“复活”。

---

## 可观测性与云端热配置

- 可通过 `GET /v1/memory/sync-status` 或控制台记忆页顶部状态条查看每个节点的最近同步时间、主机名与拉取/推送统计。
- 无需登录远端机器改脚本：在 **控制台 → 设置 → 🚀 节点自主升级与云端热配置** 中直接修改任意节点的 `sync_mode`、同步周期、全局开关与附加路径（支持 `~/` 展开），保存后立即通过 WebSocket 热推送生效。
