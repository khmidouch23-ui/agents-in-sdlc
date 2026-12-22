---
title: "练习 4 - 自定义代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义代理？

GitHub Copilot 中的[自定义代理][custom-agents-concept]允许你创建专门面向开发工作流中特定任务或领域的 AI 助手。通过在仓库的 `.github/agents` 文件夹中定义 Markdown 文件，可以为 Copilot 提供聚焦的指令、最佳实践、编码模式和领域知识，使它更有效地执行特定类型的工作。团队可以将专业知识整理为可复用代理，例如强制遵循 [WCAG][wcag] 合规要求的无障碍代理、遵循安全编码实践的安全代理或维护一致测试模式的测试代理。

自定义代理由项目 `.github/agents` 文件夹中的 Markdown 文件定义，也可放在 `~/.copilot/agents` 中。每个文件至少包含 `name` 和 `description` 字段的 YAML 前置数据，后面是定义代理行为、专业能力和指令的 Markdown 提示。

### 自定义代理与代理技能

自定义代理和[代理技能][agent-skills-concept]在逻辑上有部分重叠：两者主要由 Markdown 文件定义，并用于告诉 AI 如何执行操作。最清晰的区分方式是：**自定义代理是执行者**，**技能是工具**。

自定义代理拥有自己的上下文窗口，并可在执行工作时编排技能，甚至其他代理。在本实验中，无障碍自定义代理会根据无障碍准则审查和更新网站；执行过程中，它可能调用拉取请求工作流技能或运行并管理测试的技能。

> [!NOTE]
> 创建自定义代理没有唯一的“正确”方式。与所有 AI 工作一样，应通过测试和迭代找到适合自身环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于确保其众筹平台对所有用户都可访问，无论用户的视觉能力或偏好如何。近期反馈显示，部分用户认为当前深色主题的文字与背景对比度不足，难以阅读。为解决这一无障碍问题，设计团队要求实现一个可由用户开启或关闭的高对比度模式。

由于无障碍功能非常重要，你希望尽快实现。接下来将使用自定义代理生成相应功能。

在本练习中，你将：

- 审查现有的无障碍自定义代理。
- 在 Copilot Chat 中使用无障碍代理实现高对比度模式。

## 审查无障碍自定义代理

系统已为你创建好一个无障碍自定义代理。下面审查其内容，以了解它如何指导 Copilot。

返回 Codespace，打开终端，并基于 `main` 为无障碍工作创建新分支（将练习 3 的筛选 PR 保持独立）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 留意其中包含 `name` 和 `description` 字段的 YAML 前置数据。

> [!CAUTION]
> 自定义代理的前置数据中必须包含 `name` 和 `description`。

3. 浏览后续章节，其中包括：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 的代码示例。
   - 常见问题和错误列表。

## 在 Copilot Chat 中使用自定义代理

VS Code 会在 Copilot Chat 视图底部的代理下拉列表中显示 `.github/agents` 中定义的每个自定义代理。你可以选择一个自定义代理，将聊天会话限定在该代理的指令和工具范围内。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始全新对话。模式和模型选择因练习而异，相关说明会在各步骤中注明。

1. 在 Chat 视图的代理下拉列表中选择 **Agent**（如果尚未选择）。

   ![显示 Chat 视图中代理选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 选择聊天视图底部的代理下拉列表（默认显示为 **default**）。
3. 从可用代理列表中选择 **Accessibility agent**。
4. 向无障碍代理发送以下提示：

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat 将开始工作：探索代码库、提出更改并应用编辑到项目文件。每次编辑都会以内联方式显示在聊天中，并包含文件路径和可审查的差异。
6. 随着编辑完成，**Files changed** 指示器会更新，以便查看代理修改的工作集。

> [!NOTE]
> 此过程可能需要几分钟。Copilot 会实际更改仓库：在工作过程中可能会编辑 Astro 组件、CSS 和相关测试等现有文件。

下一课将审查并引导这项进行中的工作。

## 总结和后续步骤

本课介绍了 GitHub Copilot 中针对特定任务和领域定制的专用 AI 助手——[自定义代理][custom-agents]。借助自定义代理，可以将团队的专业知识和标准编入可复用代理，引导 Copilot 更有效地执行特定类型的工作。

你已了解：

- 如何定义自定义代理。
- 如何在 Copilot Chat 代理模式中使用自定义代理。

接下来，你将[监控并引导代理的工作][next-lesson]：审查实时更改，并在同一会话中添加浅色模式切换。

## 资源

- [关于自定义代理][custom-agents]
- [在 IDE 中创建自定义代理][creating-custom-agents-ide]
- [VS Code 中的自定义代理][custom-agents-vscode]
- [自定义代理配置][custom-agents-config]
- [awesome-copilot 中的自定义代理][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP 服务测试功能][previous-lesson] | [下一课：监控和管理代理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
