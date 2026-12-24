# Real-World Scenarios & Patterns

[English](Real-World-Scenarios) | [简体中文](Real-World-Scenarios-zh-CN)

This page documents standard operational patterns in Khora based on a 3-node cross-platform engineering topology.

## Reference Fleet Topology

| Role | Host / Runtime | Dispatch Tier (`dispatch_weight`) | Responsibilities |
| :--- | :--- | :---: | :--- |
| **Node A (Builder)** | Windows workstation / local CLI | Primary (`> 50`) | Core code changes, local build cache reuse, native regression testing |
| **Node B (Reviewer)** | macOS host / local CLI | Primary (`> 50`) | Architecture review, independent verification, release checks |
| **Node C (Coordinator)** | Always-on box or cloud API | Passive (`<= 50`) | Status summaries, Q&A, idle memory curation; excluded from heavy build/coding subtasks |

---

## Pattern 1: Cross-Machine Failover + Memory-Guided Handoff

When a node holding uncommitted local edits fails mid-turn and triggers failover, Khora combines **long-term memory recall**, **shared artifacts**, and **peer messaging** to prevent duplicate edits and branch conflicts.

```mermaid
sequenceDiagram
    participant A as Node A (Windows)
    participant Hub as Khora Hub
    participant B as Node B (macOS)

    A--xHub: Turn interrupted during heavy build stage
    Hub->>B: Auto-failover dispatch + recalled memory slices
    B->>Hub: Reads shared artifacts (khora_artifact_get) and checks remote Git baseline
    Note over B: Matches memory rule: Node A exclusively holds<br/>uncommitted workspace; do not edit concurrently
    B->>A: Calls khora_speak with verified checkpoint to resume Node A
    A->>A: Resumes in original workspace with zero duplicate work or branch divergence
```

Mechanisms involved:
- Automatic subtask failover (`recover_subtask_after_turn_done` / `sweep_goal_boards`)
- Tiered memory recall + shared artifact store (`khora_artifact_put` / `khora_artifact_get`)
- Explicit peer coordination (`khora_speak`)
- Process-tree-aware build watchdog (prevents false `code=124` timeouts during long builds)

---

## Pattern 2: Unattended Goal DAG + Enforced Independent Verification

For scheduled sweeps, bug fixes, and pre-release pipelines:

1. **Dependency Progression**: Downstream integration/report subtasks remain `Pending` until all `depends_on` subtasks reach `Done`.
2. **Resource Locks**: Subtasks declaring the same `resource_locks` key serialize automatically to prevent workspace contention.
3. **Independent Verification (`Owner != Verifier`)**: Calling `khora_subtask_complete` moves a subtask to `InReview` and dispatches a distinct primary peer to validate the Commit SHA and evidence before `khora_subtask_verify` closes it.
4. **Conditional Reporting**: `khora_notify_human` pushes digests to IM only on actual changes, releases, or blockers; no-op runs stay silent.

---

## Pattern 3: Role Stratification & Low-Noise Memory Curation

- **Passive-Node Isolation**: Whenever a non-offboarded primary node (`weight > 50`) exists in a space, unassigned or failed-over subtasks bind explicitly to a primary worker and never leak via cost-based routing to lightweight nodes (`weight <= 50`).
- **Deduplicated Long-Term Memory**:
  - Configurable curation policy (designated model, designated node, or idle agent).
  - Curator prompt embeds top `existing_memories` to avoid rewriting known rules and explicitly excludes ephemeral ticket status, one-off SHAs, and node upgrade logs.
  - SQLite persistence strips `[Category]` prefixes and merges near-duplicates via lexical/CJK bigram similarity.

---

## Pattern 4: Non-Blocking Dual-Lane Concurrency & Graceful Drain

- **Dual-Lane Execution**: `khora-adapter` isolates `goal_subtask` / `goal_subtask_verify` turns in `BackgroundWorker` slots (`KHORA_MAX_BG_WORKERS`, default `2`) while keeping a dedicated `Interactive` lane open for human/peer queries (injecting active worker elapsed summaries into interactive turns).
- **Graceful Off-Work Handover (`drain`)**: Calling `POST /v1/nodes/{id}/drain` stops new dispatches, drains active work, and sends IM confirmation when safe to disconnect. On reconnect, Hub prunes leftover zombie turns using the node's authoritative `in_flight_turn_ids` snapshot.

---

## See Also

- [Vision & Goals](Vision-and-Goals)
- [Architecture & Protocol](Architecture)
- [Memory & Local Sync](Memory-and-Sync)
- [Channels & Media](Channels-and-Media)
