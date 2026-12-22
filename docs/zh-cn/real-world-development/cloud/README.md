---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot 云代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot 云代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** 可以让 GitHub Copilot 在云中异步工作。你在 GitHub 上分配工作，云代理会在后台处理：探索仓库、修改代码并创建拉取请求，而你可以继续处理其他事项。

在这些练习中，你会添加云代理需要遵循的自定义指令，然后分配一个 GitHub Issue，让它实现相应工作。你将审查并使用自定义代理来塑造代理的工作方式，在代理仪表板中监控和引导会话，最后审查拉取请求并迭代处理结果。

## 练习

| Exercise | Topic | Description |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建仓库和 Codespace |
| [1. 自定义指令][ex1] | 上下文 | 添加云代理应遵循的自定义指令 |
| [2. 云代理][ex2] | 异步代理 | 将 Issue 分配给 Copilot 云代理 |
| [3. 自定义代理][ex3] | 专用代理 | 审查并使用自定义代理 |
| [4. 管理代理][ex4] | 监控 | 监控和引导代理会话 |
| [5. 迭代][ex5] | 审查 | 审查 PR，迭代 Copilot 的工作并选择后续步骤 |

## 先决条件

参加本研讨会前，请确保具备以下条件：

- [ ] 已拥有 GitHub 帐户，并使用有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 已为帐户或组织启用 Copilot 云代理

> [!TIP]
> 没有付费计划？经验证的学生可通过 [GitHub Education][callout-student-plan-education] 免费获取 GitHub Copilot。**Copilot Student** 计划包含代理、MCP、代码审查和 Copilot CLI 功能，足以完成本研讨会中的所有练习。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Copilot 云代理适用于 **Copilot Student、Pro、Pro+、Business 和 Enterprise**——除 Copilot Free 外的所有计划。在 Copilot Business 或 Enterprise 计划中，管理员必须为组织启用该功能。

> [!NOTE]
> 本工作流不涵盖 MCP。如需了解如何通过 Copilot 使用 MCP 服务器，请参阅 [CLI 工作流](../cli/) 或 [VS Code 工作流](../vscode/)。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
