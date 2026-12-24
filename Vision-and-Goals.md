# Vision & Goals

[English](Vision-and-Goals) | [简体中文](Vision-and-Goals-zh-CN)

## Positioning

Khora is a **headless Multi-Agent Runtime and Control Plane** for cross-machine, long-running local agents. It unifies heterogeneous CLI agents and cloud models under one state machine, Goal DAG scheduler, memory governance layer, and fleet operations plane.

---

## Target Problems & Engine Mechanisms

| Domain | Problem | Khora Mechanism |
| :--- | :--- | :--- |
| **Long-Running Local Execution** | Naive stdout idle timeouts kill healthy builds (`code=124`); background builds block interactive chat; disconnects leave zombie turns locking the board | Cross-platform process-tree build watchdog; `Interactive` + `BackgroundWorker` dual-lane concurrency; disconnect grace window; authoritative reconnect zombie-turn pruning; graceful `drain` handover |
| **Memory Governance** | Cross-machine amnesia; raw logs/task JSON polluting memory; duplicate cards causing prompt bloat | Cloud-authoritative SQLite WAL; `Hot`/`Warm`/`ColdArchive` tiered recall; background curation with `existing_memories` dedup + SQLite fuzzy near-duplicate merge; periodic local file sync with anti-resurrection tombstones |
| **Scheduling & Quality** | Lightweight/cheap models hijacking heavy build tasks; single-agent self-approval; concurrent edits on the same repo | `dispatch_weight` role stratification (passive-node protection); Goal DAG dependencies + opaque `resource_locks`; enforced `Owner != Verifier` cross-review |
| **Cost & Model Governance** | Cancelled/timed-out turns dropping spend data; hardcoded vendor model lists drifting; retry loops burning budgets | Cross-CLI monotonic in-flight token/USD metering with cancel settlement; dynamic local model discovery; daily soft-alert and hard-cutoff circuit breakers |
| **Remote Control & Fleet Ops** | One-way IM alerts only; manual SSH required for config changes and adapter upgrades | Bidirectional IM channels with response-body rate-limit checks and one-time signed actions; zero-restart WS hot-config; `Idle`-window SHA-256 atomic self-upgrade with 25s health probe & rollback |

---

## Scope Boundary: Khora vs. A2A

Khora does not use A2A (Agent-to-Agent HTTP/JSON-RPC) as its internal transport; the two operate at distinct layers:

| Aspect | A2A (External Peer Interop) | Khora (Internal Runtime Control Plane) |
| :--- | :--- | :--- |
| **Network Model** | Publicly reachable inbound HTTP/SSE agent endpoints | NAT-friendly outbound persistent WebSockets (`khora-adapter -> Hub`) for moving/sleeping workstations |
| **Control Granularity** | Task-level point-to-point RPC (opaque remote agent) | Node FSM, local child process trees, dual-lane concurrency, hot-config, atomic binary upgrades |
| **Global Primitives** | No built-in DAG scheduler, shared memory, or spend ledger | Built-in Goal DAG, resource locks, independent verification, hippocampal memory, unified metering |
| **Integration Role** | Optional edge adapter for calling/exposing external third-party agents | Primary orchestration and ops plane for your own multi-machine fleet |

---

## Non-Goals

- **Not a closed LLM loop framework**: Does not wrap or replace external CLI agent internals.
- **No domain or vendor hardcoding**: Rust core crates (`khora-core`, `khorad`) stay domain-agnostic and vendor-neutral.
- **No single-IM lock-in**: Notifications, streaming replies, attachments, and signed actions share a pluggable driver abstraction.
- **No UI lock-in**: `apps/khora-console` is a reference frontend built on public HTTP/WS/MCP APIs and `@khora/sdk`; `/v1/spec` supports custom or AI-generated frontends.

---

## See Also

- [Real-World Scenarios](Real-World-Scenarios)
- [Architecture & Protocol](Architecture)
- [Memory & Local Sync](Memory-and-Sync)
- [Self-Upgrade & Operations](Self-Upgrade-and-Operations)
