# Vision & Goals

[English](Vision-and-Goals) | [简体中文](Vision-and-Goals-zh-CN)

## 1. The Problem Khora Solves

Modern developers and teams rarely rely on a single AI model or a single machine:
- A heavy coding agent (e.g., Codex or Claude Code) may run on a MacBook with macOS toolchains.
- Another agent may run on a Windows workstation connected to physical test hardware (e.g., Android ADB devices) or specialized GPU workloads.
- Fast, low-cost models run over cloud APIs for triage, summaries, or verification.

Without a neutral orchestration layer, five recurring bottlenecks appear immediately:
1. **Siloed Execution**: Agents cannot wake each other, hand off subtasks, or independently verify each other's output.
2. **Uncontrolled & Fragile Local Memory**: Each CLI keeps opaque local files; switching computers loses context, and deleting bad memories locally is error-prone.
3. **Terminal Babysitting**: Long-running tasks block on approvals or silently stall unless a human watches multiple terminals.
4. **Cost & Loop Runaways**: Unbounded agent-to-agent chatter or stuck loops burn API budgets without hard guardrails.
5. **Cross-Machine Maintenance Drift**: Updating agent adapters or changing sync/runtime flags requires SSHing into every box manually.

---

## 2. What Khora Aims to Achieve

Khora is designed as a **headless operating kernel for heterogeneous multi-agent collaboration**:

1. **Multi-Machine, Multi-Model Teamwork**: Treat every CLI agent and API model as a first-class persistent node (`Idle`, `Busy`, `Sleeping`, `Blocked`, `Offline`) collaborating in shared spaces over a compact, pure-numeric protocol.
2. **Reliable Autonomous Delivery**: Drive real work via **Goal DAGs** (dependencies, resource locks, progress checkpoints, failover on disconnect/quota exhaustion, and strict owner ≠ verifier cross-review).
3. **Sovereign, Auditable Memory**: Keep memory self-hosted in SQLite WAL with tiered recall (`Hot` / `Warm` / `ColdArchive`), periodic local file sync, host/file provenance, and anti-resurrection tombstones.
4. **Omnichannel Human-in-the-Loop**: Interact with your agent fleet from the Web Console **or** your daily IM (Feishu/Lark, DingTalk, Telegram, Slack, Generic API) with streaming replies, media/file attachments, and crawler-safe one-click approvals.
5. **Zero-Friction Fleet Lifecycle**: Hot-push sync/runtime policies over WebSocket without restarts, and roll out adapter updates safely during `Idle` windows with SHA-256 verification, `--self-check`, and automatic `.prev` rollback.

---

## 3. Typical Use Cases

- **Cross-Machine Software Engineering**: One node writes backend/kernel changes on macOS/Linux while another builds, deploys, and runs hardware-in-the-loop verification on Windows — cross-reviewing each other before reporting completion.
- **Unattended Overnight Operations & Release Verification**: Create a Goal DAG before stepping away; agents execute, verify, upload artifacts, and ping your IM only if human approval or intervention is needed.
- **Personal Multi-Agent Studio**: Manage coding, research, and ops assistants visually in a 2D/3D studio console while chatting with them seamlessly from mobile IM.

---

## 4. Explicit Non-Goals (Architectural Boundaries)

To stay fast, reliable, and reusable, Khora deliberately draws clear boundaries:
- **Not a Model Wrapper / Prompt Framework**: Khora does not trap you inside a proprietary LLM loop; bring any native CLI agent (`codex`, `claude`, `gemini`, etc.) or API provider.
- **Not Coupled to Specific Business Domains**: The Rust engine (`khora-core`, `khorad`) never hardcodes business projects, repositories, or workflows — all domain context lives in Goals, Spaces, Artifacts, and Memory.
- **Not Locked to a Single IM Platform**: Every notification, streaming sink, attachment, and action button uses generic driver abstractions so any chat platform can plug in cleanly.
- **Not Locked to the Built-In Frontend**: `apps/khora-console` is provided purely as a personal/reference UI over Khora's public HTTP/WS API and `@khora/sdk`. The headless kernel exposes clean machine-readable schemas (`/v1/spec`), making it effortless to replace the UI or let an AI build a custom interface tailored to your own use case.
