# 自主升级与运维指南

[English](Self-Upgrade-and-Operations) | [简体中文](Self-Upgrade-and-Operations-zh-CN)

Khora 为跨平台多机集群（Windows / macOS / Linux）提供云端免重启热配置与带自动回滚保护的节点自主升级体系。

---

## 1. 云端零重启热配置

每个 `khora-adapter` 上线握手后会自动通过 `POST /v1/nodes/{id}/runtime-info` 上报自身的 `adapter_version`、`target_triple`、`host_name`、本地源码目录，以及动态探测到的可用/当前模型清单（无硬编码模型表）。

常用适配器运行环境变量：
- `KHORA_MAX_BG_WORKERS`：后台任务通道最大并发槽数（默认 `2`，范围 `1..=8`），交互对话始终走独立通道不被后台重编译阻塞。
- `KHORA_BUILD_MAX_SILENT_SEC`：存在活跃编译子进程（`cargo`/`rustc`/`go`/`npm` 等）时的最长静默容忍上限（默认 `3600s`），避免长编译被静默超时误杀。

管理员可在 **控制台 → 设置 → 🚀 节点自主升级与云端热配置** 或调用 `PUT /v1/nodes/{id}/policy` 实时下发策略：
```json
{
  "upgrade_policy": "idle_auto",
  "allow_source_build_fallback": true,
  "sync_mode": 2,
  "sync_interval_sec": 300,
  "include_global": true,
  "private_memory_paths": ["~/.codex/memories"]
}
```
Hub 会立即通过 WebSocket 推送 `OpCode::NodeControl (action="config_sync")`，远端节点**无需重启**即刻应用新的同步周期、记忆路径与升级模式。

---

## 2. 跨平台混合自主升级

### 升级策略
- **`idle_auto`**（默认）：发现新版本后等待节点无活跃/排队回合时自动升级。
- **`manual`**：通过所有已启用的通知渠道广播 `node_upgrade_available` 提醒并附带一键 `upgrade_node` 确认按钮，等待人工触发。
- **`off`**：关闭自动升级。

### 混合升级源
1. **预编译二进制优先**：通过控制台或 `POST /v1/releases/adapter?version=...&target=...` 上传平台二进制，节点通过 Bearer 鉴权 HTTP 拉取并严格校验 **SHA-256**。
2. **源码构建回退**：若 Hub 暂无该节点 `target_triple` 的预编译包，且开启 `allow_source_build_fallback`、本机存在 git + Cargo 源码目录（`KHORA_SOURCE_REPO_DIR`），节点自动执行 `git pull --ff-only && cargo build --release --bin khora-adapter`。

### 防变砖安全流转
```mermaid
flowchart TD
    A["进入 Idle 空闲窗口"] --> B["下载二进制（校验 SHA-256）或本地源码编译"]
    B --> C["执行 candidate --self-check（校验协议与版本）"]
    C -->|失败| X["删除临时文件，保持旧版运行并上报 failed"]
    C -->|通过| D["原子替换（Unix rename / Windows 运行中 .exe 改名 .prev）"]
    D --> E["优雅断开 WS 并拉起新进程"]
    E --> F{"新进程 25 秒内完成 NodeWelcome 握手并写入健康标记?"}
    F -->|是| G["旧进程正常退出；Hub 广播 node_upgrade_completed"]
    F -->|否 / 崩溃| H["终止异常子进程，还原 .prev，旧版重连并广播 node_upgrade_failed"]
```

---

## 3. 发版标签与热备份

### SemVer 标签规范
- **开发快照（`develop`）**：`v0.1.0-dev.{YYYYMMDDHHmm}`（GitHub Pre-release，与 `Cargo.toml` 版本基线一致）
- **候选版本（RC）**：`vX.Y.Z-rc.{N}`（GitHub Pre-release）
- **正式稳定版（`main`）**：`vX.Y.Z`（GitHub Latest Stable）

推送任意 `v*` 标签将触发 `.github/workflows/release.yml`，在 Linux（`x86_64`）、macOS（`aarch64` + `x86_64`）、Windows（`x86_64`）上原生编译、执行 `--self-check` 并发布 `SHA256SUMS.txt` 与 `adapter-manifest.json`。

### SQLite WAL 零停机热备份
可通过定时任务运行 `deploy/backup-sqlite.sh`：
```bash
# 轻量状态备份（剔除可再生的贴图缓存，内置 PRAGMA quick_check 校验）
KHORA_DB_PATH=./data/khora_hub.sqlite3 KHORA_BACKUP_DIR=./backups ./deploy/backup-sqlite.sh

# 全量备份
./deploy/backup-sqlite.sh --full
```
