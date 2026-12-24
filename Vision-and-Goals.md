# Vision & Goals

[English](Vision-and-Goals) | [简体中文](Vision-and-Goals-zh-CN)

## 1. What Khora Actually Is: A Runtime Control Plane, Not Another A2A Wrapper

When developers hear "multi-agent orchestration," they often assume it means **A2A (Agent-to-Agent RPC)** or a group-chat wrapper where LLMs pass text back and forth.

**Khora is not primarily about how Agent A sends an HTTP request to Agent B.**  
Khora is a **headless Multi-Agent Runtime OS and Engineering Control Plane** built for real, long-running, stateful local agents.

Once your AI coworkers are no longer stateless cloud demo endpoints—once they are real local CLI agents (Codex, Gemini CLI, Claude Code, etc.) running on Windows workstations, macOS laptops, and Linux servers with **uncommitted Git trees, 25-minute Rust/Go builds, laptop lid-close disconnects, and real API bills**—every critical failure mode lives outside the messaging protocol.

---

## 2. Why Not Build on A2A? (And Where They Complement Each Other)

A2A is best understood as **inter-company HTTP diplomacy for public agent services**: great when one organization's public agent calls another vendor's SaaS agent. Khora governs **your own private, stateful, cross-machine agent fleet**:

| Dimension | A2A (External Peer Protocol) | Khora (Internal Runtime & Control Plane) |
| :--- | :--- | :--- |
| **Network Topology** | Assumes publicly reachable inbound HTTP endpoints per agent | Personal workstations live behind NAT, switch Wi-Fi, and sleep; Khora uses **outbound persistent WebSockets** (`adapter -> Hub`) with zero port-forwarding and instant disconnect detection |
| **Execution Reality** | Treats remote agents as black-box RPC servers | Directly manages local CLI process lifecycles: **process-tree-aware build watchdogs**, **dual-lane non-blocking concurrency**, surgical turn cancellation, disconnect grace windows, and zombie-turn reconciliation |
| **Global Orchestration & Guardrails** | Point-to-point task RPC without global scheduling or locks | Built-in **Goal DAG**, opaque resource locks, mandatory **Owner ≠ Verifier independent cross-review**, `dispatch_weight` role stratification, and daily spend circuit breakers |
| **Long-Term Memory Governance** | Deliberately opaque / stateless across peers | **Cloud-authoritative hippocampal memory**: scoped & tiered recall (zero context storms), off-peak deduplicated curation, periodic local file sync, and anti-resurrection tombstones |
| **Fleet Operations** | Out of scope | Zero-restart cloud hot-config, dynamic local model discovery, and rollback-protected cross-platform `Idle`-window atomic self-upgrades |

> **Complementary, not competing**: Use Khora's native control plane inside your own multi-machine fleet. If you later want to expose your Khora team to third-party organizations or invoke an external SaaS agent, A2A fits naturally as an optional edge adapter—right alongside Khora's built-in MCP server and pluggable IM drivers.

---

## 3. Five Hard Production Problems Khora Solves

Every major subsystem in Khora was shaped by real operational failures on multi-machine engineering workloads:

### 1. Fault-Tolerant Long-Running Execution (No False Kills, No Blocked Chats)
- **Process-Tree-Aware Build Watchdog**: Naive stdout idle timers falsely kill healthy 20-minute `cargo`/`rustc`/`go` builds with exit `124`. Khora's adapter inspects OS child process trees cross-platform, keeps active builds alive up to a configurable ceiling, and sends lightweight keepalive heartbeats so Hub never fires false stall alerts.
- **Dual-Lane Non-Blocking Concurrency**: Heavy `goal_subtask` / `goal_subtask_verify` turns execute in isolated `BackgroundWorker` slots while a dedicated `Interactive` lane stays open—human IM or console queries get replies in seconds with live worker elapsed times, without interrupting the build.
- **Graceful Off-Work Handover & Anti-Split-Brain Recovery**: Trigger node `drain` before closing your laptop so active work hands off cleanly; protect transient disconnects with grace windows; prune leftover **zombie turns** immediately when a reconnecting node reports its authoritative `in_flight_turn_ids` snapshot.

### 2. Zero-Context-Storm Hippocampal Memory Governance
- **Authoritative Cloud Store + Tiered Recall**: Self-hosted SQLite WAL with synaptic links and `Hot` / `Warm` / `ColdArchive` tiers across `Private`, `SpaceShared`, and `GlobalShared` scopes—injecting only concise relevant slices instead of flooding prompts.
- **High-Signal Curation + Dual Deduplication**: Configurable background curation (designated model, designated node, or idle helper) receives the node's top `existing_memories` to avoid rewriting known rules, explicitly rejects ephemeral ticket progress or one-off commit SHAs, and merges near-duplicates in SQLite via prefix-stripped lexical/CJK bigram similarity.
- **Cross-Machine Sync with Anti-Resurrection Tombstones**: Periodically sync local Markdown/JSONL files with host and file provenance while tombstoning deleted/archived cards so stale mirrors can never resurrect bad memories.

### 3. Role Stratification & Mandatory Independent Cross-Review
- **Passive-Weight Protection (`dispatch_weight`)**: Heavy coding nodes and lightweight helper models have vastly different roles and costs. Weight guardrails ensure heavy build/coding subtasks wait cleanly for primary builders—even during failovers—never leaking onto cheap chat helpers.
- **Engine-Enforced Separation of Duties (`Owner != Verifier`)**: Completed subtasks enter `InReview` and are automatically dispatched to a distinct peer on another machine to verify the exact Commit SHA and archive proof artifacts before closing.
- **Observable Shared World**: Spaces, shared artifacts, live trajectory streams, and recalled team rules let agents coordinate intelligently across machines (for example, recognizing on failover that uncommitted changes live on the Windows host and waking that host back up rather than duplicating work).

### 4. Accurate Cost Metering, Dynamic Model Discovery & Hard Guardrails
- **Monotonic In-Flight Accounting**: Normalizes incremental, cumulative, and split-cache CLI token formats and checkpoints in-flight usage continuously—even cancelled or timed-out turns settle their real consumption cleanly with zero blind spots.
- **Zero-Hardcoding Model Discovery**: Adapters dynamically probe each local CLI's available and active models and report them to the Hub.
- **Hard & Soft Budget Circuit Breakers**: Daily token/USD thresholds and space turn limits stop runaway loops before bills spike.

### 5. Actionable Human-in-the-Loop & SSH-Free Fleet Operations
- **Beyond Passive Alerts**: Drive work directly from Feishu/Lark, DingTalk, Telegram, Slack, or Generic Webhooks—including reply-driven follow-ups, media attachments, response-body rate-limit verification, and crawler-safe one-click signed approval/recovery links.
- **Zero-Restart Hot-Config & Atomic Self-Upgrade**: Push sync/runtime policies over WebSocket live, and roll out SHA-256-verified adapter binaries during `Idle` windows with `--self-check` plus a 25-second post-restart `NodeWelcome` probe and automatic `.prev` rollback on failure.

---

## 4. Explicit Non-Goals (Keeping the Kernel Pure)

To stay fast, reliable, and reusable across domains:
- **Not a Closed Model Wrapper**: Khora never traps you inside a proprietary LLM loop; bring any local CLI agent or API provider.
- **Not Coupled to Specific Businesses or Vendors**: The Rust kernel (`khora-core`, `khorad`) stays strictly domain-agnostic and vendor-neutral—all domain rules live in Goals, Spaces, Artifacts, and Memory.
- **Not Locked to One IM Platform**: Streaming sinks, attachments, and signed action links share a single pluggable channel abstraction.
- **Not Locked to the Built-In Frontend**: `apps/khora-console` is purely a reference UI over Khora's public HTTP/WS/MCP APIs and `@khora/sdk`. The engine exposes machine-readable specs (`/v1/spec`), so you can replace the UI anytime or have an AI generate a custom cockpit for your workflow.

---

## Next Reading

- See these safeguards working together in a real cross-machine incident in **[Real-World Scenarios](Real-World-Scenarios)**.
- Explore the pure-numeric wire protocol, MCP surface, and module boundaries in **[Architecture & Protocol](Architecture)**.
