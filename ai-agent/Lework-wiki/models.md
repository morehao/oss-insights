---
title: 模型与 Provider：目录、切换与节点默认模型
description: Lework 的模型管理：模型目录从节点引擎实时读取、会话级模型切换、节点默认模型、自定义 OpenAI 兼容 Provider 与密钥，以及模型配置文件的边界。
type: 项目 Wiki
---

# 模型与 Provider

## 模型属于节点

**模型与 Provider 是「某台电脑的 OpenCode 配置」，不是控制面的全局资源。** 模型目录从节点引擎实时读取（不是控制面缓存），因此目录必填：同一节点不同项目可见的模型可能不同。入口在节点的「模型与 Provider」页（三端同一信息架构）。

| 概念 | 说明 |
|------|------|
| 模型目录 | 从引擎配置实时读取的可选模型，按 provider 分组 |
| 默认模型 | 节点的默认模型（`model.default.set`） |
| Provider | OpenAI 兼容的供应商配置：name / base_url / model_id / model_name |
| 凭据 | Provider 的 API Key——存在 OpenCode 自己的凭证库，不落在 overlay 文件里 |
| 会话模型 | 某个会话当前使用的 `provider/model`，可随时切换 |

## 会话级模型选择

新建会话时可以指定模型；已有会话可随时切换（`POST .../model`）。三个引擎都支持：**OpenCode、DSH、Codex**（Codex 从下一轮生效）。

- 模型来自节点引擎当前已配置的模型，不是前端硬编码；
- 未手选时不传模型，交给引擎默认（OpenCode 配置默认 / DSH `catalog.default` / Codex `isDefault`）；
- 首版只切 `provider/model`，不做 variant / reasoningEffort。

## 节点模型配置

节点侧模型配置有一个 overlay 文件（`modelconfig`），**只保存 lework 管理的字段**：默认模型与自定义 Provider。API 密钥不进这个文件。

```mermaid
graph LR
  UI["节点模型与 Provider 页"] --> API["控制面 API<br>/api/nodes/{id}/model-config"]
  API --> AG["agent 协议<br>model.snapshot / provider.save"]
  AG --> OV["modelconfig overlay 文件"]
  AG --> CR["OpenCode 凭证库"]
```

控制面把 `GET /api/nodes/{id}/model-config` 这类请求转发给节点 agent；`provider.save` 只接受 `@opencode/ai/providers/openai-compatible` 这个 OpenAI 兼容包，供自定义 Provider 使用。

## 依据

> 依据：`backend/internal/agentd/modelconfig/overlay.go:1-55`、`docs/design/2026-12-05-model-selection-design.md:1-45`、`docs/design/2026-12-08-node-model-management-design.md:1-40`、`backend/internal/controlplane/api/api.go:219-231`、`backend/internal/controlplane/api/sessions.go:328-410`
