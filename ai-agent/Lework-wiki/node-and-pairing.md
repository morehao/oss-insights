---
title: 节点与接入：lework agent 如何上线
description: 节点是什么、lework agent 的职责与进程模型、节点如何通过配对码/二维码归属到账号、节点凭证与心跳、工作区边界，以及 agent 侧对执行引擎的监管。
type: 项目 Wiki
---

# 节点与接入

## 节点是什么

**节点 = 一台运行 `lework agent` 的机器。** 一个节点可以同时接入多种执行引擎；节点不监听任何入站端口，全部连接由 `lework agent` 主动出站建立。

每个节点在控制面有一行记录：`名称`、`OS/Arch`、`agent 版本`、`能力（capabilities）`、`workspace_roots`、`last_seen`。节点还有一个归属关系（`node_members` 表）：一个节点可以有 owner 与 member；没有成员行的节点是「未认领」的历史节点，仅管理员可见。

## lework agent 的职责

| 职责 | 说明 |
|------|------|
| 注册与心跳 | 主动连接控制面，上报版本、能力、状态 |
| 引擎进程管理 | 启动、停止、重启、日志、崩溃拉起各执行引擎 |
| 本机代理 | 调用 `127.0.0.1` 上的引擎 HTTP/SSE/WS |
| 事件归一化 | 把引擎事件转成 Lework 事件帧 |
| PTY | 打开/读写/调整大小/关闭终端 |
| 文件操作 | 在允许的工作区根内读写、上传、下载 |
| 模型配置 | 读取和写入本机模型 / Provider 配置 |
| 诊断 | 收集日志、版本、进程状态 |

**进程模型**：系统服务管理器（systemd / launchd / Windows Service）只管 `lework agent` 常驻；agent 再去监管本机引擎进程（如 `opencode serve` ）。

## 节点怎么接进来

最常用的路径是**配对**：agent 出码（终端打印二维码 + 5 位短码），你在已登录的浏览器或手机里确认，节点就归属到当前账号。

```mermaid
sequenceDiagram
  participant A as lework agent
  participant C as 控制面
  participant U as 已登录的浏览器/手机
  A->>C: 出站 WSS + hello（无凭证）
  C-->>A: pair.pending（短码 + 过期时间）
  A->>A: 终端打印二维码与 5 位短码
  U->>C: 输入短码 / 扫码确认
  C-->>A: pair.result（一次性下发节点凭证）
  A->>A: 保存 node.credential（0600）
  A->>C: 用节点凭证重连 + 心跳
```

**三条配对路径**：

| 场景 | 做法 |
|------|------|
| 机器在你面前 | 直接启动 agent，终端出码后扫码或输短码 |
| 机器不在面前 | 在网页「添加节点」出码，机器上执行 `lework agent --code ABC12` |
| 终端被日志刷走 | `lework agent claim` 重印（读 `node.claim`） |

凭证写在配置目录旁的 `node.credential`（`0600`）；默认目录不可写时用 `--credential-file` 指定。码是**一次性、短 TTL（默认 5 分钟）**的：码加账号级限流，抗爆破不靠码长。

## 其余接入细节

- **凭证失效**（控制面删了该节点或数据库重置）：agent 不会自动重新配对，会打印提示并继续重试；用 `lework agent --reset` 清掉本地凭证后重新走配对流程。
- **`--reset`** 只动本地文件，不做远端写入。
- **旧版 agent 的注册令牌直通**：没有凭证时若配置了 `enrollment_token`，仍可走旧登记路径，但只能登记成「未认领」节点；已被账号认领的节点不会被注册令牌接管。
- **节点改名**：节点名只用于展示（`node_name` 不参与身份判定），同名不冲突。

## 工作区边界

`workspace_roots` 限制可创建会话、读取文件、打开终端的目录。该节点上 OpenCode 里已存在的项目目录及其 git worktree 也允许（用户可在客户端显式选择历史项目）。所有路径参数必须是绝对路径，文件读取和 PTY 都在 agent 侧做边界校验。节点离线时控制面对该节点的请求返回 `409 node_offline`。

## 依据

> 依据：`docs/architecture/overview.md:124-215`、`docs/operations/control-plane.md:350-423`、`backend/internal/controlplane/agentgw/gateway.go:1-20`、`backend/internal/agentd/pair/pair.go:1-30`、`backend/internal/agentd/credential/credential.go:19-29`、`backend/internal/controlplane/store/store.go:45-75`
