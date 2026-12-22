---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：代理模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 应了解相关背景，应确保上下文可被获取。[指令文件][instruction-files]正是用于提供代码生成指导。

在本练习中，你将：

- 了解仓库级自定义指令和按路径限定的指令文件如何向 Copilot 提供项目上下文、编码准则和文档标准，
- 在当前指令下生成筛选所需的第一个数据切片（发布者辅助函数），
- 在 `.github/copilot-instructions.md` 中添加新的仓库级标准，
- 重新运行相同提示，观察生成代码采用新标准，
- 将指令更新和筛选切片提交到 `main`，供下一练习使用。

> [!CAUTION]
> 生成的代码可能不完全符合你设定的所有标准。Copilot 的结果具有非确定性。本练习的重点是观察更新指令后行为变化的趋势，而不是逐字符匹配输出。

## 指令文件

### 场景

作为一家合格的开发团队，Tailspin Toys 制定了一套开发实践准则，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应通过 TSDoc 文档注释将文档添加到代码中。
- 每个文件顶部应添加注释块，说明文件用途。

通过指令文件，你可以确保 Copilot 获得所需信息，并按照上述实践执行任务。

### 自定义指令

自定义指令用于向 Copilot 提供上下文和偏好，帮助它理解编码风格和需求。借助此功能，可影响 Copilot，使其给出更相关的建议和代码片段。你可以指定首选编码规范、库和注释类型，也可以为整个仓库或特定文件类型创建指令。

指令文件有两种类型：

- `.github/copilot-instructions.md`：随仓库**每次**请求发送给 Copilot 的单个指令文件。它应包含项目级信息，如技术栈、项目概览、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建。可为 TypeScript、Astro 等语言或创建 UI组件、新单元测试集等任务提供准则。

> [!NOTE]
> 在 IDE 中工作时，指令文件仅用于 Copilot Chat 中的代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云代理会在生成代码时使用仓库级指令和带 `applyTo` 前置数据的 `*.instructions.md` 文件。
>
> Copilot 还[支持使用其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

- 将 `copilot-instructions.md` 中的指令聚焦于项目级指导，如项目简介、结构和全局编码标准。
- 使用 `*.instructions.md` 文件为文件类型（单元测试、Astro 组件、数据层）或特定任务提供具体指令。
- 使用自然语言，使指导清晰，并提供代码应当和不应当呈现的示例。

创建指令文件没有唯一正确的方法；通过实验，你会找到最适合自己项目的方法。

> [!TIP]
> 使用 GitHub Copilot 的每个项目都应拥有完善的指令文件集。浏览此项目时，你可能会发现许多任务都有说明，例如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 还可以帮助生成指令文件；每个界面呈现方式不同（例如，在 VS Code 中选择 **Configure Chat → Generate Agent Instructions**，或在 Copilot CLI 中运行 `/init`）。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览此项目中的自定义指令文件

花点时间阅读此仓库附带的指令文件：一个核心 `copilot-instructions.md` 和针对各种任务的一组 `*.instructions.md` 文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，留意项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等章节。在 **Code standards** 下，留意嵌套的 **GitHub Actions Workflows** 指导。
3. 打开 `.github/instructions` 文件夹。这里包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它使用相对于仓库根目录的 glob 决定指令适用的文件。例如，匹配 `**/*.test.ts` 的 TypeScript 测试文件都会应用这些指令。
5. 留意为此项目创建单元测试的具体指令。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到底部。留意指向其他指令文件和项目现有文件的链接；这样可以拆分大型指令集并指向可参考的示例。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求代码内文档。下一步将添加 TSDoc 文档注释和文件注释头规则。

## 创建变更分支

现在遵循最佳实践，为更改创建分支。

1. 从上一练习返回 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 在更新指令**之前**使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始全新对话。模式和模型选择因练习而异，相关说明会在各步骤中注明。

要观察自定义指令的影响，先发送提示并使用当前指令文件。稍后更新指令并重新发送相同提示，观察差异。

1. 关闭上一练习中的编辑器标签页，让 Copilot 只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应放置的位置。
3. 在 Chat 视图的代理下拉列表中选择 **Agent**，让 Copilot 应用文件更改。

   ![显示 Chat 视图中代理选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常涉及辅助函数文件及其测试。
6. 留意提议的辅助函数是一个类型化函数：第一个参数是 `db` 客户端，并返回类型化的发布者数组；这是来自 `.github/instructions/drizzle.instructions.md` 的数据层约定。
7. 留意提议的代码**缺少** TSDoc 文档注释和文件级注释头。

> [!CAUTION]
> 因为 Copilot 是概率性的，它可能即使没有指令也会添加文档注释。如果发生这种情况也没关系；更新指令后**一致性**改善仍是本练习的重点。

## 添加新的仓库标准

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。让我们确保已记录仓库编码标准，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，该部分通常位于第 27 行附近。留意它如何记录项目编码标准，但尚未包含代码内文档规则。
3. 在现有标准下方添加以下 Markdown 行：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

## 重新运行提示并观察变化

1. 返回 Copilot Chat，选择 **New Chat** 清除会话上下文。
2. 点击 `src/lib/publishers.ts`，让 Copilot 聚焦正确的文件。
3. 发送与之前相同的提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 留意提议的文件现在以类似以下注释块开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 留意提议的函数现在包含类似以下的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你已引导 Copilot 遵循新的项目标准，并将该标准应用于下一练习所需的实际代码。

## 提交指令并推送分支

指令文件与仓库中的其他资源一样，应使用相同的源码控制流程管理。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
2. 在终端中运行以下命令确认指令更新和辅助函数更改：

   ```bash
   git status
   ```

3. 暂存并提交指令更新以及 Copilot 为辅助函数基础修改的每个文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示其他支持性更新（例如测试），也应添加这些文件。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 推送分支：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，创建拉取请求并将其关联到待办事项中的文档标准 Issue。虽然可以手动操作，但 Copilot 已连接 GitHub 工具，可以代你完成。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat，确保已选择 **Agent**。
3. 请 Copilot 找到与更新指令文件相关的 Issue，并从当前分支创建 PR：

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会查找 Issue 并创建 PR。
5. 当系统提示 **Allow** Copilot 代你执行 GitHub 操作时，请审查命令并在确认安全后选择 **Allow**。
6. PR 创建后，请 Copilot 合并 PR，并将本地分支切回 main：

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 当系统提示允许执行 GitHub 操作和运行 shell 命令时，审查并在确认后选择 **Allow**。

借助 GitHub Copilot，你已创建并合并了拉取请求！

## 总结和后续步骤

你已了解 Copilot 如何从此项目的指令文件获取上下文，并在 VS Code 中使用 Copilot Chat：

- 发送代码生成提示并观察 Copilot 在现有指令下生成的内容，
- 在 `.github/copilot-instructions.md` 中添加新的仓库级标准，
- 重新运行相同提示并观察提议的代码采用新标准，
- 将指令更新和辅助函数基础提交到 `main`，供下一练习构建。

接下来，你将在[代理模式][next-lesson]中应用这些指令，让 Copilot 在代码库中添加新功能。

## 资源

- [用于 GitHub Copilot 自定义的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [使用 Copilot 编写更好自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 的个人自定义指令][personal-instructions]
- [awesome-copilot 指令文件集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
