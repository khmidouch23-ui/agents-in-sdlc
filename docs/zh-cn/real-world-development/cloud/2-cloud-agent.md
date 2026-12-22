---
title: "练习 2 - GitHub Copilot 云代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

很少有组织不会受技术债务困扰。这可能是尚未解决的安全问题、需要更新的旧代码，或者因没有时间实现而长期搁置的功能请求。GitHub Copilot 云代理可以执行更新代码、添加功能等任务，且流程具有自主性。代理完成工作后，会生成一个供人类开发人员审查的草稿 PR。这样可以卸载繁琐任务、加快开发过程，并让开发人员专注于更宏观的工作。

你将通过 Copilot 云代理探索以下内容：

- 自定义代码生成环境。
- 确保操作安全执行。
- 明确限定 Issue 范围的重要性。
- 将 Issue 分配给 Copilot。

## 场景

Tailspin Toys 希望处理一些技术债务。最初负责创建网站第一版的承包商留下了不理想的文档——准确地说，文档几乎完全缺失。作为第一步，他们希望为应用中的所有导出函数添加 TSDoc 文档注释。

此外，设计团队已准备好改进游戏发现体验。他们希望每个游戏详情页展示相关游戏，即同一类别中的其他游戏，以便用户继续浏览。此时无需完善实现，只需为 UX 验收测试提供可用方案。该功能目前是阻碍，但此刻还有其他优先级更高的 Issue。

这两项任务很容易长期被降级优先级，且非常适合交给 Copilot 云代理。云代理可以异步处理，让开发人员专注于其他任务，之后再审查 Copilot 的工作并确认一切符合预期。

## 介绍 GitHub Copilot 云代理

[GitHub Copilot 云代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以在后台执行任务，其方式与人类开发人员相近。与人类协作一样，也可以通过多种方式完成，例如[将 GitHub Issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求跟踪进度，设置环境并开始处理任务。你可以在会话运行中或结束后查看它的工作。一旦解决方案准备好供你审查，Copilot 会在拉取请求中提及你！

## 明确限定指令范围的重要性

GitHub Copilot 并不神奇，也无法跳过思考。即使看似简单的操作，在深入分析后也可能有复杂之处，因此[分配给 Copilot 云代理的任务应注意范围限制][cloud-agent-best-practices]。应将它视为 AI 结对编程伙伴：分阶段工作、学习、试验并不断调整。引入生成式 AI 不会改变软件开发的基本原理。

## 此仓库中的自定义指令

前面的练习介绍了自定义指令及其如何指导 Copilot。如果你已经完成了自定义指令实践，应已看到 `.github/copilot-instructions.md` 的实际作用；否则，现在可以快速查看。将工作分配给 Copilot 云代理前，请只读浏览仓库中已有的指令文件，以便稍后观察其影响。

在仓库的 GitHub Web UI 中或已运行的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md` - 审查 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md` - 留意将这些指令限定到 `**/*.test.ts` 文件的 `applyTo` 前置数据。

下一节将 Issue `Code lacks documentation` 分配给云代理后，请留意生成的拉取请求中是否包含 TSDoc 文档注释、TypeScript 约定和注释头；这些内容都来自上述指令文件。在后续练习审查 PR 时会再次强调这一点。

## 为 Copilot 云代理设置开发环境

无论由谁编写代码，通常都需要特定环境和一些设置脚本，以确保环境处于可用状态。将任务分配给同样以 SWE 式方式执行任务的 Copilot 时也是如此。

云代理执行工作时使用 [GitHub Actions][github-actions] 环境。你可以创建[特殊设置工作流][setup-workflow]来自定义该环境，并将其配置在 `.github/workflows/copilot-setup-steps.yml` 中，使其在开始工作前运行。这样可以访问所需的开发工具和依赖项。实验已预先配置此工作流，以保证流程顺畅并实现学习目标。它可确保 Copilot 获得 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及供单个 Astro 应用使用的已迁移并初始化的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从仓库的 "Actions" 标签页测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限设置为执行所需步骤的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果希望在设置步骤中克隆仓库，例如安装依赖项，需要 `contents: read` 权限。如果设置步骤不克隆仓库，Copilot 会在步骤完成后自动执行。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端 / 应用设置 - Node.js（整个应用现在使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，确保构建和测试有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

该文件看起来和其他 GitHub 工作流文件一样，但有几个关键点：

- 它包含一个名为 `copilot-setup-steps` 的任务。Copilot 开始处理拉取请求前，该任务会在 GitHub Actions 中执行。
- 留意 `workflow_dispatch` 触发器。它允许你从仓库的 **Actions** 标签页手动运行工作流；这样可以测试工作流是否成功运行，而不必等待 Copilot 自动运行。

## 添加文档

虽然大家都明白文档的重要性，但大多数项目要么文档过时，要么完全缺失。这类技术债务常常得不到处理，既会降低生产力，也会增加维护代码库或引入新开发人员的难度。幸运的是，Copilot 擅长创建文档，因此这是一个适合交给 Copilot 云代理的 Issue。代理会在后台生成所需文档。在后续练习中，你会审查其成果。

1. 在新浏览器标签页中打开 github.com 上的仓库。
2. 选择 **Issues** 标签页。
3. 选择 **New issue** 打开新 Issue 对话框。
4. 选择 **Blank issue** 创建空白 Issue。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建 Issue。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

  ![将 Copilot 分配给 Issue](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

  ![Copilot 分配详情](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests** 标签页。
11. 打开新生成的拉取请求（PR）；其标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中没有新 PR，请稍等片刻后刷新浏览器窗口。
12. 几分钟后，Copilot 应已创建待办事项列表。

> [!NOTE]
> Copilot 的待办事项可能需要几分钟才会出现在 PR 中。Copilot 正在创建环境（运行前述工作流）、分析项目，并确定处理问题的最佳方案。

13. 审查该列表及其计划完成的任务。
14. 向下滚动拉取请求时间线，你会看到 Copilot 已开始处理 Issue 的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 如果看不到最新状态指示器，可能需要刷新窗口。

16. 留意你可以在实时会话中滚动查看 Copilot 如何解决问题，包括探索代码、理解状态、暂停思考并决定合适的方案，以及创建代码。

整个过程可能需要几分钟。Copilot 云代理的主要目标之一是异步执行任务，让你可以专注于其他工作。接下来将利用该特性：先将另一项任务分配给 Copilot 云代理，再将注意力转向编写代码，为应用添加功能。

## 向游戏详情页添加相关游戏区域

正如前面所强调，GitHub Copilot 云代理的一大优势是工作拆分：你可以专注于一组任务，而它专注于另一组。虽然为设计团队添加相关游戏区域可能不需要很长时间，但节省出的时间仍可用于其他任务。现在将任务分配给 Copilot 云代理！

1. 在 github.com 上返回仓库。
2. 选择 **Issues** 标签页。
3. 选择 **New issue** 打开新 Issue 对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为：`Show related games on the game details page`
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create** 创建 Issue。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

  ![将 Copilot 分配给 Issue](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

片刻之后，第一个评论中应会出现一组 👀，表示 Copilot 已开始处理！

![Copilot 使用眼睛表情符号表示正在处理 Issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理第二个请求！Copilot 云代理的工作方式类似于 SWE，因此不必持续监控，只需在完成后审查即可。现在将注意力转向创建和使用自定义代理。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云代理][copilot-agents]。借助云代理，你可以将 Issue 异步分配给 Copilot 执行。可以利用它处理技术债务、创建新功能，或协助从一种框架迁移到另一种框架。

你已了解以下概念：

- 自定义代码生成环境。
- 确保操作安全执行。
- 明确限定 Issue 范围的重要性。
- 将 Issue 分配给 Copilot。

现在云代理正在后台认真工作，我们可以转向创建和使用自定义代理。[Copilot 云代理也可以使用 MCP 服务器][cloud-agent-mcp]，并能读取已在前面模块中介绍的自定义指令。

## 资源

- [关于 Copilot 云代理][copilot-agents]
- [将 GitHub Issues 分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[github-actions]: https://docs.github.com/actions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
