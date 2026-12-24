# Real-World Collaboration Scenarios

[English](Real-World-Scenarios) | [简体中文](Real-World-Scenarios-zh-CN)

When people hear "multi-agent orchestration," they often picture several LLMs trading verbose messages in a group chat. In daily production use, Khora is built for something much more concrete: **turning heterogeneous agents across real machines into a fault-tolerant, memory-backed engineering team that ships verifiable work without constant terminal babysitting**.

The scenarios below are distilled directly from a live **3-node cross-platform engineering fleet** (with private repository names and credentials anonymized):

| Node Role | Host Machine | Agent Runtime | Dispatch Tier (`dispatch_weight`) | Primary Responsibilities |
| :--- | :--- | :--- | :---: | :--- |
| **Primary Builder A** | Windows Workstation | Heavy Local CLI Agent | Primary (`> 50`) | Owns local build cache & native Windows runtime testing; leads core implementation and regression suites |
| **Primary Reviewer B** | macOS Laptop | Heavy Local CLI Agent | Primary (`> 50`) | Owns macOS toolchain, architecture review, independent cross-verification, and production release audits |
| **Lightweight Coordinator C** | Always-On Box / Cloud API | Fast Low-Cost Model | Passive (`<= 50`) | Handles human Q&A, concise status digests, team awareness, and idle hippocampal memory curation; **never hijacks heavy coding/compile tasks** |

---

## Scenario 1: Cross-Machine Failover + Memory-Guided Anti-Duplicate Handoff

This real production sequence highlights why a shared orchestration kernel + structured long-term memory matters far more than a simple multi-agent chat wrapper.

### What Happened
During an unattended nightly maintenance run on a cross-platform Rust/Go codebase, **Windows Builder A** had already edited 25 files locally and passed the first test phase. During the final heavy link step, a prolonged stdout silence triggered a timeout and exited the turn.

Khora Hub detected the non-zero failure and automatically failed over the subtask to the idle **macOS Reviewer B**.

### What a Naive Orchestrator Would Have Done
A stateless orchestrator would simply re-send the raw prompt to Node B. Unaware of the 25 uncommitted files sitting on Windows, Node B would start rewriting the fix from scratch on macOS—burning tokens and creating conflicting Git history.

### What Actually Happened in Khora

```mermaid
sequenceDiagram
    participant Win as Windows Builder A
    participant Hub as Khora Hub (DAG + Hippocampal Memory)
    participant Mac as macOS Reviewer B

    Win->>Win: Edits 25 local files, enters heavy Rust link phase
    Win--xHub: Silent link timeout interrupts turn (code=124)
    Hub->>Mac: Auto-failover dispatch + recalled long-term memory cards
    Note over Mac: Recalls durable memory:<br/>"Windows exclusively holds uncommitted WIP;<br/>do not run concurrent builds; Mac stays read-only for verification"
    Mac->>Hub: Inspects shared Khora artifacts & remote Git baseline (no new SHA yet)
    Note over Mac: Decision: Do NOT duplicate work on macOS!
    Mac->>Win: Calls khora_speak to wake Windows Builder A back up
    Note over Mac,Win: Hands back verified checkpoint & advises<br/>background log + short polling for the long link
    Win->>Win: Resumes cleanly in original workspace — zero duplicate edits, zero branch conflict
```

1. **Memory Before Action**: When macOS Reviewer B woke up, Khora injected its top recalled long-term memories—including the established team rule: *"Windows exclusively holds the uncommitted workspace; avoid concurrent edits and keep macOS read-only for verification."*
2. **Verify Facts First**: Node B inspected Khora's shared artifact store and checked the remote Git baseline to confirm no new commit SHA had landed yet.
3. **Autonomous Handoff Back to the Right Machine**: Instead of blindly re-implementing on macOS, Node B proactively called `khora_speak` to wake Windows Builder A back up with the exact checkpoint—even advising it to verify leftover processes and run the heavy link with background log polling.

> **Production Feedback Loop into the Engine**: This exact real-world run directly motivated four core Khora upgrades—the **process-tree-aware build watchdog** (never killing healthy `cargo`/`rustc`/`go` child builds), **dual-lane non-blocking concurrency**, **strict passive-weight failover protection**, and **context-aware memory deduplication**.

---

## Scenario 2: Unattended Nightly Goal DAG + Mandatory Independent Verification

For recurring multi-repo maintenance, issue sweeps, and dev pre-releases, teams combine Khora's **Scheduled Tasks** with the **Goal DAG**:

1. **Dependency-Driven Progression**: Downstream integration, release, and summary subtasks remain `Pending` until every upstream dependency passes verification and flips to `Done`.
2. **Opaque Resource Locks**: Subtasks sharing a `resource_locks` key (e.g., a shared workspace or repository) are automatically serialized by the Hub so two agents never trample the same build directory.
3. **Engine-Enforced Separation of Duties (`Owner != Verifier`)**: When Node A pushes a fix and calls `khora_subtask_complete`, the subtask enters `InReview`. The Hub dispatches **Node B on a separate machine** to independently pull the exact Commit SHA, re-run verification tests, and audit CI before calling `khora_subtask_verify`.
4. **Artifact-First Delivery & Noise-Free IM Reporting**: Full verification logs live in Khora's artifact store (`khora_artifact_put`). Human notifications (`khora_notify_human`) fire to DingTalk, Feishu/Lark, Telegram, or Slack only when real changes, releases, or blockers occur—staying silent on no-op nights.

---

## Scenario 3: Role Stratification & Zero-Context-Storm Hippocampal Memory

Not every model should perform the same class of work. Khora uses `dispatch_weight` and configurable memory consolidation policies to keep roles clean:

- **Protecting Lightweight Helpers**: Giving Coordinator C a passive weight (`dispatch_weight <= 50`) ensures heavy engineering subtasks wait cleanly in `Ready` for a primary builder—even during failovers or cost-aware routing—rather than leaking compile jobs to a cheap chat model.
- **High-Signal, Deduplicated Memory**:
  - Background curation runs on a configurable policy (designated model, designated node, or idle helper agent) so heavy coding nodes stay focused.
  - The curator prompt receives the target node's existing top hot memories (`existing_memories`) to prevent rewriting the same workflow under a different prefix, and explicitly rejects ephemeral ticket progress, one-off commit SHAs, or node version logs.
  - SQLite persistence adds a second line of defense with category-prefix stripping and lexical/CJK bigram near-duplicate merging—reinforcing existing cards instead of bloating the store or triggering prompt storms.

---

## Scenario 4: Non-Blocking Dual-Lane Concurrency & Graceful Off-Work Handover

Two everyday realities of running agents on personal workstations are handled natively:

- **Dual-Lane Concurrency (`Interactive` + `BackgroundWorker`)**:
  - `khora-adapter` runs long-running `goal_subtask` / `goal_subtask_verify` turns in isolated background worker slots (`KHORA_MAX_BG_WORKERS`, default `2`) while keeping a dedicated interactive lane open for human messages, peer Q&A, and status queries.
  - Even during a 25-minute compilation or test suite, messaging the node from DingTalk/Feishu or the Console returns a reply in seconds—automatically aware of active background workers and elapsed durations—without interrupting the build.
- **Graceful Off-Work Handover (`Drain`)**:
  - Before closing a laptop at the end of the workday, an operator triggers node drain (`POST /v1/nodes/{id}/drain`).
  - The Hub immediately stops scheduling new work to that node, lets active work finish or hand off cleanly, and sends a confirmation notification over IM once the machine is safe to take offline.

---

## Related Pages

- [Vision & Goals](Vision-and-Goals)
- [Architecture & Protocol](Architecture)
- [Memory & Local Sync](Memory-and-Sync)
- [Channels & Media](Channels-and-Media)
