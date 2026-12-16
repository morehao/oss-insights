---
title: 架构：三层结构与一次请求的主链路
description: Lework 的三层架构（控制面、节点 agent、执行引擎）、各组件职责与关键决定，一次浏览器请求从 HTTP 到节点再到引擎的完整链路，以及仓库的代码总览。
type: 项目 Wiki
---

# 架构

## 三层结构

Lework 由三部分组成，职责界线很清楚：**控制面**负责索引、转发与编排；**`lework agent`** 是节点上的常驻进程，管理本机引擎；**执行引擎**才是会话与消息的真正来源。

```mermaid
graph TB
  subgraph 客户端
    Web["浏览器控制台"]
    Mobile["Android App"]
  end
  subgraph 控制面["控制面 lework serve"]
    API["浏览器 API + SSE"]
    GW["Agent Gateway"]
    EV["事件中心"]
    US["用量 / 计划任务"]
  end
  subgraph 节点["节点 lework agent"]
    AD["agentd 守护"]
    ENG["执行引擎<br>OpenCode / Codex / DSH / PI"]
  end
  Web --> API
  Mobile --> API
  API --> GW
  GW <-->|WSS 出站| AD
  AD --> ENG
  EV --> API
```

该看什么：**所有箭头都是客户端或节点主动发起的**——浏览器连控制面，节点 agent 也主动外拨控制面的 WebSocket 网关。节点不监听任何入站端口，控制面也不直接连引擎，只通过 agent 访问。

## 组件职责

| 层 | 负责 | 不负责 |
|------|------|--------|
| 客户端 | 展示、交互、局部 UI 状态 | 不直接访问节点、不保存节点凭证 |
| 控制面 | 节点注册、账号与鉴权、事件聚合、索引、用量采集、计划任务 | 不执行 Agent，不复制 Session 状态 |
| `lework agent` | 注册/心跳、引擎进程、本机代理、PTY、文件、模型配置 | 多节点管理、跨机编排 |
| 执行引擎 | Session、消息、工具、审批、diff、文件、PTY | 多节点管理 |

控制面的主要 Go 包（`backend/internal/controlplane/`）：

| 包 | 职责 |
|------|------|
| `api` | 浏览器 HTTP/JSON 接口、SSE 事件流、PTY WebSocket |
| `agentgw` | agent 接入网关：握手鉴权、节点识别、跨实例请求转发 |
| `node` | 控制面与节点之间的实时连接：连接表、请求等待、节点注册表 |
| `event` | 事件中心：Hub 扇出、JetStream 桥接、live 增量、publisher |
| `store` | PostgreSQL / SQLite 的模型与迁移（GORM AutoMigrate） |
| `accounts` / `authn` / `authz` | 账号领域操作、密码与会话令牌、请求 → Principal 授权 |
| `usage` | 按轮次采集用量：collector、report |
| `schedule` | 计划任务的下一次触发计算与执行 |
| `sessionqueue` | 服务端排队消息的自动派发 |
| `push` | 把审批与执行结束事件转成 Expo 推送 |
| `overview` | 「所有节点上正在发生什么」的内存派生索引 |
| `projectindex` / `projectkey` | 会话目录 → 项目聚合键 |
| `webui` | 内嵌预构建的浏览器控制台静态资源 |
| `bootstrap` / `config` | 空库首次启动的默认管理员、启动配置 |

节点侧的包（`backend/internal/agentd/`）：`runner`（一条 agent 连接的生命周期）、`handler`（请求方法分发）、`engine`（多引擎的 `SessionBackend` 统一契约）、`opencode` / `codex` / `dsh` / `pi`（各引擎适配）、`supervisor`（子进程监管）、`transport` / `protocol`（WSS 帧协议）、`pair`（配对）、`modelconfig`、`servicefile`。

## 一次请求的主链路

浏览器发起的每个请求都走同一条路：控制面 API 收到请求后，把它变成一条 agent 协议请求，经节点连接送到 agent，由 `handler` 调对应引擎，再把结果原路带回。

```mermaid
sequenceDiagram
  participant B as 浏览器
  participant C as 控制面 API
  participant G as Agent Gateway
  participant A as lework agent
  participant E as 执行引擎
  B->>C: GET /api/.../messages
  C->>G: callAgent(session.messages)
  G->>A: WSS request 帧
  A->>E: 本机 HTTP 调用
  E-->>A: 结果
  A-->>G: WSS response 帧
  G-->>C: result
  C-->>B: JSON 响应
```

这条链路的三个要点：控制面**不经手引擎**（只转发）；请求有 `request_timeout`（默认 30 秒）与 `heartbeat_timeout`（默认 35 秒）两把时间尺；节点连接在别的控制面实例时，请求经 NATS 的 `cp.node.<id>.request` 转给持有连接的实例（详见 [realtime-events.md](realtime-events.md)）。

## 几条关键决定

| 决定 | 结论 | 为什么 |
|------|------|--------|
| 是否自建 Agent Runtime | 否 | 执行引擎已足够好，重复建设会漂移 |
| 节点连接 | `lework agent` 主动出站 WSS | 节点无需入站端口，穿透 NAT 与防火墙 |
| 状态归属 | 执行引擎是唯一真相源 | 避免双状态机漂移 |
| 控制面存储 | PostgreSQL 存索引 + NATS 扇出事件 | 多实例共享、无需粘性会话 |
| 本地起点 | `--local` 用 SQLite + 进程内总线 | 零外部依赖，一键启动 |

设计里一个被反复强调的约束是：**控制面不复制 Session 的 message / tool call / diff 状态，也保留「未纳管」的外部 Session**——节点上 OpenCode 的会话列表为准，控制面只补自己的索引，不隐藏外部创建的会话。

## 代码库总览

| 目录 | 内容 |
|------|------|
| `backend/cmd/lework/` | 进程入口：`serve`、`agent`、`opencode`、`codex`、`dsh`、`pi`、`ctl` 与裸 `lework` 组合模式 |
| `backend/internal/controlplane/` | 控制面：节点、账号、事件、API、网关、用量、计划任务 |
| `backend/internal/agentd/` | 节点 agent：引擎监管、配对、PTY、WSS 传输 |
| `backend/internal/infra/mq/` | NATS 发布/订阅与进程内总线 |
| `backend/pkg/` | 进程间协议类型、`messaging` 主题、`ctlapi` |
| `frontend/apps/control-plane/` | 浏览器控制台（Next.js，静态导出内嵌） |
| `frontend/apps/desktop/` | 桌面客户端（Electron） |
| `frontend/apps/mobile/` | Android 客户端（Expo） |
| `frontend/packages/` | 共享前端包：`control-ui`、`api`、`store`、`tool-view` 等 |
| `docs/` | 仓库自带文档（product / architecture / design / operations / frontend） |
| `deployments/` | 本地依赖栈（PostgreSQL + NATS）与构建镜像 |

## 依据

> 依据：`docs/architecture/overview.md:49-87`、`docs/architecture/as-built.md:8-55`、`backend/internal/controlplane/api/api.go:156-264`、`backend/internal/controlplane/agentgw/gateway.go:1-12`、`backend/internal/controlplane/api/api.go:26-40`、`README.md:111-129`
