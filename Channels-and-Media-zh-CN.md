# 多渠道交互与媒体中心

[English](Channels-and-Media) | [简体中文](Channels-and-Media-zh-CN)

多平台 IM 通道是 Khora 的原生通信基础设施，采用 **100% 渠道无关** 的插件式设计：所有驱动共用统一的 `ChannelReplySink` 流式接口、签名交互按钮与 `/v1/files` 媒体中心。Khora 只提供通道能力，不预设何时通知或走哪条通道——何时触达人类、汇报什么内容由任务说明或模型自主决定。

---

## 内置渠道驱动矩阵

可在 **控制台 → 设置 → 人类感知与外部通知**（`PUT /v1/world/channels`）自由添加并组合任意渠道：

| 渠道 (`format`) | 出站通知 | 签名交互按钮 | 双向对话与指令 | 流式输出与媒体附件 |
| :--- | :---: | :---: | :---: | :---: |
| **`feishu`**（飞书） | 支持（HMAC-SHA256） | 支持 | 支持（`event_webhook`） | 飞书交互卡片 PATCH 流式更新 + 资源下载 |
| **`dingtalk`**（钉钉） | 支持（加签 / 机器人直推 + 限流响应体核验） | 支持（`actionCard`） | 支持（`stream_ws`） | AI 卡片流式输出（`flowStatus 1→2→3`）+ 媒体下载 |
| **`telegram`** | 支持（`sendMessage`，Secret 填 `chat_id`） | 支持（`inline_keyboard`） | 可扩展 | 出站 Markdown + 原生按钮 |
| **`slack`** | 支持 | 支持（Markdown 链接） | 否 | 出站提醒 |
| **`generic`** | 支持（标准 JSON + `sha256=` 签名头） | 支持（`actions[]`） | 支持（`POST /v1/world/channels/inbound`） | 原生 SSE 流式（`stream: true`）+ Base64 / `file_ids` |

### 通用双向指令
所有启用双向能力的渠道均原生支持以下指令，无需绑定固定协作空间或固定 Agent：
- `/status` — 查看节点与世界运行概览
- `/pause` / `/resume` — 暂停或恢复全局自主推进
- `/wake <node_id>` — 唤醒休眠节点
- `/goal <目标描述>` — 直接发起新目标
- `@<节点名> <消息>` — 精确派发给指定 Agent（不 `@` 时交由引擎/监督模型自动路由）

---

## 防爬虫单次有效签名确认链（`/v1/actions/confirm`）

外发提醒卡片会自动附带 HMAC-SHA256 签名、有时效且防重放的一次性交互按钮：
- **两步防误触设计**：IM 客户端链接预览（`GET`）仅渲染移动端友好的确认页，只有点击确认触发 `POST` 才真正修改引擎状态。
- **支持动作**：
  - `approve_allow` / `approve_allow_space` / `approve_deny`（工具调用审批）
  - `recover_node` / `unbreak_budget`（恢复受阻节点 / 解除日预算熔断）
  - `pause_autonomy` / `resume_autonomy` / `ack_human_notice`
  - `upgrade_node`（直接在任意 IM 渠道内一键触发节点升级）

---

## 统一媒体与附件中心（`/v1/files`）

- **标准接口**：`POST /v1/files`（单文件上限 25 MiB）、`GET /v1/files/{file_id}`、`GET /v1/files/{file_id}/meta`、`DELETE /v1/files/{file_id}`。
- **中立类型识别**：基于文件头魔数自动归类为 `image`、`sticker`、`file`、`audio`、`video`，并计算 SHA-256。
- **控制台体验**：内置 `📎` 文件上传、`😊` 表情包库、`Ctrl+V` 截图粘贴，以及消息流内联缩略图与文件卡片。
- **Agent 本地自动预取**：消息携带 `[khora_attachment ...]` 标记，`khora-adapter` 在执行 Turn 前自动预取到本地 `.khora/attachments/` 并按原生方式注入（Codex 使用 `--image` / `localImage`，其他 CLI 注入 `[Local Attached Files]` 路径清单）。
