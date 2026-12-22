---
title: "练习 1 - 自定义指令（云代理）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云代理 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 应了解相关背景，应确保这些上下文可被获取。[指令文件][instruction-files]正是用于提供此类指导，让 Copilot 不仅理解**要做什么**，还理解**如何做**。

在本练习中，你将：

- 了解仓库级自定义指令和按路径限定的指令文件如何向 Copilot 提供项目上下文、编码准则和文档标准，
- 在 `.github/copilot-instructions.md` 中添加一条新的仓库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 工作流不同，本练习不会运行“修改前/修改后”提示；Copilot 云代理会在 GitHub Issues 上异步工作，因此难以实时并排展示影响。稍后审查云代理创建的拉取请求时，你可以在本工作流中看到指令文件的影响。

## 指令文件

### 场景

作为一家合格的开发团队，Tailspin Toys 制定了一套开发实践准则和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应通过 TSDoc 文档注释将文档添加到代码中。
- 每个文件的顶部应添加注释块，说明该文件的用途。

通过指令文件，你可以确保 Copilot 获得所需信息，并按照上述实践执行任务。

### 自定义指令

自定义指令用于向 Copilot 提供上下文和偏好，帮助它更好地理解你的编码风格和需求。借助此功能，你可以影响 Copilot，使其给出更相关的建议和代码片段。你可以指定首选编码规范、库，甚至希望包含的注释类型。指令既可以覆盖整个仓库，也可以针对特定文件类型或任务提供上下文。

指令文件有两种类型：

- `.github/copilot-instructions.md`：一个会随仓库的**每次**请求发送给 Copilot 的指令文件。它应包含项目级信息，例如通常用于聊天或 CLI 请求的相关上下文、技术栈概览、正在构建的内容、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建。你可以用它们为特定语言（如 TypeScript 或 Astro）或创建 UI 组件、新单元测试集等任务提供准则。

> [!NOTE]
> 在 IDE 中工作时，指令文件仅用于 Copilot Chat 中的代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云代理会在生成代码时同时使用仓库级指令和带有 `applyTo` 前置数据的 `*.instructions.md` 文件。
>
> 最后，Copilot 还[支持使用其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

创建指令文件的完整讨论超出了本研讨会的范围。不过，示例项目中的示例展示了具有代表性的做法。从高层来看：

- 将 `copilot-instructions.md` 中的指令聚焦于项目级指导，如项目简介、项目结构和全局编码标准。
- 使用 `*.instructions.md` 文件为文件类型（单元测试、Astro 组件、数据层）或特定任务提供具体指令。
- 使用自然语言，使指导清晰，并提供代码应当和不应当呈现的示例。

与使用 AI 的方式一样，创建指令文件也没有唯一正确的方法。通过实验，你会找到最适合自己项目的方法。

> [!TIP]
> 使用 GitHub Copilot 的每个项目都应拥有完善的指令文件集。在浏览此项目中的指令文件时，你可能会发现其中包含许多任务的说明，例如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 还可以帮助你生成指令文件；每个界面呈现方式不同（例如，在 VS Code 中选择 **Configure Chat → Generate Agent Instructions**，或在 Copilot CLI 中运行 `/init`）。相关说明会在对应的课程中指出。
>
> 正在寻找模板或起点？可以浏览 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义代理和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览此项目中的自定义指令文件

花点时间阅读此仓库附带的指令文件：其中有一个核心 `copilot-instructions.md`，以及针对各种任务的一组 `*.instructions.md` 文件。请在编辑器或 GitHub Web UI 中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，留意对项目的简要描述，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等章节。在 **Code standards** 下，留意嵌套的 **GitHub Actions Workflows** 指导；这些内容适用于你与 Copilot 的各种交互。
3. 打开 `.github/instructions` 文件夹并浏览。这里包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它使用相对于仓库根目录的 glob 决定指令适用的文件。例如，所有匹配 `**/*.test.ts` 的 TypeScript 测试文件都会应用这些指令。
5. 留意其中针对为此项目创建单元测试的具体指令。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到底部。留意指向其他指令文件（如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将大型指令集拆分为更小、可复用的文件，并指向 Copilot 在生成代码时可参考的示例（其中的路径相对于指令文件，而不是仓库根目录）。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目的编码标准，但尚未要求代码内文档。下一步将添加 TSDoc 文档注释和文件注释头规则。

## 添加新的仓库标准

下一步是本课程唯一需要编辑的内容：添加一条项目级规则，要求将文档以 TSDoc 文档注释和文件级注释头的形式写入代码。稍后将工作分配给云代理时，云代理会读取并遵循此规则。

编辑前，请先设置工作分支（云代理会从 Issue 指向的分支读取指令，但仍应整洁地提交所做的更改）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。让我们确保已记录仓库编码标准，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，该部分通常位于第 27 行附近。留意它如何记录项目编码标准，但尚未包含代码内文档规则，这就是生成的辅助代码没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 行，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 正如上一课所见，仓库级指令文件（`.github/copilot-instructions.md`）可提供全局指导，而 `*.instructions.md` 文件可针对特定语言、文件类型或任务提供具体指令。对于刚添加的文档注释规则，仓库级文件是项目级标准的合适位置。

## 提交、推送并合并指令更新

云代理会读取 Issue 所指向分支中的指令文件。在下一练习中将 Issue 分配给 Copilot 时，Copilot 会以 `main` 为基础创建分支，因此指令更改必须合并到 `main`，云代理才能读取。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。随后，云代理在处理下一练习中的 Issue 时会读取这些指令。

> [!TIP]
> 如果希望在本研讨会中直接在 `main` 上工作，可以跳过分支，直接提交到 `main`。保留分支步骤是为了让研讨会流程贴近真实项目的处理方式。

## 总结和后续步骤

你已了解 Copilot 如何通过此项目中的指令文件获取上下文，并向 `.github/copilot-instructions.md` 添加了新的仓库级标准。在本工作流剩余的拉取请求中，你会看到云代理遵循该标准。

接下来，你将[将第一个 Issue 分配给 Copilot 云代理][next-lesson]。

## 资源

- [用于 GitHub Copilot 自定义的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [使用 Copilot 编写更好自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot - 指令文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
