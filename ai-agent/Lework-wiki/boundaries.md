---
title: 现状与边界：已实现、未实现与选型硬事实
description: Lework v0.18.42 的现状与边界：已实现的能力清单、尚未实现（跨节点 Git 任务上下文、配置/Action 写入、Windows ConPTY 等）、明确的非目标与已知限制、安全边界，以及许可证的附加条款。
type: 项目 Wiki
---

# 现状与边界

本页回答选型者最关心的问题：**这个版本能做什么、不能做什么、有什么坑**。以下按「已实现 / 未实现 / 已知限制 / 安全边界 / 许可」五段列出。

下图是路线图阶段与当前进度的对应（I0–I5 的原始定义见仓库 `docs/product/roadmap.md`）：

```mermaid
graph LR
  I0["I0 技术验证<br>已落地"] --> I1["I1 单节点切片<br>已落地"]
  I1 --> I2["I2 多节点控制面<br>已落地 / 进行中"]
  I2 --> I3["I3 Git 任务上下文<br>未开始"]
  I3 --> I4["I4 配置与 Action<br>未开始"]
  I4 --> I5["I5 产品化与 AIO<br>未开始"]
```

看这张图的方法：前面已实现的能力都在 I0–I2 的范围内（账号、节点配对、移动端、项目/计划/归档等）；带「未开始」的节点对应本页「尚未实现」里的条目。

## 已实现

- 控制面 `lework serve`（默认回环），节点注册、账号登录、项目索引、事件聚合、用量采集、计划任务。
- 节点 `lework agent`：注册与心跳、断线重连、本机引擎监管（OpenCode 为主，Codex / DSH / PI 可选）。
- 账号：邮箱 + 密码登录、注册；空库首启默认管理员 `admin` / `admin123`；`lework serve reset-password` 离线重置。
- Session：创建、发 prompt、中断、重命名、删除；消息、工具、子会话、权限审批、问答表单；分叉（仅 OpenCode）。
- Diff / 文件 / 终端：本轮 diff、文件浏览/预览/上传/下载、Session 级 PTY。
- 项目与计划：跨节点项目聚合、主节点选择、默认项目、按项目定时任务。
- 会话归档、排队消息（执行中发送）。
- 用量与成本：轮次采集、汇总报表、核对。
- 模型与 Provider：模型目录、会话级切换、节点默认模型、自定义 OpenAI 兼容 Provider。
- 多端：浏览器控制台、桌面客户端（macOS / Windows / Linux）、Android App（Expo）。
- 节点命令行 `lework ctl`。

## 尚未实现

- **跨节点 Git 任务上下文**（A 项目、B 执行，结果回 A）——路线图的 I3 阶段，目前没有 `/api/tasks` 或 task_runs 实体。
- **配置 / Action / 插件 / MCP 的写入与回滚**——路线图的 I4 阶段；当前只有模型与 Provider 的写入。
- macOS launchd / Windows Service 的安装与验收、Windows ConPTY。
- Spark USB-C 实机验收；iOS 客户端（手机端只覆盖 Android）。
- 组织、RBAC、多租户、计费、知识库：不在产品范围。

## 明确的非目标

- 不自建 Agent Runtime；不复制 OpenCode 的 session / message / event 状态。
- 不做 Task 状态机——Session 的 `running` 等只是引擎状态的投影。
- 不做组织、部门、成员、邀请、审计、配额。

## 已知限制

> 节点在实例间重连的瞬间，新旧订阅会短暂并存；转发请求可能被旧订阅处理并返回 `node_offline`，重试即可落到新实例。

> 默认控制面地址是生产环境 `ws://le.ckeyer.com/api/agent/connect`，自建部署需显式覆盖。

- `workspace_roots` 的路径才可创建会话与读写文件；节点 OpenCode 里已存在的项目目录可在客户端显式选择。
- 移动端不接 FCM 时，进程被系统回收后收不到后台推送。
- 上传预览有统一 50 MiB 上限（图片 / PDF / 音视频内联预览），下载无上限。

## 安全边界

- 非回环监听要求账号登录；回环请求可 `local_admin` 直通，但带 `X-Forwarded-For` 等转发头就按外部请求处理。
- 节点不开放入站端口；节点凭证 `0600` 保存；enrollment token 是部署级管理员凭据。
- 节点以普通用户运行；`workspace_roots` 限制可访问目录；Git / 配置 / 插件由 agent 参数化执行，不拼接 shell。
- 控制面不终止 TLS（依赖反代）；日志对 `authorization`、`api_key`、`token`、`password` 做 redaction。

## 许可证

许可证是 **Lework Open Source License**：以 Apache License 2.0 为基础，附加商业使用条件——未经维护者书面授权，不得用 Lework 源码运营多租户 SaaS 服务；不得移除或修改控制台中的 Lework LOGO 与版权信息。涉及这些场景需联系维护者取得商业许可。

## 依据

> 依据：`docs/product/current-limitations.md:1-52`、`docs/product/roadmap.md:1-84`、`docs/architecture/as-built.md:38-55`、`LICENSE:1-20`、`README.md:321-323`
