---
title: "第 4 课 - 使用自定义指令指导 Copilot"
description: "浏览仓库指令，添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，应让 Copilot 获得相应指导。[指令文件][instruction-files]不仅说明希望生成**什么**代码，还说明代码应**如何**组织。现在筛选功能已构建完成，下面浏览 Copilot 使用的指令、添加文档标准，并应用到代码。

在本课中，你将：

- 了解仓库指令和按路径限定的指令文件如何到达代理。
- 更新指令文件以确保遵循编码标准。
- 观察指令文件对代码的影响。

## 场景

作为一家合格的开发团队，Tailspin Toys 制定了一套开发实践准则，包括：

- 注释应解释意图和非显而易见的决策，而不是复述代码。
- `db/`和 `src/lib/`中的导出函数应使用 TSDoc/JSDoc 说明用途、参数和返回值，并在适用时包含可注入的 `db`参数。
- 可复用的 Astro 组件应记录其 `Props`约定；相关代码更改时应同步更新注释。
- 保留现有的格式化和 lint 指导。

通过指令文件，可确保 Copilot 获得所需信息，并按照上述实践执行任务。

## 指令文件

自定义指令用于向 Copilot 提供上下文和偏好，帮助它理解编码风格和需求。可指定首选编码规范、库和注释类型，也可以为整个仓库或特定文件类型创建指令。

指令文件有两种类型：

- `.github/copilot-instructions.md`：随仓库**每次**请求发送给 Copilot 的单个指令文件，应包含大多数请求都适用的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导。

> [!NOTE]
> 其他指令格式和支持程度因环境而异。依赖某种格式前，请先查阅[自定义指令支持参考][custom-instructions-support]。

## 浏览此项目中的自定义指令文件

入门项目已包含一组指令文件。先做更改前，先浏览现有指令并观察影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件，留意项目简介和编码指导。这些指令适用于此仓库中与 Copilot 的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览。这里包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo`字段，它使用 glob 决定指令适用的文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，留意指向其他指令文件和现有项目文件的链接。这样可以拆分大型指令集并指向可参考的示例。

## 更新指令以符合团队指导

现有文件是良好起点，但仍有不足。下面修改核心 `copilot-instructions.md`文件，以确保新生成的 TypeScript 包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md`中找到标题为 **Code formatting guidance** 的章节，通常位于第 35 行附近。
2. 添加以下作为最后一个项目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指导

Copilot CLI 会在对话开始时加载仓库指令。保存更新后的指令后，退出并恢复筛选对话，让 Copilot 在不丢失功能上下文的情况下加载新指导。

1. 如果筛选对话仍在打开，输入 `/exit`关闭。Copilot CLI会自动保存对话。
2. 在 `game-filters-cli`分支的仓库根目录恢复保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话并确认已检出 `game-filters-cli`分支。
3. 请 Copilot应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`并浏览已更改的 TypeScript 文件。留意新生成的 TSDoc 注释，并确认它们准确说明代码。

## 总结和后续步骤

你已了解 Copilot CLI 如何从指令文件获取上下文，并将新标准应用到功能中。具体而言，你：

- 了解了仓库指令和按路径限定的指令文件如何到达代理。
- 更新指令文件以确保遵循编码标准。
- 观察了指令文件对代码的影响。

接下来，[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保持续运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot - 指令文件和其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
