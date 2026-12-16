---
title: 执行引擎：OpenCode、Codex、DSH、PI
description: Lework 节点上接入的四种执行引擎、统一的会话后端契约（SessionBackend）、引擎能力探测与降级，以及 lework opencode / lework codex 共享 TUI 的入口。
type: 项目 Wiki
---

# 执行引擎

## 四种引擎

一个节点可以同时驱动多种执行引擎。会话（Session）带 `engine` 字段，决定它属于哪个引擎。

| 引擎 | 说明 | 接入形态 |
|------|------|----------|
| **OpenCode** | 主引擎。`lework agent` 监管本机 `opencode serve` 子进程 | 内置，必需 |
| **Codex** | Codex app-server | 按本机安装情况启用 |
| **DSH** | DeepSeek Harness | 按本机安装情况启用 |
| **PI** | PI 执行引擎 | 按本机安装情况启用 |

后三者在 agent 启动时探测本机是否安装，装不上就 `disabled`，不影响 OpenCode 主引擎。你可以在同一条会话列表里看到各引擎的历史。

## 统一的会话后端契约

所有引擎都要实现同一个会话接口 `SessionBackend`（签名与 OpenCode 客户端对齐）：列会话、建会话、改名、删除、发 prompt、读消息、读 diff、中断、回复权限、列权限、列模型、选模型。上层（handler、事件、控制面）不必关心具体引擎。

```mermaid
graph TB
  H["agentd handler<br>方法分发"] --> B["SessionBackend 契约"]
  B --> OC["opencode"]
  B --> CX["codex"]
  B --> DS["dsh"]
  B --> PI["pi"]
  EV["事件合并器 Merger"] --> OC
  EV --> CX
  EV --> DS
  EV --> PI
```

**事件合并器**把各引擎的事件流并成一条：第 0 个是主事件源（OpenCode），它必须订阅成功；其余源订阅失败只被忽略（引擎可能没启动），只有主事件源关闭时才触发整节点重同步。

## 能力探测与降级

各引擎能力并不相同，控制面与前端按引擎实际能力展示或降级：

- 模型选择（`session.model`）在 OpenCode、DSH、Codex 支持，Codex 从下一轮生效；
- **只有 OpenCode 支持 Fork**，dsh/codex 不显示入口；
- 支持某方法的节点在能力表中声明它（`capabilities`）；旧 agent 不支持某方法时，控制面对应接口返回 `409 capability_unavailable`；
- 新建会话时可以指定 `engine`（省略时由节点选择默认引擎）；`GET /api/nodes/{id}/engines` 列出节点可用的引擎及其状态，可对单个引擎执行 start / restart / stop。

## 与 engine 相关的 CLI 入口

| 命令 | 作用 |
|------|------|
| `lework opencode [directory]` | 读取 agent 发布的服务端点，以 `opencode --server <url>` 启动 TUI；与浏览器共享同一个 service |
| `lework codex [directory]` | 对 Codex 引擎的同类入口 |
| `lework dsh` / `lework pi` | 对应引擎的入口 |

要点：`lework opencode` 要求与 agent 同一 OS 用户，读取的是 agent 发布的端点（`0600`）。直接运行 `opencode` 或用 `--standalone` 都连不到 agent 管理的同一个 service，Lework 只能看到持久化历史、不能接管实时事件。agent 在启动时**优先附着**用户已注册的共享 OpenCode 服务（`$XDG_STATE_HOME/opencode/service.json`），附着失败才回退自持一个 `opencode serve`。

## 依据

> 依据：`backend/internal/agentd/engine/engine.go:14-42`、`backend/internal/agentd/engine/engine.go:44-125`、`README.md:64-78`、`docs/architecture/overview.md:142-178`、`docs/operations/control-plane.md:403-411`、`backend/internal/controlplane/api/sessions.go:328-370`
