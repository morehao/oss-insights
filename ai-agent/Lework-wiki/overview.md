---
title: 概览：Lework 是什么
description: Lework 的产品定位、要解决的痛点、核心概念（Node / Project / Session / Engine）、核心能力与支持的四种执行引擎、技术栈，以及与其他 AI Agent 产品的对比。
type: 项目 Wiki
---

# 概览

## 是什么

Lework 是一个**单用户、多节点的 AI Agent 控制面**：一台控制面 + 若干台 `lework agent` 节点，把散落在多台机器上的 AI 会话、审批、文件、终端与用量收进一个统一界面。

它要解决的痛点很具体：AI 助手不止一个、机器也不止一台时，**每台机器一个入口**（切换、查看、审批、恢复全靠人记）、**离开电脑就失控**（审批卡住、任务跑完或失败都没人知道）、**模型与密钥散落各处**、**花了多少没有统一账单**。Lework 的答案是：不替换你的 Agent，也不重复造 Agent Runtime，而是把多台机器上已有的 Agent 能力组织进一个控制面。

## 核心概念

| 概念 | 是什么 |
|------|--------|
| **Node（节点）** | 一台运行 `lework agent` 的机器；agent 主动出站连接控制面 |
| **Project（项目）** | 一个逻辑项目，对应节点上的一个工作目录（按目录聚合） |
| **Session（会话）** | 执行引擎的会话，是执行的唯一真相源；一轮对话、一次执行都在这里 |
| **Engine（引擎）** | 节点上真正执行会话的 Agent：OpenCode、Codex、DSH、PI |
| **Prompt / 审批 / 表单** | 发进 Session 的用户输入、工具执行前的权限请求、需要回答的问答表单 |
| **PTY** | Session 级持久终端，绑定到某个会话，不是任意远程 shell |
| **Schedule（计划任务）** | 按项目配置的定时 prompt：daily / weekly / interval |
| **Usage（用量）** | 按轮次采集的 token、成本、耗时统计 |

概念之间的层次关系可以这样看：**控制面 → 节点 → 引擎**，一个节点可以同时接多种引擎，一个引擎下有多个项目目录、多个 Session。

```mermaid
graph TB
  C["控制面"] --> N["Node 节点"]
  N --> E["Engine 引擎"]
  E --> P["Project 项目"]
  P --> S["Session 会话"]
  S --> M["消息 / 工具 / 审批"]
  S --> D["Diff / 文件 / PTY"]
  P --> U["Usage 用量"]
  P --> SC["Schedule 计划任务"]
```

一个节点可以同时接多种引擎；一个引擎下有多个项目目录（Project），每个 Project 下有多个 Session，Session 里是消息、工具、审批与 diff。

## 核心能力

| 能力 | 你能得到什么 |
|------|--------------|
| 一个窗口管多机 | 节点注册、在线状态、项目目录、会话与审批跨机器聚合；手机、网页、桌面看到同一份状态 |
| 多 Agent 统一会话 | 一个节点可接入多种执行引擎；会话按项目聚合，统一查看消息、工具调用、思考过程、子会话与审批 |
| 移动端优先 | Android App 覆盖登录、会话、审批、文件、计划任务、用量与推送 |
| 零入站端口 | `lework agent` 主动出站 WSS 连接控制面，断线自动重连；节点无需公网 IP，不用开端口，也不用 SSH |
| 扫码即接入 | 节点出码后在浏览器或手机扫码 / 输入 5 位配对码即可归属当前账号 |
| 实时掌控执行 | 流式消息、工具调用状态、权限审批、问答表单；执行中可以继续发消息，选择立即发送或排队发送 |
| Diff / 文件 / 终端 | 按轮次查看代码变更；浏览、上传、下载与在线预览文本、Markdown、图片、PDF、音视频；Session 级持久终端 |
| 会话效率工具 | 重命名、归档、从任一轮回复分叉新会话、草稿自动保存、附件上传、`@技能` 与 `/命令` 内联选择 |
| 模型与 Provider 管理 | 按节点查看和切换默认模型，管理自定义 OpenAI 兼容 Provider 与 API Key |
| 用量与成本看板 | 统计运行时长、轮次、输入/输出/推理/缓存 token 与成本；按天、按小时、项目、节点、模型查看趋势与排行 |
| 计划任务 | 按项目创建每天、每周或固定间隔任务；启停、立即运行、编辑、删除、执行记录、关键词筛选后推送 |
| 通知与提醒 | 审批与完成推送、后台标签页提醒、App 本地完成通知；通知可指向具体会话 |
| 自托管与私有化 | 单文件二进制内嵌控制面；本地模式用 SQLite + 进程内总线一键启动，生产模式用 PostgreSQL + NATS 支持多实例 |
| 多端覆盖 | 浏览器控制台、桌面客户端（macOS / Windows / Linux）、Android App |

## 支持的执行引擎

| 引擎 | 说明 |
|------|------|
| **OpenCode** | 主引擎，内置接入，`lework agent` 管理其 `opencode serve` 子进程 |
| **Codex** | 内置接入，按本机安装情况启用（Codex app-server） |
| **DSH** | 内置接入，按本机安装情况启用 |
| **PI** | 内置接入，按本机安装情况启用 |

会话列表自动合并节点上各引擎的历史；模型选择、审批、问答、文件与终端等界面按引擎实际能力自动展示或降级。引擎通过统一接口接入，新增引擎不需要重做控制面。（详见 [engines.md](engines.md)。）

## 技术栈

| 组件 | 用途 |
|------|------|
| Go（`go 1.25`） | 控制面 `lework serve` 与节点 `lework agent` 同一份单文件二进制 |
| PostgreSQL | 节点、账号、项目索引、用量等控制面元数据（生产/集群模式） |
| NATS（JetStream） | 事件扇出、跨实例请求转发、PTY 输出（集群模式） |
| SQLite | `--local` 本地模式与单元测试，零外部依赖 |
| GORM | PostgreSQL / SQLite 的 ORM 与 AutoMigrate |
| Next.js（静态导出） | 浏览器控制台，构建产物内嵌进二进制 |
| Expo / React Native | Android 客户端 |
| Electron | 桌面客户端（macOS / Windows / Linux） |
| WebSocket + SSE | 浏览器与 agent、浏览器与原程的实时通道 |

## 与同类对比

| 产品 | 定位 | 与 Lework 的差异 |
|------|------|------------------|
| OpenCode | 开源 AI 编码 Agent | Lework 不替换它——Lework 管理多个节点上的 OpenCode（及其它引擎）进程 |
| SSH / 远程终端 | 远程登录 | Lework 的节点全部主动出站，不需要暴露入站端口，也不需要 SSH 配置 |
| 各种 Agent 编排平台 | 多 Agent 工作流 | Lework 不实现 Agent Runtime、不做多 Agent 编排，只做控制面 |

> Lework 的自我定位是控制面：**执行引擎是事实来源**，控制面不复制 session / message / event 状态。

## 依据

> 依据：`README.md:29-128`、`docs/product/overview.md:12-131`、`docs/architecture/as-built.md:8-36`、`go.mod:1-3`、`backend/internal/agentd/engine/engine.go:14-20`
