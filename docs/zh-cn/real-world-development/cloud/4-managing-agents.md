---
title: "练习 4 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几节练习中，你要求 Copilot 云代理负责三项任务，分别用于改善用户体验和添加功能。虽然云代理会异步、自主运行，监控这些任务仍然非常重要。

GitHub.com 上的[代理页面][agents-page]等工具可用于管理分配给云代理的任务。在这个 Mission Control 中，你可以查看所有具有未合并拉取请求的代理任务，了解已执行的操作，甚至引导仍在进行的会话。

在本课中，你将：

- 浏览代理页面，监控云代理任务。
- 引导进行中的会话，请求添加其他功能。

## 场景

将代理分配给创建高对比度模式后，团队认为此时也应添加浅色模式。由于工作已涉及更新网站样式和添加切换功能，因此顺便实现该功能很合理。你希望引导代理的工作，使其同时添加浅色模式和高对比度模式。

## 审查 Copilot 云代理任务

下面查看分配给 Copilot 云代理的所有任务的当前状态。

1. 打开 [Copilot 代理页面](https://github.com/copilot/agents)。
2. 留意主窗格和左侧窗格中的任务列表。你应能看到已分配给 Copilot 的任务，包括：
   - 更新代码库文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务。审查 Copilot 已执行的任务，其中可能包括：
   - 从仓库检出代码。
   - 为 Copilot 创建环境。
   - 设置 MCP 服务器。
   - 执行各种步骤以完成分配的任务。

> [!NOTE]
> 具体列出的步骤会因 Copilot 工作状态及采用的方案而有所不同。

4. 留意右侧出现的拉取请求（PR）窗格。借助该窗格，可以查看 PR 和已更改的文件，以便进一步监控。

## 引导云代理

既然已经了解活动任务，下面请 Copilot 在处理高对比度模式时同时添加浅色模式切换。

1. 选择名称中包含“添加高对比度模式”的会话。具体标题会因 Copilot 使用的名称及当前工作状态而不同。

    ![Mission Control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到看到已完成设置并开始工作。此时会显示类似下面的信息。
3. 在 **Steer active session while Copilot is working** 对话框中添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![代理页面中的云代理任务，突出显示“Steer active session while Copilot is working”对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认提示并将其纳入工作流程。

## 让 Copilot 完成工作

与之前一样，Copilot 会处理更新后的任务！它会在完成发送消息时正在执行的步骤后，将新请求纳入工作流程。

与之前一样，此过程可能需要几分钟。现在正好可以暂停并回顾迄今学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 代理页面，这是监控和引导 GitHub Copilot 云代理任务的中心枢纽。借助这个 Mission Control，你可以跟踪所有活动和已完成的任务，审查所执行的工作，甚至调整进行中的任务以变更范围或提供更多指导。

你已了解：

- 浏览 Mission Control 和代理页面以监控云代理任务。
- 重定向进行中的会话以请求其他功能。

现在 Copilot 正在完成无障碍功能的实现，我们可以转向[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 代理页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
