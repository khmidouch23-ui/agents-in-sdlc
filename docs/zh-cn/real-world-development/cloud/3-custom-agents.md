---
title: "练习 3 - 自定义代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义代理？

[自定义代理][custom-agents-concept]允许你在 GitHub Copilot 中创建专门面向特定任务或领域的 AI 助手。通过在仓库的 `.github/agents` 文件夹中定义 Markdown 文件，可以为 Copilot 提供聚焦的指令、最佳实践、编码模式和领域知识，帮助它更有效地执行特定类型的工作。团队可以将专业知识整理为可复用代理，例如强制遵循 [WCAG][wcag] 合规要求的无障碍代理，或遵循安全编码实践的安全代理，以及维护一致测试模式的测试代理。

自定义代理由项目的 `.github/agents` 文件夹中的 Markdown 文件定义，也可全局放在 `~/.copilot/agents` 中。每个文件至少包含 `name` 和 `description` 字段的 YAML 前置数据，后面是定义代理行为、专业能力和指令的 Markdown 提示。

### 自定义代理与代理技能

自定义代理和[代理技能][agent-skills-concept]在逻辑上有部分重叠：两者主要由 Markdown 文件定义，并用于告诉 AI 如何执行操作。最清晰的区分方式是：**自定义代理是执行者**，**技能是工具**。

自定义代理拥有自己的上下文窗口，并可在执行工作时编排技能，甚至其他代理。在本实验中，无障碍自定义代理会根据无障碍准则审查和更新网站；执行过程中，它可能调用拉取请求工作流技能或运行并管理测试的技能。

> [!NOTE]
> 创建自定义代理没有唯一的“正确”方式。与所有 AI 工作一样，应通过测试和迭代，找到适合自身环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

你将通过自定义代理了解以下内容：

- 如何定义自定义代理。
- 如何将任务分配给自定义代理。

## 场景

Tailspin Toys 致力于确保其众筹平台对所有用户都可访问，无论用户的视觉能力或偏好如何。近期反馈显示，部分用户认为当前深色主题的文字与背景对比度不足，难以阅读。为解决这一无障碍问题，设计团队要求实现一个可由用户开启或关闭的高对比度模式。

由于无障碍功能非常重要，你希望尽快实现。接下来将使用自定义代理生成相应功能。

## 审查无障碍自定义代理

系统已为你创建好一个无障碍自定义代理。下面审查其内容，以了解它如何指导 Copilot。

返回 Codespace，然后审查无障碍自定义代理文件：

1. 打开 `.github/agents/accessibility.md`。
2. 留意其中包含 `name` 和 `description` 字段的 YAML 前置数据。

> [!CAUTION]
> 自定义代理的前置数据中必须包含 `name` 和 `description`。

3. 浏览并审查后续章节，其中包括：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 的代码示例。
   - 常见问题和错误列表。

## 创建并分配 Issue

Mission Control 是在当前环境中管理所有代理的中心位置。你可以将任务分配给 Copilot 云代理，监控任务，甚至调整方向并提供额外指导。下面先分配一个任务，请 Copilot 创建高对比度模式。

1. 打开仓库。
2. 选择 **Issues** 标签页。
3. 选择 **New issue**，打开新 Issue 对话框。
4. 选择 **Blank issue** 创建新 Issue。
5. 将 **Title** 设置为 `Add high contrast mode to website`。
6. 将 **Description** 设置为：

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. 选择 **Create** 创建 Issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。
9. 从列表中选择 **Accessibility agent**。

    ![云代理分配界面，突出显示自定义代理和无障碍代理](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot 会在后台开始处理任务！

## 总结和后续步骤

本课介绍了 GitHub Copilot 中针对特定任务和领域定制的专用 AI 助手——[自定义代理][custom-agents]。借助自定义代理，可以将团队的专业知识和标准编入可复用代理，引导 Copilot 更有效地执行特定类型的工作。

你已了解：

- 如何定义自定义代理。
- 如何将任务分配给自定义代理。

现在 Copilot 正在实现高对比度模式，我们可以在 Mission Control 中[监控和引导代理会话][next-lesson]。

## 资源

- [关于自定义代理][custom-agents]
- [为组织准备使用自定义代理][org-custom-agents]
- [为企业准备使用自定义代理][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot 云代理][previous-lesson] | [下一课：监控和管理代理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
