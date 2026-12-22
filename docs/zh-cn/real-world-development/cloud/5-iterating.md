---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理代理][previous-lesson] |
|:--|

## 审查工作成果

在本实验中，你已使用 GitHub Copilot 完成多项改善用户体验和添加功能的任务。你要求 Copilot 为代码添加文档，为设计团队构建相关游戏功能，并实现包括高对比度和浅色模式切换在内的无障碍功能。下面审查代码更改，并在必要时向 Copilot 提供反馈以改进成果。

### 场景

正如前面多次强调的，引入生成式 AI 不会改变软件设计和 DevOps 的基本原则。我们始终需要审查生成的代码，并按正常的 DevOps 流程进行处理。基于此，先审查 GitHub Copilot 为文档、相关游戏功能和无障碍功能提出的建议，然后再向团队开放审查。

## 安全与 GitHub Copilot 云代理

由于 Copilot 云代理异步且无需监督地执行任务，因此实施了若干安全约束：

- Copilot 对仓库只有读取权限，对用于编写代码的分支只有写入权限。
- 云代理在 GitHub Actions 中运行，并会创建独立的临时环境。
- 所有 GitHub Actions 工作流都需要人工批准后才能运行。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

先查看 GitHub Copilot 云代理生成的第一个拉取请求（PR），即为代码添加文档。你将通过 GitHub.com 的标准 PR 界面完成此任务。

> [!NOTE]
> 浏览 PR 时可能会看到警告：GitHub Copilot 已被防火墙阻止。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器。如有需要，可[为 Copilot 云代理自定义或禁用防火墙][agent-firewall]。

1. 返回 github.com 上的仓库。
2. 选择 **Pull Requests** 打开拉取请求列表。
3. 打开标题类似于 **Add missing documentation** 或更具体描述的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 会包含 **[WIP]** 标记。此时请等待 Copilot 完成工作，可能需要几分钟，可以先休息或回顾所学内容。

4. PR 就绪后，选择 **Files changed** 标签页并审查更改。

    ![Files changed 标签页](../../../_images/shared-pr-files-changed.png)

5. 浏览新更新的代码，包括新创建的 TSDoc 文档注释和其他文档。具体更改会有所不同。

    浏览更改时，留意 TSDoc 文档注释、TypeScript 约定和注释头。这些内容来自练习 2 开始时审查的自定义指令文件。

6. 审查完更新且确认无误后，返回 **Conversation** 标签页并向下滚动。
7. 你应看到某些工作流正在等待批准的提示。
8. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流会进入 PR 检查队列。正常情况下，单个 Astro 应用的项目检查应会通过。此过程可能需要几分钟。

## 向 GitHub Copilot 请求更改

与 Copilot 在 PR 上协作不是单向流程。你也可以像提及团队其他成员一样，在 PR 评论或代码行内评论中提及 Copilot；Copilot 会看到这些评论并启动新会话处理反馈。由于结果具有非确定性，无法提供固定的请求文本。以下是一些可要求更新的内容：

- 在每个代码文件顶部添加简要说明文件用途的注释头。
- 在 TypeScript 和 Astro 文件中添加 TSDoc 文档注释。
- 创建 README，说明 Astro 应用结构。

1. 添加一条评论，请求修改生成的文档，并像提及其他用户一样提及 **@copilot**。可以使用上述建议，也可以提出希望在代码库中看到的其他文档改进。
2. 选择 **View Session** 查看 Copilot 执行工作。留意它如何启动新会话进行更新。
3. 可以选择 **Back to pull request** 返回 PR。

    ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，PR 中应出现新的提交。
5. 选择 **Files changed** 标签页审查更改。

可以继续迭代，直到满意为止。满意后，将 PR 从草稿状态转换为就绪状态，并合并到 main 分支。

![将 PR 转为就绪状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在返回 Copilot 为解决“在游戏详情页展示相关游戏” Issue 而生成的 PR。

1. 在 GitHub.com 上返回仓库。
2. 选择 **Pull Requests** 标签页。
3. 选择标题类似于 **Show related games on the game details page** 或更具体描述的 PR。
4. 选择 **Files changed** 标签页审查生成的代码。
5. 审查完更新且确认无误后，返回 **Conversation** 标签页并向下滚动。
6. 你应看到某些工作流正在等待批准的提示。
7. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

8. 工作流会进入 PR 检查队列。正常情况下，单个 Astro 应用的项目检查应会通过。此过程可能需要几分钟。
9. **可选：** 可以切换到此分支，在 Codespace 中手动测试相关游戏功能。打开 Codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已构建相关游戏功能！与之前一样，你可以与 Copilot 云代理迭代协作并请求更新。例如，可以要求 Copilot 调整相关游戏数量，或确保添加注释头和 TSDoc 文档注释（记住：这是在更新自定义指令**之前**分配的任务！）。与之前一样，可以在 **Conversation** 标签页中添加评论提出这些请求，Copilot 会看到评论并启动新会话。

## 审查无障碍功能

最后审查使用自定义无障碍代理实现的无障碍功能。此 PR 应同时包含练习 3 中分配的高对比度模式，以及练习 4 中在 Mission Control 请求的浅色模式。

1. 在 GitHub.com 上返回仓库。
2. 选择 **Pull Requests** 标签页。
3. 选择标题类似于 **Add high contrast mode to website** 或更具体描述的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 会包含 **[WIP]** 标记。此时请等待 Copilot 完成工作，可能需要几分钟。

4. 选择 **Files changed** 标签页审查生成的代码。
5. 审查实现时，特别留意：
   - 用于切换模式的切换 UI 组件。
   - 使用 local storage 持久保存用户偏好。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 审查完更新且确认无误后，返回 **Conversation** 标签页并向下滚动。
7. 你应看到某些工作流正在等待批准的提示。
8. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流会进入 PR 检查队列。正常情况下，单个 Astro 应用的项目检查应会通过。此过程可能需要几分钟。
10. **可选：** 可以切换到 Codespace 中的此分支，手动测试无障碍功能。打开 Codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，并在浏览器中测试高对比度和浅色模式切换，确认其按预期工作，并在页面重新加载后继续保持。

留意自定义无障碍代理如何引导 Copilot 按照无障碍最佳实践实现这些功能。如果发现任何无障碍问题或改进机会，可以像在前一个 PR 中一样，在评论中提及 **@copilot** 请求更新。

## 可选练习 - 继续委派

Cloud agent 最适合处理真实待办事项并让你专注于其他工作。养成此习惯：在仓库中再创建几个 Issue，并分配给 Copilot。可尝试：

- 在游戏详情页创建支持者兴趣表单。
- 在游戏列表页实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成 Cloud agent 工作流。通过这些课程，你：

- **检查了此仓库附带的自定义指令文件**，以便稍后观察其在云代理输出中的影响。
- **将 Issue 分配给 Copilot 云代理**，并观察它设置环境、规划并异步执行。
- **创建并使用了一个无障碍自定义代理**，添加高对比度和浅色模式切换。
- **将 Copilot 代理页面作为 Mission Control**，监控并在会话运行中引导无障碍会话。
- **审查并迭代了云代理的拉取请求**，通过提及 `@copilot` 请求更改并批准工作流。

## 审查和后续步骤

你已完成 Cloud agent 工作流。如果希望继续探索，其他工作流可以补充你在此处练习的内容：

- 🖥️ **[VS Code 工作流](../../vscode/)** - 直接在 IDE 中探索 Copilot Chat 代理模式和 MCP 集成。
- 💻 **[CLI 工作流](../../cli/)** - 在终端中交付两个已审查的更改，使用 Plan 和 Autopilot 模式、代理技能、自定义 QA 代理、Playwright MCP、Agent Merge，以及可选的 `/delegate` 桥接到云代理。

在自己的仓库中，可以尝试以下后续任务：

- 将重构或测试覆盖率 Issue 分配给云代理。
- 为其他领域创建自定义代理。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 代理][copilot-agents]
- [将 GitHub Issues 分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云代理防火墙][agent-firewall]

---

| [← 上一课：管理代理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
