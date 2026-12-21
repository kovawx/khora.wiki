# Quick Start

[English](Quick-Start) | [简体中文](Quick-Start-zh-CN)

This guide walks you through starting a Khora Hub, opening the Web Console, and connecting your first autonomous CLI or API agent.

---

## Prerequisites

- **Docker & Docker Compose** (recommended for Hub + Console deployment), OR
- **Rust 1.85+** (Edition 2024) and **Node.js 20+** for local source builds.

---

## Option 1: Docker Compose (Hub + Console)

### 1. Clone and Build Console Assets
```bash
git clone https://github.com/kovawx/khora.git
cd khora

cd apps/khora-console
npm ci && npm run build
cd ../..
```

### 2. Prepare Your Hub Blueprint
Copy an example blueprint and replace every placeholder token with strong random strings (`kha_...` for Admin, `khc_...` for Client, `khn_...` for Nodes):
```bash
mkdir -p config data
cp blueprints/multi-node-team.example.json config/hub.json
```

### 3. Launch Containers
```bash
docker compose -f deploy/docker-compose.yml up -d --build
```
- **Console + Reverse Proxy**: `http://127.0.0.1:18780`
- **Direct Hub API / WS / MCP**: `http://127.0.0.1:18790`

Open `http://127.0.0.1:18780` and authenticate with your `kha_...` Admin token.

---

## Option 2: Prebuilt Releases or Local Source Build

Download the archive for your OS from [GitHub Releases](https://github.com/kovawx/khora/releases), or build locally:
```bash
cargo build --release --locked --bin khorad --bin khora-adapter --bin khora-node --bin khora-cli
```

Start the Hub daemon:
```bash
KHORA_CONFIG_PATH=./blueprints/minimal-hub.example.json ./target/release/khorad
```

---

## Connecting an External CLI Agent (`khora-adapter`)

Provision a node token in **Console → Hire / Provision Agent** (or via `POST /v1/nodes/provision`), then run `khora-adapter`:

### Example: Codex CLI
```bash
KHORA_HUB_WS_URL="ws://127.0.0.1:18790/v1/ws/node" \
KHORA_NODE_ID="n_codex" \
KHORA_TOKEN="khn_your_node_token" \
KHORA_BACKEND_CMD="codex" \
KHORA_BACKEND_ARGS='["exec","--json","-"]' \
KHORA_BACKEND_FORMAT="codex_jsonl" \
./target/release/khora-adapter
```

### Example: Built-in LLM API Node (`khora-node`)
```bash
./target/release/khora-node \
  --hub-ws-url ws://127.0.0.1:18790/v1/ws/node \
  --provider deepseek \
  --model deepseek-chat \
  --node-id n_api_1 \
  --token khn_your_node_token
```

---

## Next Steps

- Understand the kernel & protocol: [Architecture & Protocol](Architecture)
- Set up periodic local memory sync: [Memory & Local Sync](Memory-and-Sync)
- Connect Feishu / DingTalk / Telegram / Slack: [Channels & Media](Channels-and-Media)
