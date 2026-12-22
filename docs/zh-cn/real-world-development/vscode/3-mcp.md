---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：代理模式][previous-lesson] · [下一课：自定义代理 →][next-lesson]

你刚刚使用 Agent Mode 构建了筛选功能。在创建拉取请求前，应确认它在浏览器中确实可用。无需手动逐步操作，可连接 **Playwright MCP 服务器**，让 Copilot 驱动真实浏览器测试功能，然后发布分支并创建 PR。

在本练习中，你将：

- 了解 Model Context Protocol（MCP）以及 MCP 服务器如何通过新工具扩展 Copilot，
- 将 Playwright MCP 服务器添加到工作区，
- 请 Copilot 使用它在浏览器中手动测试筛选功能，
- 发布分支并为筛选工作创建拉取请求。

## 什么是 Model Context Protocol（MCP）？

Agent Mode 可以访问编辑器之外的资源后，其能力会大幅增强。Model Context Protocol（MCP）正是实现这一点的标准方式：让 Copilot 与外部工具和服务通信。

![显示 Agent Mode 内部工作原理及其如何与上下文、LLM 和工具交互的示意图，包括 MCP 服务器和 VS Code 扩展提供的工具](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)为 AI 代理提供了与外部工具和服务通信的方式。通过 MCP，AI 代理可以实时与外部工具和服务通信，并访问最新信息（资源）或代你执行操作（工具）。

这些工具和资源通过 MCP 服务器访问，MCP 服务器充当 AI 代理与外部工具和服务之间的桥梁。MCP 服务器负责管理代理与外部工具（如现有 API 或本地工具和 npm 包）之间的通信。每个 MCP 服务器代表一组不同的工具和资源。

几个常见的 MCP 服务器包括：

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：提供用于管理 GitHub 仓库的 API，可执行创建仓库、更新仓库以及管理 Issue 和拉取请求等操作。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：使用 Playwright 提供浏览器自动化，可导航网页、填写表单和选择按钮等。

还有许多其他 MCP 服务器，可提供不同工具和资源。GitHub 提供 [MCP registry](https://github.com/mcp)，便于发现和贡献生态系统。

> [!CAUTION]
> 对于安全而言，应像对待项目中的其他依赖项一样对待 MCP 服务器。使用前应仔细审查源代码、验证发布者，并考虑安全影响。只使用可信服务器，并谨慎授予敏感资源或操作的访问权限。

## 审查 MCP 配置

`.vscode/mcp.json` 文件配置此 VS Code 工作区可用的 MCP 服务器。

1. 在 Codespace 中打开 `.vscode/mcp.json`。
2. 应能看到已为你配置的 `github`服务器：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

项目模板自带此 `github` 配置，这就是上一练习中 Copilot 能读取待办事项的原因。它使用[远程 GitHub MCP server][remote-github-mcp-server]；无需本地安装，VS Code 会通过 HTTP连接，并在 Copilot 首次使用工具时提示使用 GitHub 完成身份验证。

## 添加 Playwright MCP 服务器

现在添加第二个服务器。[Playwright MCP server][playwright-mcp-server]可为 Copilot 提供可控制的浏览器，正好用于测试功能。

1. 在 `.vscode/mcp.json` 中的 `github` 旁添加 `playwright`：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. 保存文件。

与远程 `github`服务器不同，`playwright`是**本地**服务器：VS Code 会通过运行 `npx @playwright/mcp@latest` 在本机启动它。`--headless` 标志要求无窗口运行浏览器；由于 Codespace 没有桌面，必须使用此模式。

> [!NOTE]
> Tailspin Toys 项目已使用 Playwright 进行端到端测试，因此所需浏览器通常已安装。如果 Copilot 报告缺少浏览器，请运行 `npx playwright install chromium`后重试。

## 启动并信任服务器

VS Code 会**按需**启动 MCP 服务器：Copilot 首次需要某服务器的工具时，VS Code 会启动它并询问是否信任。

1. 在 `.vscode/mcp.json` 中，`playwright`条目上方会出现 **Start** 操作。选择它立即启动服务器，并确认配置正确。
2. 如果 VS Code询问是否信任服务器，请审查配置并选择信任，以便服务器启动。

手动启动是可选的；若跳过此步骤，VS Code 会在下一步 Copilot 首次需要工具时启动服务器并提示信任。

## 测试筛选功能

[Playwright MCP server][playwright-mcp-server]可为 Copilot 提供真实浏览器，而不必由你逐步操作。代理可以打开页面、导航、应用筛选并读取结果，然后总结所见。这是确认功能按预期运行且无需离开对话的最快方式。

底层中，Playwright MCP 服务器使用页面的[无障碍树][playwright-mcp-server]而不是截图。这意味着代理会像辅助技术一样根据结构化、带标签的元素（按钮、链接、列表项）进行推理，因此快速功能检查也可作为轻量级无障碍检查。

服务器连接且应用运行后，请 Copilot 测试刚实现的筛选功能：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot 会通过 Playwright MCP 服务器启动浏览器，逐步执行并报告结果。根据 Issue 中的验收标准阅读其摘要；如果发现问题，可提出后续问题或要求它修复代码，再创建拉取请求。

> [!NOTE]
> 此测试要求应用运行在 `http://localhost:4321`。如果已停止开发服务器，请先重新启动再发送提示。Copilot 首次使用 Playwright MCP 服务器时可能需要下载浏览器；如果报告缺少浏览器，请运行 `npx playwright install chromium`后重试。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

确认功能正常后，即可创建拉取请求（PR）供团队审查。第一步是发布 `filtering-vscode` 分支。

1. 在 Codespace 中打开 **Source Control** 面板，并审查 Copilot 所做的更改。
2. 选择 **+** 图标暂存更改。
3. 使用 **Sparkle** 按钮生成提交消息。

   ![显示已修改内容的 Source Control 面板截图](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish** 将分支推送到仓库。

## 创建拉取请求

可以通过 github.com 或 GitHub 命令行界面（CLI）创建拉取请求。既然已经使用 GitHub Copilot，就让它代你创建 PR。它会找到相关 Issue，并建立关联。

1. 打开 Copilot Chat 面板，选择 **New Chat** 开始新会话。
2. 确保代理下拉列表中选择 **Agent**，让 Copilot 使用 GitHub 工具。
3. 请 Copilot 创建 PR：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 根据需要选择 **Continue**，允许 Copilot 收集信息并执行操作。首次使用 GitHub 工具时可能提示进行 GitHub 身份验证，请按提示允许。
5. 留意 Copilot 如何搜索 Issue、找到正确的 Issue 并创建 PR。
6. 选择 Copilot 生成的链接审查拉取请求，但暂时**不要合并**。

## 总结和后续步骤

恭喜！本练习中，你：

- 了解了 Model Context Protocol（MCP）以及 MCP 服务器如何通过新工具扩展 Copilot，
- 将 Playwright MCP 服务器添加到工作区，
- 在发布前使用浏览器手动测试筛选功能，
- 发布分支并为筛选工作创建拉取请求。

你使用 MCP 服务器**测试**了功能，但 MCP 只是扩展 Copilot 的一种方式。接下来，[创建自定义代理][next-lesson]以简化无障碍审查等专注任务。

## 资源

- [MCP 是什么，为什么大家都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code 中的 MCP 服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
