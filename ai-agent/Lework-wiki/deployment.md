---
title: 部署与运维：从本地一键启动到 PostgreSQL + NATS 集群
description: Lework 的部署形态（单文件二进制、本地 SQLite 模式、PostgreSQL + NATS 集群）、启动命令与配置优先级、账号与鉴权、安全边界，以及 lework ctl 节点命令行。
type: 项目 Wiki
---

# 部署与运维

## 三种启动方式

Lework 是**一个单文件二进制** `lework`，内置 `serve`（控制面）、`agent`（节点）与 `ctl` 等子命令；界面已内嵌进二进制（`make build` 时把 Next.js 静态导出拷进 `webui/dist`）。

| 形态 | 命令 | 说明 |
|------|------|------|
| 裸 `lework`（组合模式） | `lework` | 同一进程同时起控制面与节点 agent，本机单机使用 |
| 控制面 | `lework serve` | 只起控制面 |
| 节点 | `lework agent` | 只起节点 agent，连回控制面 |

**本地一键启动（零外部依赖）**：

```bash
./bundles/lework --local --listen 127.0.0.1:8787
```

`--local` 用 SQLite 与进程内总线替代 PostgreSQL 与 NATS，不需要外部依赖；空库首次启动会创建管理员 `admin` / `admin123`，对外提供服务前请先改密码。

**生产/集群模式**需要 PostgreSQL 与启用 JetStream 的 NATS：

```bash
./bundles/lework serve --listen 127.0.0.1:8787 \
  --nats-url nats://127.0.0.1:4222 --database-url postgres://lework@127.0.0.1:5432/lework
./bundles/lework agent --control-plane-url ws://<控制面地址>/api/agent/connect
```

## 配置来源与优先级

优先级固定为 **命令行 flag > 配置文件 > 派生默认**。统一的 `lework.yaml` 可同时写 `controlplane:` 与 `agent:` 两段（`serve`、`agent`、裸 `lework` 共用 `--config`）；`nats:` 与 `database:` 是顶层两段，不在 `controlplane:` 里。

| 配置项 | 默认 |
|--------|------|
| 监听地址 `listen` | 只绑回环，默认端口 8787 |
| `request_timeout` | 30s |
| `heartbeat_timeout` | 35s |
| 用量全量扫描周期 | 5 分钟 |
| 注册令牌文件 | `~/.config/Lework/enrollment.token`（`0700` / `0600`） |

## 账号、鉴权与边界

- **账号**：邮箱 + 密码登录 / 注册（`registration_mode: open` 默认）；会话写在 `HttpOnly`、`SameSite=Strict` 的 `lework_session` cookie（30 天滑动续期）。
- **节点归属**：一个节点有 `node_members` 行（owner / member）；普通账号只看自己的节点。
- **enrollment token**：部署级管理员凭据，只用于脚本 / 自动化里的 `Authorization: Bearer`；不写进 cookie，也不出现在二维码里。
- **回环直通**：绑定非回环地址时 `local_admin` 默认开启——直接来自回环的请求视为本机管理员；但只要出现 `X-Forwarded-For` 等转发头，就按外部请求处理。
- **安全边界**：agent 以普通用户运行；只允许 `workspace_roots` 下的路径；节点不监听入站端口；TLS 由外部反代提供（控制面不终止 TLS）；日志不记录 token / prompt。

| 端点 / 命令 | 作用 |
|-------------|------|
| `lework serve token` | 打印当前生效的注册令牌 |
| `lework serve reset-password` | 离线重置某个账号的密码 |
| `lework agent claim` | 重印待定配对的短码 |
| `lework agent --reset` | 清本地凭证重新配对 |

## lework ctl：节点上的命令行

`lework ctl` 让节点上的脚本以**节点身份**调用 `/api/ctl/v1/**`：复用 `node.credential`，不需要浏览器登录，也不需要 SSH。作用域固定为「本节点 + owner 名下」。

```bash
lework ctl meta
lework ctl project list
lework ctl task list --date 2026-12-15
lework ctl schedule list --project demo
lework ctl schedule create --project demo --name 巡检 --instruction 检查 --every 2h
```

`--json` 输出 `{"schema":"v1","ok":true,"data":...}`；退出码 `0` 成功、`2` 用法、`3` 未认证、`4` 禁止、`5` 不存在、`6` 冲突、`1` 其他。

## 集群拓扑

```mermaid
graph TB
  B["浏览器 / 手机 / 桌面"] --> I1["控制面实例 1"]
  B --> I2["控制面实例 2"]
  I1 --> PG["PostgreSQL<br>节点/账号/索引/用量"]
  I2 --> PG
  I1 --> N["NATS + JetStream<br>事件扇出 / 跨实例请求 / PTY"]
  I2 --> N
  N --> G["持有节点连接的实例"]
  G --> N1["lework agent"]
  N1 --> E["opencode serve (127.0.0.1)"]
```

多实例要求：同一 PostgreSQL + 同一 NATS（同一 JetStream 域）；节点只需连到任意一个实例的 `/api/agent/connect`；不需要共享文件系统或粘性会话。节点连在别的实例时请求经 `cp.node.<id>.request` 转发。

## 依据

> 依据：`docs/operations/control-plane.md:42-120`、`docs/operations/control-plane.md:171-320`、`docs/operations/control-plane.md:425-484`、`backend/internal/controlplane/config/config.go:22-32`、`README.md:166-246`、`backend/cmd/lework/root.go:14-70`
