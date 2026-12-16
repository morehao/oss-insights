---
title: Lework 项目文档
description: 面向使用者的 Lework 项目 Wiki：单用户、多节点的 AI Agent 控制面，覆盖产品定位与核心概念、三层架构与请求主链路、节点配对与 lework agent、四种执行引擎、Session 与审批文件终端、实时事件、用量与成本、计划任务、模型管理、部署运维与能力边界。
type: 项目 Wiki
---

# Lework

Lework 是一个**单用户、多节点的 AI Agent 控制面**：你在笔记本、工作站、服务器上各装一个 `lework agent`，它们主动连回一台控制面；你在浏览器、桌面或手机里统一查看会话、审批、文件、终端、模型与用量，不用再为每台机器开一个终端窗口。

一句话理解：**它不替换你的 AI Agent，也不重复造一个 Agent Runtime——它把散落在多台机器上的 Agent 会话收进一个统一界面管理。** 执行引擎（OpenCode、Codex、DSH、PI）才是会话与执行状态的唯一真相源，Lework 只做索引、转发与呈现。

本文档面向不打开源码的读者——技术选型者、新加入的成员、跨团队同事。读完能回答"这是什么、怎么运转、怎么用、怎么部署、边界在哪"。

**本文档依据**：`v0.18.42`（`1928c27c`，2026-12-15）。

## 页面索引

| 页面 | 内容 | 重要度 |
|------|------|--------|
| [overview.md](overview.md) | 是什么、解决什么问题、核心概念表、核心能力、支持的引擎、技术栈、与同类对比 | 高 |
| [architecture.md](architecture.md) | 三层架构（控制面 / 节点 agent / 执行引擎）、组件职责、一次请求与一次执行的主链路、代码库总览 | 高 |
| [node-and-pairing.md](node-and-pairing.md) | 节点是什么、agent 如何注册与配对（短码/二维码）、凭证与心跳、工作区边界 | 高 |
| [engines.md](engines.md) | 四种执行引擎（OpenCode / Codex / DSH / PI）、统一会话后端契约、引擎能力降级 | 高 |
| [sessions.md](sessions.md) | Session 生命周期：新建、发 prompt、消息、审批、diff、文件、终端、子会话与分叉、排队消息 | 高 |
| [realtime-events.md](realtime-events.md) | 实时事件：SSE、live 增量、resync 对账、PTY WebSocket、NATS 跨实例扇出 | 中 |
| [usage.md](usage.md) | 用量与成本：轮次（turn）采集、汇总报告、逐会话核对 | 中 |
| [schedules.md](schedules.md) | 计划任务：daily / weekly / interval 三种节奏、防重与租约、运行记录、关键词推送 | 中 |
| [models.md](models.md) | 模型与 Provider：模型目录、会话级切换、节点默认模型、自定义 OpenAI 兼容 Provider | 中 |
| [deployment.md](deployment.md) | 部署与运维：单文件二进制、本地 SQLite 模式、PostgreSQL + NATS 集群、配置优先级、账号与鉴权、`lework ctl` | 高 |
| [boundaries.md](boundaries.md) | 现状与边界：已实现 / 未实现 / 已知限制 / 安全边界 / 许可证硬事实 | 高 |

## 建议阅读顺序

1. [overview.md](overview.md) —— 先建立整体印象：它解决什么问题、由哪些概念与能力组成。
2. [architecture.md](architecture.md) —— 再看系统怎么组织：三层结构与一次请求怎么流过去。
3. [node-and-pairing.md](node-and-pairing.md) 与 [engines.md](engines.md) —— 理解"节点怎么接进来"和"谁来执行"。
4. [sessions.md](sessions.md) —— 核心工作面：一轮对话从发送到审批、diff 与终端。
5. 按需展开：[realtime-events.md](realtime-events.md)、[usage.md](usage.md)、[schedules.md](schedules.md)、[models.md](models.md)。
6. 要自己装起来看 [deployment.md](deployment.md)；正在做选型先看 [boundaries.md](boundaries.md)。

按读者目的分叉：

- 想尽快跑起来 → 直接看 [deployment.md](deployment.md) 的"本地一键启动"。
- 正在做选型 → 先读 [overview.md](overview.md) 的对比表，再读 [boundaries.md](boundaries.md) 的硬事实。
- 想理解为什么这样设计 → [architecture.md](architecture.md) 的"几条关键决定"。

## 现状与边界

Lework 的定位决定了它的边界（详见 [boundaries.md](boundaries.md)）：

- **单用户、多节点的个人工具，不是多租户平台**。产品口径是个人开发者；有账号登录与节点归属（owner / member），但没有组织、RBAC、计费。
- **不自建 Agent Runtime**。执行发生在节点上的执行引擎（OpenCode 为主，Codex / DSH / PI 可选），控制面只做索引、转发与编排；它不复制 Session 状态，不建自己的任务状态机。
- **节点不暴露入站端口**。所有连接由 `lework agent` 主动出站到控制面的 WebSocket 网关，因此不需要 SSH、端口映射或反向代理。
- **跨节点 Git 任务上下文（A 项目、B 执行）与配置/Action 写入仍在路线图**，当前版本未实现；详见 [boundaries.md](boundaries.md)。
- **需要自备模型**：Lework 管理模型与 Provider 配置，但不提供模型服务，token 与费用由你实际支付。
