# Vision & Goals

[English](Vision-and-Goals) | [简体中文](Vision-and-Goals-zh-CN)

## Overview

Khora is a headless multi-agent collaboration substrate written in Rust.

It provides cross-machine connectivity, basic collaboration boundaries, goal and artifact storage, long-term memory, and multi-platform IM channels so AI agents running on different computers can work together autonomously. Khora does not dictate how tasks are split, what workflow to follow, or when to notify humans; those decisions belong to the task definition and the models themselves.

---

## Background

When working with multiple computers and AI tools (for example, Codex on a Mac, Gemini or Claude on Windows, and a lightweight cloud model), the bottleneck quickly shifts from model capability to human attention. You end up switching windows, copying context back and forth, and checking progress manually.

Standalone CLIs and remote-control tools still rely on a human driving each session, while hardcoded workflow frameworks break down whenever requirements or personal habits change.

Khora's goal is straightforward: free up human attention, leave workflows and judgment to the models, and stop forcing humans to sit in the middle relaying messages between AI tools.

---

## Design Principles

### Zero Orchestration, No Preset Workflows
Khora ships with no hardcoded workflow templates and enforces no fixed review or execution steps. Every user's habits and domain requirements differ; how tasks are broken down and how agents coordinate is defined by the task itself and decided by the models.

### Boundaries Only, Independent of Model Evolution
Khora does not control how fast models improve and does not restrict which models you use. Your own machines and models do the real work. The engine handles only basic collaboration order: node presence and busy states, mutual-exclusion resource locks, graceful handovers, and budget/approval guards.

### Native Devices, No Central Leader
There is no hardcoded commander model and no need to take over another machine over SSH. Each agent stays on its native computer using its own toolchain, cache, and subscription, coming online or offline anytime and dividing work naturally by capability and availability.

### Memory for Collaboration and Self-Growth
Memory in Khora serves two purposes: giving agents across machines and staggered schedules a shared factual baseline, and accumulating lessons from real deliveries so models gradually adapt to your codebase and habits without waiting for retraining.

### IM Channels Without Hardcoded Notification Policies
Multi-platform IM drivers (Feishu/Lark, DingTalk, Telegram, Slack, Generic Webhooks) are built-in communication infrastructure. Khora does not prescribe when to message a human or which channel to use; tasks and models decide when human input or reporting is needed.

---

## What Khora Provides

- **Cross-Machine Node Connectivity & Basic Rules**: Unified lifecycle states, shared spaces, resource locks, graceful drain handovers, and budget/approval guards for CLI agents and cloud models.
- **Neutral Goal & Artifact Storage**: Project goals, scheduled tasks, and shared artifacts to align on objectives and deliverables without constraining intermediate steps.
- **Tiered Memory & Sync**: Cloud-hosted private/shared memory, on-demand recall, background deduplicated curation, and periodic local file sync.
- **Bidirectional IM Channels & Reference Console**: Native multi-platform IM capabilities (chat, attachments, signed action links) paired with an optional, fully decoupled Web Console.

---

## Non-Goals

- Not a hardcoded workflow pipeline or opinionated Agent Harness.
- Not a chatroom toy for agents trading freeform messages.
- Not a replacement for native CLIs or model runtimes; connect existing tools directly.
- No domain-specific checks, monitoring, or business logic inside the Rust kernel.
- No lock-in to the built-in frontend or any single IM platform; all protocols are open and replaceable.
