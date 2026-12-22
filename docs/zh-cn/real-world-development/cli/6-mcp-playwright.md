---
title: "第 6 课 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中检查或配置 Playwright MCP，并使用浏览器浏览筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

正如前面所强调，编写代码不仅仅是编写代码。我们还需要处理数据、外部服务，并允许 Copilot 使用更多自动化能力。这正是 MCP 服务器发挥作用的地方。MCP 服务器让 Copilot 可超越 CLI 内置能力，获得更多工具和服务。

在本课中，你将：

- 了解 Model Context Protocol（MCP）以及 Copilot CLI 如何使用它。
- 在尚未配置时添加 Playwright MCP 服务器。
- 请代理驱动浏览器并浏览筛选功能。

## 场景

单元测试和端到端测试固然重要，但验证 UI 更新还需要实际与 UI 交互。你希望让 Copilot像普通用户一样使用正在开发的网站，以进一步自动化更改并更有信心确认更新符合预期。

## 什么是 Model Context Protocol（MCP）？

[Model Context Protocol（MCP)][mcp-blog-post]为 AI 代理提供了与外部工具和服务通信的方式。通过 MCP，AI 代理可以实时与外部工具和服务通信，并访问最新信息或代你执行操作。

这些工具和资源通过 MCP 服务器访问，MCP 服务器充当 AI代理与外部工具和服务之间的桥梁。每个 MCP 服务器代表一组不同的工具和资源。

几个常见的 MCP 服务器包括：

- **[GitHub MCP Server][github-mcp]**：提供用于管理 GitHub 仓库、Issue 和拉取请求的 API。
- **[Playwright MCP Server][playwright-mcp-server]**：使用 Playwright 提供浏览器自动化。

还有许多其他 MCP 服务器。GitHub 提供 [MCP registry][mcp-registry]以便发现并贡献生态系统。

> [!CAUTION]
> 应像对待项目中的其他依赖项一样对待 MCP 服务器。使用前应审查源代码、验证发布者并考虑安全影响。

## 添加 Playwright MCP 服务器

如果尚未配置 Playwright MCP 服务器，请添加它，以便 Copilot像用户一样与网站交互。

> [!NOTE]
> 如果 Copilot CLI 已配置 Playwright MCP，请跳过以下设置步骤并继续下一节。

1. 返回 Codespace。
2. 在 Copilot CLI 中输入以下命令打开 MCP服务器添加对话框：

   ```plaintext
   /mcp add
   ```

3. 名称输入 `playwright`，然后按 <kbd>Tab</kbd>。
4. 按 <kbd>Enter</kbd>确认服务器类型为 **STDIO**，再按 <kbd>Tab</kbd>。
5. 在 **Command** 对话框中粘贴：

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存新 MCP服务器。
7. 按 <kbd>Esc</kbd>退出 MCP 对话框。

## 请 Copilot通过 Playwright 浏览功能

之前你已手动确认功能符合预期。现在使用 Copilot提供的 Playwright MCP 服务器完成相同验证！

1. 使用以下提示，请 Copilot 使用 Playwright MCP 验证功能：

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 实际上不必明确要求 Copilot使用 MCP服务器，通常它会自行判断。但既然已知应使用哪个工具，主动指出也有好处，可提高一致性并节省 token。

2. 观察 Copilot在浏览器中列出其执行的各项步骤，以确认功能正常。
3. 阅读报告并确认一切符合预期。

Copilot 会启动服务器、使用 Playwright 与网站交互、停止服务器并提供报告。

## 总结和后续步骤

恭喜，你已在 Copilot CLI中使用 Playwright MCP 服务器，在真实浏览器中浏览功能！回顾一下，你：

- 了解了 Model Context Protocol（MCP）以及 Copilot CLI如何使用它。
- 在尚未配置时添加了 Playwright MCP 服务器。
- 请代理驱动浏览器并浏览筛选功能。

接下来，[创建 QA 自定义代理][next-lesson]，将技能和浏览器工具整合到专用角色中。

## 资源

- [MCP 是什么，为什么大家都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [向 Copilot CLI 添加 MCP 服务器][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
