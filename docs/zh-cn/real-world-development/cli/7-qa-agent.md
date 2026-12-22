---
title: "第 7 课 - 创建并使用 QA 代理"
description: "创建将 Issue需求、quality-checks 技能和 Playwright MCP整合在一起的 QA 自定义代理。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks`技能运行自动检查，并使用 Playwright MCP在浏览器中观察筛选体验。现在将这些能力整合到一个具有明确 QA 流程的自定义代理中。

在本课中，你将：

- 了解自定义代理如何与指令、技能和 MCP工具协作。
- 创建并检查可复用的质量保障配置。
- 选择 QA代理并根据筛选 Issue审查其发现。

## 场景

Tailspin Toys希望在创建拉取请求（PR）前，一致地审查需求、代码质量、自动检查、测试覆盖和浏览器行为。自定义代理可以协调 QA流程并提供可复用报告。

## 什么是自定义代理？

自定义代理是在 Markdown 配置中定义的 Copilot 专用版本。配置描述代理的用途、指令和可用工具。本研讨会将在 `.github/agents/qa.agent.md`中定义 QA角色，并在 Copilot CLI中选择它。

自定义项的用途各不相同：仓库指令描述团队标准，`quality-checks`技能封装可重复检查，Playwright MCP提供浏览器工具，QA配置说明如何使用这些能力评估需求并报告发现。它不会取代这些能力，也无需另一段对话。

## 创建 QA配置

在创建功能 PR前，请 Copilot创建可复用的 QA配置。该配置应定义 QA执行的检查及必须遵守的边界。

1. 返回 Codespace，确认筛选对话处于 Interactive 模式。
2. 请默认代理创建新的自定义代理：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置

使用新代理前，应审查其配置，确认 Copilot已捕获预期的 QA流程和边界。这样可避免代理在你只希望验证功能时改变功能。

1. 输入 `/diff`并打开 `.github/agents/qa.agent.md`。
2. 阅读前置数据。`description`是必需的；`name`为可选，但包含该字段可为代理提供清晰的显示名称。
3. 阅读配置指令，确认 QA会从需求开始、遵循仓库指令、运行 `quality-checks`技能并使用 Playwright MCP。
4. 确认 QA会提供支持证据、更改实现代码前必须询问，并且不会提交更改或创建拉取请求。
5. 如果生成的配置遗漏了任何职责或边界，请先请默认代理修改，再继续。

## 针对 Issue运行 QA

Copilot CLI 会在对话开始时加载项目代理。创建配置后恢复筛选对话，再选择 QA，让它使用已在上下文中的 Issue 和规划决策。

1. 使用以下提示启用代理：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 由于代理刚创建，可能不会立即出现在可用代理列表中，但它确实存在，上述命令会激活它。

2. 使用以下提示，请 QA代理审查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA代理开始工作！
4. 工作完成后，阅读它提供的报告。

## 总结和后续步骤

你已向工作流添加可复用的专用角色，并审查了其工作。本课中，你：

- 了解了自定义代理如何与指令、技能和 MCP工具协作。
- 创建并检查了可复用的质量保障配置。
- 选择了 QA代理，并根据筛选 Issue审查了其发现。

现在实现、技能更新、QA配置、测试和验证报告都已准备好供审查。接下来，[将它们整合到功能 PR中并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义代理][create-agents]
- [自定义代理配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
