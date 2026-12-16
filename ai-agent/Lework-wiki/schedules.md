---
title: 计划任务：定时让 Agent 干活
description: Lework 计划任务的三种节奏（daily / weekly / interval）、时区与下一次触发计算、跨实例租约与幂等防重、运行记录状态（pending/sent/failed/skipped）、触发后推送，以及 lework ctl schedule 的命令行用法。
type: 项目 Wiki
---

# 计划任务

## 是什么

**计划任务 = 按项目配置的定时 prompt。** 到点后，调度器在该项目的某个在线节点上创建一个会话（或复用会话）并发出一条 prompt。一个计划只保存「什么时候发、发到哪、发什么」，不保存执行状态。

| 节奏 | 参数 | 说明 |
|------|------|------|
| `daily` | 时、分 | 每天固定时刻触发（按计划自带的时区） |
| `weekly` | 星期几、时、分 | 每周指定星期几触发 |
| `interval` | 分钟数（最小 5 分钟、最大 7 天） | 从锚点起按固定间隔触发 |

还有：`enabled` 开关、`notify_mode`（`always` 每次推 / `keyword` 命中关键词才推）、`notify_keyword`。

## 调度与防重

```mermaid
stateDiagram-v2
  [*] --> pending: 占位（occurrence 唯一）
  pending --> sent: prompt 已提交给节点
  pending --> failed: 建会话 / 发 prompt 失败
  pending --> skipped: 错过触发窗口，不补跑
  sent --> [*]
```

- **NextRunAt 与 Enabled 共用 `idx_schedules_due` 索引**，调度器每轮扫一遍到期且未被租用的行。
- **跨实例防重靠租约**：`LeaseOwner / LeaseUntil` 是一对字段，领取是一条条件 UPDATE，只有租约空闲或过期时 `RowsAffected` 才为 1。
- **双重防重**：`(ScheduleID, OccurrenceKey)` 唯一索引 + prompt 幂等键，重复 tick / 租约过期接手 / 手动重试只会拿到同一行。
- **错过窗口记 `skipped`，不补跑**；`sent` 只代表 prompt 已下发，完成状态仍以会话与推送通知为准。
- 无在线节点时记 `skipped`。

## 运行记录与推送

每次触发记一条 ScheduleRun：`Trigger`（`scheduled` 手动为 `manual`）、`Status`（`pending` / `sent` / `failed` / `skipped`）、`ErrorCode`、`ErrorMsg`、`ScheduledAt`、`SessionID`。

`GET /api/schedules/{id}/runs` 返回最近的触发记录。命中 `keyword` 时只在该次运行的最终回复命中关键词才推送。

## API 与命令行

| 接口 | 作用 |
|------|------|
| `GET/POST /api/schedules` | 列出 / 创建计划 |
| `PATCH/DELETE /api/schedules/{id}` | 修改 / 删除 |
| `POST /api/schedules/{id}/run` | 立即运行 |
| `GET /api/schedules/{id}/runs` | 运行记录 |

节点上也可以用 `lework ctl schedule`：`list` / `get` / `create`（`--daily`、`--weekly`、`--every` 三选一互斥）/ `update` / `run` / `runs` / `output`（打印最近一次运行会话的最终回复）/ `delete`。

## 依据

> 依据：`backend/internal/controlplane/store/schedules.go:17-108`、`backend/internal/controlplane/schedule/next.go:1-60`、`backend/internal/controlplane/schedule/executor.go:25-60`、`backend/internal/controlplane/api/api.go:255-260`、`docs/operations/control-plane.md:446-484`
