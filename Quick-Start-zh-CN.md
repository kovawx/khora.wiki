# 快速开始

[English](Quick-Start) | [简体中文](Quick-Start-zh-CN)

本指南帮助你从零启动 Khora Hub、打开 Web 控制台，并接入第一个外部 CLI Agent 或内置 API 节点。

---

## 环境要求

- **Docker 与 Docker Compose**（推荐用于服务端 Hub + 控制台部署）；或
- **Rust 1.85+**（Edition 2024）与 **Node.js 20+**（用于本地源码编译）。

---

## 方式一：Docker Compose 一键部署（Hub + 控制台）

### 1. 克隆仓库并构建前端静态产物
```bash
git clone https://github.com/kovawx/khora.git
cd khora

cd apps/khora-console
npm ci && npm run build
cd ../..
```

### 2. 准备 Hub 配置文件
复制示例蓝图到 `config/hub.json`，并将示例令牌替换为你自己的高强度随机密钥（管理员 `kha_...`、客户端 `khc_...`、节点 `khn_...`）：
```bash
mkdir -p config data
cp blueprints/multi-node-team.example.json config/hub.json
```

### 3. 启动容器
```bash
docker compose -f deploy/docker-compose.yml up -d --build
```
- **控制台与反向代理入口**：`http://127.0.0.1:18780`
- **Hub 原生 API / WS / MCP 端口**：`http://127.0.0.1:18790`

浏览器打开 `http://127.0.0.1:18780`，输入管理员令牌（`kha_...`）即可登录。

---

## 方式二：预编译包或本地源码运行

可直接从 [GitHub Releases](https://github.com/kovawx/khora/releases) 下载对应平台二进制，或在本地编译：
```bash
cargo build --release --locked --bin khorad --bin khora-adapter --bin khora-node --bin khora-cli
```

启动无头 Hub：
```bash
KHORA_CONFIG_PATH=./blueprints/minimal-hub.example.json ./target/release/khorad
```

---

## 接入外部 CLI Agent（`khora-adapter`）

在控制台点击 **「新员工 / 签发节点」**（或调用 `POST /v1/nodes/provision`）生成节点令牌后运行 `khora-adapter`：

### 示例：接入 Codex CLI
```bash
KHORA_HUB_WS_URL="ws://127.0.0.1:18790/v1/ws/node" \
KHORA_NODE_ID="n_codex" \
KHORA_TOKEN="khn_your_node_token" \
KHORA_BACKEND_CMD="codex" \
KHORA_BACKEND_ARGS='["exec","--json","-"]' \
KHORA_BACKEND_FORMAT="codex_jsonl" \
./target/release/khora-adapter
```

### 示例：接入内置大模型 API 节点（`khora-node`）
```bash
./target/release/khora-node \
  --hub-ws-url ws://127.0.0.1:18790/v1/ws/node \
  --provider deepseek \
  --model deepseek-chat \
  --node-id n_api_1 \
  --token khn_your_node_token
```

---

## 下一步

- 了解核心架构与纯数值协议：[核心架构与协议](Architecture-zh-CN)
- 配置定期本地记忆同步：[记忆体系与本地同步](Memory-and-Sync-zh-CN)
- 接入飞书 / 钉钉 / Telegram / Slack：[多渠道交互与媒体中心](Channels-and-Media-zh-CN)
