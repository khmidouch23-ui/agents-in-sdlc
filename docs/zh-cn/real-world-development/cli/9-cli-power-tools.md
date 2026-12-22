---
title: "第 9 课 - GitHub Copilot CLI中的斜杠命令"
description: "探索用于管理上下文、选择模型、分享会话和可选云委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与其他优秀 CLI工具一样，GitHub Copilot CLI包含许多用于交互的斜杠命令。这些命令提供高级功能、后台信息和其他配置选项。你已使用过 `/diff`、`/mcp`、`/skills`、`/agent`和 `/pr`，下面探索一些其他常用命令。

在本课中，你将：

- 使用 `/context`和 `/compact`了解 Copilot如何管理对话上下文。
- 使用 `/model`浏览可用模型。
- 了解 `/share`如何导出或分享会话。
- 浏览可选的并行工作、worktree 和云代理委派命令。

## 场景

核心 CLI工作流已完成。下面了解其他能力，包括管理上下文、切换模型、分享会话，以及可选的任务委派给[Copilot 云代理][about-cloud-agent]。

## 浏览 Copilot CLI上下文

处理更大或更复杂的任务时，可能会触及模型的最大上下文窗口。Copilot CLI会在需要时自动压缩对话，也可以使用斜杠命令自行检查或压缩。

1. 返回 Codespace，并从仓库根目录启动 Copilot CLI（如果尚未打开）。
2. 输入：

   ```plaintext
   /context
   ```

3. 留意模型、当前 token用量，以及上下文如何分配给系统指令、工具、消息和剩余空间。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context`并比较结果。如果对话本身较小，变化可能不明显。

> [!NOTE]
> 当上下文窗口接近上限时，Copilot CLI会自动压缩。希望自行选择时机时使用 `/compact`。切换到不相关任务并希望全新对话时，使用 `/clear`或 `/new`。

## 选择模型

不同模型各有优势，开发人员也有不同偏好。Copilot CLI允许列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型和用量信息。
3. 保持当前模型、选择其他模型，或按 <kbd>Esc</kbd>关闭列表。

## 分享会话

团队协作和分享经验可帮助所有人提高使用 AI工具的能力。`/share`命令可以将会话导出为 Markdown 或 HTML文件、创建可分享链接或发布 GitHub gist。

1. 输入 `/help`并查看当前版本的 `/share`选项。
2. 如果希望分享会话，请选择适合需求的目标，例如使用 `/share file`导出本地 Markdown文件。
3. 在发送或发布前审查导出内容。会话导出可能包含提示、回复和项目详细信息。

发布链接或 gist为可选操作。不要发布团队不希望分享的仓库或对话内容。

## 可选：横向扩展或委派

核心研讨会已完成。Copilot CLI还提供适用于大型任务的命令：

- `/fleet`可将独立子任务分配给子代理并行执行。
- `/worktree`可为独立任务创建隔离的 Git worktree。
- `/delegate`可将任务发送给 Copilot 云代理，由其异步执行并可能创建拉取请求。

这些命令为可选，因为它们可能创建额外 worktree 或远程工作。尝试前，请先开始一个全新且范围明确的任务，并通过正常流程审查结果。如果希望深入了解异步代理工作，可继续学习[云代理研讨会][cloud-workshop]。

## 总结和后续步骤

使用 Copilot CLI中的斜杠命令可配置工具、分享会话并查看后台运行情况。本课中，你：

- 使用 `/context`和 `/compact`了解了 Copilot如何管理对话上下文。
- 使用 `/model`浏览了可用模型。
- 了解了 `/share`如何导出或分享会话。
- 浏览了并行工作、worktree 和云代理委派等可选命令。

Copilot CLI还有更多斜杠命令可探索！现在通过[审查已学内容][next-lesson]和后续学习建议来结束旅程。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI中的上下文管理][context-management]
- [关于 Copilot 云代理][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
