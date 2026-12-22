---
title: "第 2 课 - 添加星级评分：快速获得成果"
description: "使用 Copilot CLI 修改游戏卡片，在转发的浏览器中审查，并通过第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在你已安装 Copilot CLI并试用过一次对话，可以开始第一次修改项目。修改范围保持较小：游戏数据中已有星级评分，游戏详情页也会展示，但首页的游戏卡片尚未显示。你将请代理展示现有评分，审查更改，并通过第一个拉取请求合并。

在本课中，你将：

- 在功能分支上开始一次聚焦的 Copilot 对话。
- 请代理对项目进行小幅修改。
- 使用 `/diff`审查更改。
- 运行应用，在转发的浏览器中确认修改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys中的每款游戏都可以有星级评分，该评分已显示在游戏详情页。但首页游戏卡片目前只展示标题、类别、发行商和描述。作为热身练习，你将让代理在每张卡片上显示现有评分；这是一个适合首个会话的小型独立改动。

## 对话的组成

**对话**是你与 Copilot CLI 协作处理任务的地方。与 Copilot app 不同，普通 CLI 对话使用终端中当前检出的仓库和 Git 分支，而不会创建专用 worktree。保存的对话可以稍后继续同一讨论，磁盘上的文件和分支仍是普通 Git 状态。

一次对话中会看到三类内容：提示和代理回复、代理探索及编辑文件时的工具活动，以及可通过 `/diff`检查的更改。

## 开始对话并请求更改

下面开始新对话并实现功能。

1. 返回 Codespace。
2. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 使用以下命令启动 Copilot：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new`并按 <kbd>Enter</kbd>，确保已开启新会话。
5. 使用以下提示请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、定位用于展示游戏详情的文件并创建必要代码。你已使用 Copilot CLI 添加了第一个新功能！

## 审查差异

即使改动很小，在合并前也应审查所有 AI 生成的更改。现在就在 Copilot CLI 中查看。

1. 输入 `/diff`并检查每个已更改的文件。
2. 确认卡片在评分存在时显示数值，在 `starRating`为 `null`时显示 `No rating yet`。
3. 确认测试覆盖两种状态。
4. 查看 Copilot运行的检查结果，并请它修复任何失败项。
5. 审查完成后，按 <kbd>Esc</kbd>退出差异界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 的结果具有概率性而非确定性，具体代码可能不同。应审查行为，而不是期望某种固定实现。

## 检查更改

当然，不能只读代码并假设其可运行。请 Copilot 启动网站，以便在 Codespaces 转发的浏览器中检查更新后的用户界面（UI）。

1. 请 Copilot启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321`可用时，选择 **Open in Browser**。
3. 确认游戏卡片将评分显示为最高五分制。
4. 返回 Copilot并请它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

现在功能已完成，接下来创建拉取请求（PR），将新代码合并到项目。

1. 请默认代理提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI会推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择 Copilot CLI 显示的 URL，以打开 PR。
4. 审查已更改文件和检查结果。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！你已使用 GitHub Copilot CLI交付第一次更改。具体而言，你：

- 在功能分支上开始了一次聚焦的 Copilot 对话。
- 指导代理对游戏卡片进行小幅修改。
- 使用 `/diff`审查更改。
- 运行应用并在转发的浏览器中确认星级评分。
- 创建并合并了第一个拉取请求。

接下来，你将[从筛选 Issue 开始，并使用 Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
