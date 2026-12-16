---
title: 实时事件：SSE、live 增量与跨实例扇出
description: 浏览器如何通过一条 SSE 事件流收到节点与会话的状态事件、live token 增量、resync 对账，PTY 的 WebSocket 双向流，以及控制面集群如何用 NATS 在实例之间扇出事件。
type: 项目 Wiki
---

# 实时事件

## 一条 SSE 事件流

浏览器只开**一条**全局 SSE 连接 `GET /api/events`，按 node / session 过滤，所有状态事件都从这条流下来。

```mermaid
graph LR
  A["agent 事件"] --> N["归一化<br>normalize"]
  N --> J["JetStream<br>cp.events.node.&lt;id&gt;"]
  J --> H["控制面 Hub"]
  H --> S["浏览器 SSE"]
  L["Core NATS<br>cp.live.node.&lt;id&gt;"] --> H
  P["PTY WS<br>按会话绑定"] --> S
```

该看什么：**状态事件走 JetStream**（要能跨实例、能回放）；**token 级增量走 Core NATS**（高频、易失、不落盘）。订阅时带上 `?live=1` 才收增量，默认只收状态事件。

## 事件分两层

| 层 | 内容 | 传输 | 特点 |
|----|------|------|------|
| 状态事件 | 节点/会话状态、`node.connected`、`node.offline`、`node.snapshot`、`permission.asked`、执行结束等 | JetStream `cp.events.node.<node_id>` | 持久、可回放、跨实例 |
| live 增量 | `session.text.delta`、`session.reasoning.delta`、`session.tool.input.delta`、`session.tool.progress` | Core NATS `cp.live.node.<node_id>` | 不落盘、无订阅者即丢弃 |

控制面**不持久化完整消息流**，只缓存最近事件用于重连对账。

## 断线与 resync

SSE 断线后：重连 → 控制面检查节点连接 → 拉 `session list / messages / diff / permissions` 快照 → 重新订阅。Hub 对慢订阅者**不阻塞**：其积压超过缓冲（256）时被淘汰，客户端收到一条 `event: resync` 帧，应重新订阅并拉快照。

可见范围按「当前身份的可见节点集合」过滤：非成员既拿不到别人节点的事件，也无法从有没有事件判断节点是否存在（`node` 过滤只能收窄、不可见节点返回空集合而不是报错）。

## PTY：Session 级 WebSocket

终端是双向流，塞不进 SSE。控制面提供 `GET /api/pty/{nodeID}/{sessionID}/{ptyID}/ws`，**绑定到 node + session + pty**，不提供任意远程 shell：只允许已注册节点、已打开会话的 PTY。二进制帧是终端输入/输出，文本帧只承载 `resize` / `close` 等控制消息。

## 跨实例扇出（NATS）

多个控制面实例共享同一个 PostgreSQL 与 NATS。控制面只使用 `cp.` 前缀的 subject：

| Subject | 传输 | 用途 |
|---------|------|------|
| `cp.events.node.<node_id>` | JetStream | 节点/会话状态事件、节点快照、审批请求 |
| `cp.live.node.<node_id>` | Core NATS | 流式增量（不落盘） |
| `cp.node.<node_id>.request` | Core NATS | 实例间转发节点方法调用（队列组分摊） |
| `cp.pty.<node_id>.<pty_id>` | Core NATS | 终端输入/输出、`pty.exit` |

节点只需连到**任意一个**实例；连在别的实例上的节点请求经 `cp.node.<id>.request` 转发。上线事件与快照走 JetStream 的 `CONTROLPLANE_EVENT_STREAM`；审批推送用持久化 pull consumer `controlplane-push-consumer`，同名 consumer 让同一条 `permission.asked` 只推一次。

## 依据

> 依据：`backend/internal/controlplane/api/events.go:18-46`、`backend/internal/controlplane/api/events.go:86-120`、`backend/internal/controlplane/event/publisher.go:1-40`、`backend/pkg/messaging/controlplane.go:9-60`、`docs/operations/control-plane.md:121-169`、`docs/operations/control-plane.md:485-517`
