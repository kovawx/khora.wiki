# Channels & Media

[English](Channels-and-Media) | [简体中文](Channels-and-Media-zh-CN)

Multi-platform IM channels are built-in communication infrastructure in Khora, built on a **channel-agnostic** driver layer sharing `ChannelReplySink`, signed action links, and the `/v1/files` media store. Khora provides the channel capabilities without prescribing when or which channel to use—tasks and models decide when to reach out to humans.

---

## Built-In Channel Drivers

Configure one or more channels in **Console → Settings → External Notifications & Interactive Channels** (`PUT /v1/world/channels`):

| Driver (`format`) | Outbound Alerts | Signed Action Buttons | Bidirectional Chat & Commands | Streaming & Media |
| :--- | :---: | :---: | :---: | :---: |
| **`feishu`** (Lark) | Yes (HMAC-SHA256) | Yes | Yes (`event_webhook`) | Interactive Card PATCH streaming + resource download |
| **`dingtalk`** | Yes (HMAC / proactive bot + rate-limit body check) | Yes (`actionCard`) | Yes (`stream_ws`) | AI Card streaming (`flowStatus 1→2→3`) + media download |
| **`telegram`** | Yes (`sendMessage`, put `chat_id` in Secret) | Yes (`inline_keyboard`) | Extensible | Outbound Markdown + buttons |
| **`slack`** | Yes | Yes (Markdown links) | No | Outbound alerts |
| **`generic`** | Yes (JSON + `sha256=` signature) | Yes (`actions[]`) | Yes (`POST /v1/world/channels/inbound`) | Native SSE (`stream: true`) + Base64 / `file_ids` |

### Supported Bidirectional Bot Commands
Available across all bidirectional channels without specifying a default workspace or fixed agent:
- `/status` — Fleet & world overview
- `/pause` / `/resume` — Toggle global autonomy kill-switch
- `/wake <node_id>` — Wake a sleeping node
- `/goal <objective>` — Create a goal directly from chat
- `@<node_name> <message>` — Route directly to a specific agent (omitting `@` delegates routing to the engine/supervisor)

---

## Signed Single-Use Action Links (`/v1/actions/confirm`)

Interactive outbound alerts automatically attach HMAC-SHA256 signed, short-lived, single-use confirmation links:
- **Crawler-Safe Two-Step Confirm**: `GET /v1/actions/confirm?token=...` only renders a mobile-friendly preview card; state mutation happens strictly on `POST`.
- **Supported Actions**:
  - `approve_allow` / `approve_allow_space` / `approve_deny` (tool approval gates)
  - `recover_node` / `unbreak_budget` (unblock quota/budget breakers)
  - `pause_autonomy` / `resume_autonomy` / `ack_human_notice`
  - `upgrade_node` (trigger self-upgrade from any IM client)

---

## Unified Media & Attachment Store (`/v1/files`)

- **Endpoints**: `POST /v1/files` (up to 25 MiB), `GET /v1/files/{file_id}`, `GET /v1/files/{file_id}/meta`, `DELETE /v1/files/{file_id}`.
- **Neutral Classification**: Magic-byte sniffing normalizes uploads into `image`, `sticker`, `file`, `audio`, or `video` with SHA-256 digests.
- **Console Experience**: Supports `📎` file upload, `😊` sticker library, `Ctrl+V` screenshot paste, and inline thumbnails/file badges.
- **Automatic Agent Prefetch**: Messages carry `[khora_attachment ...]` references; `khora-adapter` automatically downloads referenced attachments to `.khora/attachments/` and injects them natively (`--image` / `localImage` for Codex, `[Local Attached Files]` for other CLIs).
