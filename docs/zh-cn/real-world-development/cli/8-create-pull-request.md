---
title: "第 8 课 - 创建并合并功能 PR"
description: "一起审查筛选、指令、技能更新、QA配置和测试，然后创建 PR并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、质量保障（QA）配置和测试都保存在同一分支上。现在将它们一起审查并创建拉取请求。星级评分 PR是你亲自合并的；这一次将让 **Agent Merge**管理流程。

> [!NOTE]
> 通常应将功能、指令更新、技能更新和 QA代理拆分为几个独立 PR。为了简化研讨会，你已将完整筛选与质量工作流保存在同一对话和分支中，全部进入此 PR。

在本课中，你将：

- 了解 Agent Merge以及它如何自动化合并生命周期。
- 检查完整功能更改和验证证据。
- 创建筛选 PR。
- 审查并确认准备就绪后启用 Agent Merge，并确认 PR已合并。

## 场景

在筛选工作流中，你已使用 Copilot规划、实现和验证功能。现在 Tailspin Toys希望在开发人员保留合并授权的同时，自动化剩余 PR工作。

## 介绍 Agent Merge

**Agent Merge**会自动完成合并拉取请求所需的剩余工作。启用后，Copilot会处理阻塞 PR的事项，例如修复失败的持续集成（CI）检查、回复审查评论，以及在必要时变基，然后在仓库允许时启用 GitHub 自动合并。

到目前为止，你一直亲自选择 **Merge pull request**。Agent Merge可以承担这一职责。启用前，应审查工作并确认它已准备就绪。

## 使用 Agent Merge管理 PR

代码已创建完毕，下面一起审查、创建 PR，并让 Agent Merge管理剩余流程。

1. 返回 Codespace。
2. 输入 `/agent`打开代理对话框。
3. 从选项中选择 **Default**并按 <kbd>Enter</kbd>。
4. 使用 `/pr create`创建新 PR。
5. 使用 `/pr agentmerge`启用 Agent Merge。
6. Copilot会监控 PR中的持续集成流程。所有检查成功后，它会执行合并。
7. 确认看到类似 “PR #14 was squash-merged successfully.” 的 Copilot消息。

> [!IMPORTANT]
> Agent Merge不会绕过必需审批、分支保护、合并队列、仓库设置或权限。若操作受阻，请阅读报告原因，并在仓库允许时手动完成已审查的合并。

## 总结和后续步骤

你已自动化开发流程中的多个环节，包括生成代码、测试和验证代码，以及拉取请求流程。你：

- 了解了 Agent Merge以及它如何自动化合并生命周期。
- 检查了完整功能更改和验证证据。
- 创建了筛选 PR。
- 审查并确认准备就绪后启用 Agent Merge，并确认 PR已合并。

接下来，[探索更多实用的 Copilot CLI斜杠命令][next-lesson]，用于上下文、模型、分享和可选云委派。

## 资源

- [使用 Copilot CLI管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
