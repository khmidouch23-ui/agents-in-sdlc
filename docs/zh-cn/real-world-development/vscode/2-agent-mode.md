---
title: "练习 2 - 使用 Copilot Agent Mode 添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用中的最简单更新通常也需要修改多个文件并执行测试等操作。作为开发人员，你的流程通常包括查找所有相关文件、进行更改、运行测试、调试、确定遗漏的文件，再次更新……如此循环。

这正是 Copilot Agent Mode 发挥作用的地方。

Copilot Agent Mode 会在 IDE 中更自主地执行任务。它的行为类似开发人员：先探索现有项目结构，执行必要更新，运行测试等任务，并自动修复发现的问题。下面了解如何使用 Agent Mode 为网站添加新功能。

> [!NOTE]
> 虽然名称相似，Agent Mode 和云代理面向两种不同体验。Agent Mode 在 IDE 中执行任务，可快速反馈和交互；云代理作为结对编程伙伴，通过 Issues 和拉取请求异步协作。

在本练习中，你将了解：

- Copilot Agent Mode 如何探索项目、识别相关文件并协调修改。
- GitHub Copilot Agent Mode 如何跨 UI 和数据层实现新功能。
- 如何在合并到代码库前审查 Copilot Agent Mode 生成的更改和测试。

## 场景

随着游戏数量增加，你希望用户可以按类别和发行商筛选。上一练习已经添加了发行商辅助函数，现在将使用 Copilot Agent Mode 完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

修改前，先浏览 Tailspin Toys 网站，了解当前功能。

该网站是面向开发者主题桌游的众筹平台，允许用户列出游戏并展示游戏详情。它是一个单体 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在前置数据中直接查询本地 SQLite 数据库；没有独立的后端 API 或客户端 UI 框架。可复用的数据访问辅助函数位于 `src/lib/`，交互通过使用标准 DOM API 的少量限定作用域 Astro `<script>` 添加。

### 启动网站

为了便于运行网站，仓库提供了 `npm run dev`任务，用于启动单个 Astro 开发服务器。可在 GitHub Codespace 中按以下步骤运行：

1. 返回 Codespace。上一练习后应已回到 `main` 分支。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开 Codespace 中的新终端。
3. 为筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，应会看到包含 URL 的横幅，类似：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现对话框提示打开 `http://localhost:4321`，请选择 **x** 关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux）并选择终端中的 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 使用 Codespace 时，选择 Codespace 终端中的 localhost 链接会自动跳转到 `https://<your-codespace-name>-4321.app.github.dev/`。这是通往当前托管 Web 服务器的私有隧道。

### 浏览网站

网站运行后，可以浏览其功能。主要功能包括：

- **首页**：展示带标题、图片和描述的桌游列表。
- **游戏详情页**：选择游戏后进入详情页，可查看标题、描述、发行商和类别等信息。

## 使用 Copilot 浏览待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始全新对话。模式和模型选择因练习而异，相关说明会在各步骤中注明。

网站的初始实现已可运行，但我们希望通过添加新功能增强它。先浏览待办事项。设置模板时，仓库会自动创建 Issue；请 GitHub Copilot 展示这些事项。

1. 在 Chat 视图的代理下拉列表中选择 **Agent**。**Agent** 会自主规划并跨文件实现更改、运行终端命令并调用工具。

   ![显示 Chat 视图中代理选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会的作者并不表示偏好某个特定模型。构建本研讨会时使用的是 Claude Sonnet 4.5，因此示例会提及该模型。我们希望你得到的代码建议相对一致，但由于 LLM 具有概率性，实际建议可能与研讨会说明不同，这是正常现象。

> [!NOTE]
> 由于 LLM 的概率性，Copilot 使用的 MCP 命令可能不同，但通常仍可完成任务。

3. 向 Copilot发送提示，查看 GitHub 仓库中的待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue** 运行列出所有 Issue 的命令。
5. 审查生成的 Issue 列表。

留意 Copilot 会根据对用户最有帮助的程度对事项进行排序。

## 审查指令文件

在启动代理生成代码之前，适合先审查用于向 Copilot 提供工作上下文的指令文件。你将使用包含如何为网站添加功能的上下文的[用户界面（UI）](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)文件。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 留意其中关于添加功能的整体指导，包括：
   - 架构概览。
   - 组件设计、可测试性和无障碍原则。
   - 指向特定文件类型指令的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指令文件可以引用其他指令文件和项目中的文件。路径相对于指令文件所在位置。这便于复用，并可将复杂指令拆分为更易管理的小块，同时提供示例和模板。

## 实现筛选功能

要完成筛选，应用至少需要进行三项更新：

- 在数据层（`src/lib/`）添加或完善剩余筛选逻辑。
- 为筛选行为添加或更新测试。
- 更新游戏列表页以引入筛选 UI。

此外，合并到代码库前，测试必须运行且通过。Copilot Agent Mode 可以完成这些任务！

1. 可以继续当前 Copilot 对话，也可以选择 **New Chat**开始新对话。
2. 选择 **Add Context**、**Instructions**，然后选择 **ui** 指令文件。

   ![选择 UI 指令文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确保 Chat 视图的代理下拉列表中仍选择 **Agent**。

   ![显示 Chat 视图中代理选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 确保仍选择 **Claude Sonnet 4.5** 模型。
5. 根据待办事项中的相关 Issue 使用以下提示，请 Copilot 实现筛选功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 如何先探索项目、定位所需功能相关的文件。它会找到数据层辅助函数、UI 和测试，然后开始修改文件并运行测试。

   ![显示 Copilot 浏览项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行探索项目、修改文件、运行测试等多项任务。根据任务复杂度和代码库规模，可能需要几分钟。过程中，代码编辑器可能出现 **Keep** 和 **Undo** 按钮。完成后，所有更改都会分别提供 **Keep** 或 **Undo**，无需在工作进行时逐一选择。

7. 根据 Copilot 提示，选择 **Continue**运行测试。

   ![Copilot Chat 确认运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能出现暂停，甚至看到测试失败。这是正常现象！Copilot 会在代码生成和测试之间反复执行，直到任务完成且未发现错误。

   ![Copilot Agent Mode 完成的 Chat 会话截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 浏览生成的代码，检查潜潜在问题。

> [!CAUTION]
> 请始终审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行的网站的浏览器窗口，浏览新功能！
11. 确认一切正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习介绍了如何使用 GitHub Copilot Agent Mode 为 Tailspin Toys 网站添加新功能。你已了解：

- GitHub Copilot Agent Mode 如何跨 UI 和数据层实现新功能。
- Copilot Agent Mode 如何探索项目、识别相关文件并协调更改。
- 如何在合并代码前审查 Agent Mode 生成的更改和测试。

现在，[使用 Playwright MCP 服务器测试功能][next-lesson]并为其创建拉取请求。

### 加分探索练习 - 实现分页

随着游戏数量增加，需要启用分页。使用本练习学到的技能，请 Copilot 更新网站以实现分页。可考虑：

- 遵循现有最佳实践，包括使用现有指令文件。
- 确定分页实现方式：允许用户选择页面大小，还是固定页面大小。
- 编写提示时，为 Copilot 提供实现所需的清晰指导。
- 可能需要与 GitHub Copilot迭代，要求更改并提供上下文。这是使用 Copilot 时的正常流程。

## 资源

- [Copilot ask、edit 和 agent 模式：作用及使用场景][choose-mode]
- [VS Code 中的 Agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
