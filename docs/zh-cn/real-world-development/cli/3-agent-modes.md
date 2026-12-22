---
title: "第 3 课 - 代理模式：Plan 和 Autopilot"
description: "使用 Plan 达成方案共识，使用 Autopilot 根据 Issue 实现筛选，并在 Interactive 模式中审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们已在项目中添加了一个小功能，但较大的更改需要更稳健的流程。GitHub Copilot CLI 专为融入组织现有流程而设计，可确保以正确方式构建正确功能。本课是典型代理驱动开发流程中的第一课：从 Issue 出发生成新功能，确保代码有效、功能符合预期，并最终成功合并到项目。

> [!NOTE]
> 贯穿整个功能工作流时，应使用相同的对话和分支。通常，不同文件类型会使用不同分支或 PR，但这里会采用简化流程，以便聚焦核心概念。

本课中，你将：

- 从 GitHub Issue 开始新的 Copilot 对话。
- 在 Plan 模式中确定需求。
- 使用 Autopilot 模式实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

继续构建此功能时，你还会更新仓库指令、自定义现有 `quality-checks`技能、添加 MCP 验证、创建 QA代理并创建功能 PR。

## 场景

随着 Tailspin Toys 的目录不断扩大，访问者需要按类别和发行商筛选游戏。待办事项 Issue 描述了该功能，但在编码前仍需确定类别组合等细节。先使用 Plan 模式解决这些决策，再使用 Autopilot 授权进行有界实现。

## 背景

将 AI 编码代理引入开发流程不会改变基本原理，反而会使它们更加重要。大多数开发人员遵循类似流程：

1. 从描述工作内容的 Issue 开始。
2. 制定需要构建的计划。
3. 构建并审查代码。
4. 运行测试验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 在代码审查通过且持续集成成功后合并代码。

> [!NOTE]
> 具体流程会因团队和组织而异，但基本上都是上述流程的变化。

遵循这一标准流程，可以确保 AI 生成的代码符合需求，并经过与手写代码相同的审查过程。

## 对话模式

**对话模式**控制代理拥有多少自主权。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>循环切换模式：

- **Interactive**：你与代理协作。代理提出更改，并在继续前等待输入。
- **Plan**：代理先创建计划，并禁止编辑项目文件。
- **Autopilot**：代理自主工作，包括编写代码、运行测试并迭代，直至任务完成。

先进入 Plan 模式并审查计划，再使用 Autopilot 实现。

## 从 Issue 开始

开始筛选工作前，返回 Codespace并确保仓库和终端已准备好。

1. 返回 Codespace。如果已停止，请先重启。
2. 确认星级评分 PR 已合并。
3. 如果终端未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，并为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd>两次打开 **Issues** 标签页。
7. 按 <kbd>A</kbd>显示所有 Issue。
8. 使用方向键高亮标题为 **Allow users to filter games by category and publisher** 的 Issue。
9. 按 <kbd>C</kbd>将 Issue 添加到提示，并返回 **Session** 标签页。

留意提示现在以 `#7`（或类似编号）开头。`#`可将 GitHub Issue 或拉取请求（PR）加入上下文。

## 制定筛选功能计划

规划能让你在交给 Copilot 前确定实现功能或任务的方法。对于复杂工作，花一点时间规划始终是好选择。下面切换到 Plan 模式，请 Copilot 创建计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到 Plan 模式。确认提示下方的模式指示器显示 **Plan**。
2. 在已添加的 Issue 引用后输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 开始制定计划：先探索项目，再确定最佳方案。

3. Copilot 可能会询问筛选能力应如何工作，请根据偏好回答；此处没有唯一正确答案。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动审查计划。
6. 如果计划的某部分不符合你的决策，请请 Copilot 修改。

## 批准 Autopilot

计划编写并审查完成后，即可开始实现！使用 Autopilot让 Copilot处理。

Autopilot 会让 Copilot 持续迭代，直至认为任务完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或已安装版本中标识相近的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准可能会立即开始实现，因此应先审查计划。如果 Copilot报告缺少依赖项或端口冲突，请先解决环境问题，再认为检查完成。

## 审查并验证实现

代码生成后，应像审查其他代码一样进行审查，然后合并。下面同时审查代码并启动网站。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`并检查筛选实现及测试。
3. 将结果与 Issue以及规划时的决策进行比较。
4. 审查完成后，按 <kbd>Esc</kbd>退出差异视图。
5. 审查项目检查的输出，并请 Copilot解决任何失败项。

## 浏览新功能

代码看起来正常，但能否运行？像之前一样启动应用，并通过 Codespaces 转发端口打开网站。

1. 请 Copilot启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321`可用时，选择 **Open in Browser**。
3. 尝试类别筛选、发行商筛选以及你在计划中确定的组合。
4. 确认重置和空结果行为符合 Issue及你的决策。
5. 返回 Codespace并请 Copilot停止已启动的开发服务器。

## 总结和后续步骤

你已使用不同对话模式构建并审查功能。本课中，你：

- 从 GitHub Issue 开始了新的 Copilot 对话。
- 在 Plan 模式中确定需求。
- 使用 Autopilot 模式实现新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，通过[使用自定义指令][next-lesson]深入了解代码如何生成，以及如何遵循文档化实践。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
