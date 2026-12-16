---
title: 用量与成本：轮次采集与报表
description: Lework 如何在不复制会话状态的前提下，按轮次（turn）采集 token、成本与耗时，如何聚合汇总与按天/按小时/项目/节点/模型分组排行，以及如何与引擎自报数据核对。
type: 项目 Wiki
---

# 用量与成本

## 采集什么

用量以**轮次（turn）**为最小单位：一个已完成的回合，对应一条 UsageTurn，记录开始/结束时间、耗时、模型、token（输入/输出/推理/缓存读/缓存写）与成本；按 `(node_id, session_id, turn_id)` 幂等写入。

**采集器不复制会话状态**：每次同步只读 agent 的 `session.list` / `session.children` / `session.messages`，从消息里派生出轮次。引擎仍然是运行的唯一事实来源。

| 表 | 存什么 |
|----|--------|
| `usage_sessions` | 会话级维度：归属、标题、引擎、模型、首次/最后活动、引擎自报汇总 |
| `usage_turns` | 一行一个已完成轮次：耗时、token、成本、outcome |
| `usage_sync_state` | 每节点最近一次同步结果、错误、新鲜度 |
| `usage_lease` | 采集器的全局单行租约（多实例下只有一个实例在采） |

## 采集流程

```mermaid
graph TB
  E["session.execution.* 结束事件"] --> N["nudge 单会话同步"]
  T["周期扫描"] --> S["usage collector"]
  N --> S
  S -->|"session.list / messages"| A["节点 agent"]
  S --> W["usage_turns / usage_sessions"]
  W --> R["summary / sessions / turns 报表"]
```

- **事件加速**：监听 `session.execution.succeeded/failed/interrupted` 触发单会话同步；事件丢失时由**周期扫描**补。
- **全局租约**：`usage_lease` 是一行租约，多实例下同一时刻只有一个采集者在跑。
- **增量**：用 `last_message_at` 作 watermark；每天对没有新消息的会话轻量复查。
- **核对**：`POST /api/usage/verify` 提供逐会话的 Verify 报告，与引擎自报的会话级汇总（reported）对比，看 computed / diff。

## 报表接口

| 接口 | 作用 |
|------|------|
| `GET /api/usage/summary` | 汇总：totals、buckets，可按天/小时分组（`group_by=hour`）、按项目/节点/模型筛选 |
| `GET /api/usage/sessions` | 会话级汇总列表（分页） |
| `GET /api/usage/sessions/{node}/{session}` | 单会话明细：computed / reported / diff |
| `GET /api/usage/sessions/{node}/{session}/turns` | 逐轮次明细 |
| `GET /api/usage/status` | 采集状态：各节点同步结果、租约持有人、数据时间范围 |
| `POST /api/usage/verify` | 逐会话核对（可 repair） |

**统计口径**：token 与成本可能来自引擎上报、也可能由 Lework 计算（`tokens_known` / `cost_known` 区分）；成本按币种并列（不换汇）；fork 复制来的历史轮次标记 `copied`，不算当前会话实际执行的轮次。时间按用户的时区分桶（支持 `group_by=hour`）。

## 依据

> 依据：`backend/internal/controlplane/usage/collector.go:1-45`、`backend/internal/controlplane/store/usage.go:14-107`、`backend/internal/controlplane/api/usage.go:310-360`、`backend/internal/controlplane/api/usage.go:660-750`、`backend/internal/controlplane/store/migrate.go:30-42`
