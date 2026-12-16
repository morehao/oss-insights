---
title: Session：会话的生命周期与工作面
description: Session 从新建、发 prompt、流式消息、工具调用、权限审批、问答表单，到 diff、文件、PTY 终端、子会话与分叉、归档、排队消息的完整工作面，以及它为什么不是新的任务状态机。
type: 项目 Wiki
---

# Session

## Session 是什么

**Session 是一次执行，也是 Lework 的核心工作面。** 它由执行引擎（OpenCode / Codex / DSH / PI）创建和管理，是消息、工具调用、审批、diff、文件的唯一真相源；Lework 只做索引与呈现。

Lework 刻意**不建自己的任务状态机**：Session 的 `running`、`outcome` 等字段都是引擎状态的投影，不是新的状态机。会话列表按项目聚合，同一条会话可以来自任一引擎。

## 一个 Session 里有什么

| 内容 | 说明 |
|------|------|
| 消息（消息时间线） | 用户与助手消息、工具调用卡片、思考过程；支持分页加载历史 |
| 子会话 | 子代理（sub-agent）会话，按父会话列出，可全屏查看 |
| 权限审批 | 工具执行前的权限请求：允许一次、始终允许、拒绝（可带理由） |
| 问答表单 | 回合中抛出的表单问题，可回答或取消 |
| Diff | 按本轮消息看文件变更 |
| 文件 | 目录内文件的浏览、预览（文本 / Markdown / 图片 / PDF / 音视频）、上传、下载 |
| PTY 终端 | Session 级持久终端，绑定到该会话 |
| 模型 | 当前会话使用的模型与 Provider（可切换） |

## 生命周期与操作

```mermaid
stateDiagram-v2
  [*] --> 新建: POST /api/sessions
  新建 --> 执行中: 发送 prompt
  执行中 --> 执行中: 流式消息 / 工具调用
  执行中 --> 待审批: 权限请求
  待审批 --> 执行中: 允许 / 拒绝
  执行中 --> 完成: 回合结束
  完成 --> 执行中: 继续发送 prompt
  执行中 --> 已中断: interrupt
  完成 --> 已分叉: fork
  完成 --> 已归档: 归档
  已中断 --> 执行中: 再次发送
```

围绕一个会话的常见操作都有一条对应的 HTTP 端点：

| 操作 | 端点 |
|------|------|
| 列出 / 新建 | `GET /api/sessions`、`POST /api/sessions` |
| 发 prompt / 命令 | `POST .../prompt`、`POST .../command` |
| 读消息 | `GET .../messages` |
| 中断 | `POST .../interrupt` |
| 改名 / 删除 | `PATCH ...`、`DELETE ...` |
| 分叉 | `POST .../fork` |
| 子会话 | `GET .../children` |
| Diff | `GET .../diff` |
| 权限 | `GET .../permissions`、`POST .../permissions/{id}/reply` |
| 表单 | `GET .../forms`、`POST .../forms/{id}/reply`、`DELETE .../forms/{id}` |
| 排队 | `GET/POST .../queue`、`DELETE .../queue/{id}`、`POST .../queue/{id}/send` |
| PTY | `POST .../pty`、`DELETE .../pty/{ptyID}`、`GET /api/pty/{node}/{session}/{ptyID}/ws` |

## 三条值得说清的规则

**prompt 幂等**：`POST .../prompt` 要求带 `idempotency_key`，控制面与 agent 据此去重，避免重连后重复提交同一条消息。

**排队消息**：执行中还能继续发消息，选择「立即发送」或「排队发送」。排队消息由**服务端**持久化，当前轮完整成功结束后按顺序自动发送；失败或中断时暂停，等用户手动决定。它活过手机锁屏、App 退出与控制面重启，所以触发逻辑不在客户端。

**分叉与归档**：从任一回合的分叉会新建一条复制历史的会话（只有 OpenCode 支持）；归档是逻辑归档（写账号偏好），不改引擎的数据。

## 依据

> 依据：`docs/architecture/overview.md:350-448`、`backend/internal/controlplane/api/api.go:194-230`、`backend/internal/controlplane/api/sessions.go:13-128`、`backend/internal/controlplane/sessionqueue/dispatcher.go:1-10`、`backend/internal/controlplane/store/session_queue.go:9-21`、`backend/internal/controlplane/api/sessions.go:511-540`
