---
title: "第 0 课 - 先决条件"
description: "创建 Tailspin Toys 的个人副本，并为 Copilot CLI 工作坊准备 GitHub Codespace。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

开始 Copilot CLI 课程前，需要完成环境准备。你将创建 Tailspin Toys 存储库的个人副本，并启动一个 [codespace][codespaces]；下一课安装并运行 Copilot CLI 时将使用其中集成的终端。

在本课中，你将：

- 从模板创建 Tailspin Toys 项目的个人副本。
- 创建 Codespace，并确认项目已准备就绪。

## 设置实验存储库

你将使用 Tailspin Toys 项目的个人副本。现在通过 [模板存储库][tailspin-template]创建副本。新存储库包含实验所需的全部文件。

1. 在新的浏览器窗口中，访问 [Tailspin Toys 模板][tailspin-template]。
2. 选择 **Use this template**，然后选择 **Create a new repository**，创建自己的存储库副本。
3. 如果你是参加由 GitHub 或 Microsoft 主导的活动，请按照导师提供的说明操作。否则，请在你有权访问 GitHub Copilot 的组织中创建新存储库。
4. 记下所创建的存储库路径（`organization-or-user-name/repository-name`），后续工作坊中会用到它。

> [!NOTE]
> 从模板创建存储库时，系统会自动为你创建 GitHub Issues积压工作。整个工作坊都会使用这些议题，无需自行创建。

请使用全新的工作坊模板副本。它包含存储库指令、应用代码、测试、`quality-checks` 技能以及后续要使用的积压工作。如果使用旧副本，请向协调人确认其中包含所需文件。

## 创建 Codespace

接下来，你将使用 Codespace 完成工作坊。

[GitHub Codespaces][codespaces] 是基于云的开发环境，可直接在浏览器中编写、运行和调试代码。它提供功能完整的编辑器，并支持多种编程语言、扩展和工具。

1. 打开新创建的存储库。
2. 选择 **Code**。
3. 选择 **Codespaces** 标签页，然后选择 **Create codespace on main**。
4. 等待 Codespace 完成设置。模板会为你安装项目依赖项、Playwright Chromium 和本地数据库。
5. 如果看到“你是否信任此文件夹中文件的作者？”提示，请选择 **Trust Folder & Continue**。
6. 在存储库根目录打开终端并启动应用：

   ```bash
   npm run dev
   ```

7. 当 Codespaces 提示端口 `4321` 可用时，选择 **Open in Browser** 并确认 Tailspin Toys 站点已加载。
8. 返回终端，使用 <kbd>Ctrl</kbd>+<kbd>C</kbd> 停止开发服务器。

## 总结和后续步骤

环境已经准备就绪！本课中，你：

- 从模板创建了 Tailspin Toys 项目的个人副本。
- 创建了 Codespace，并确认项目已准备就绪。

接下来，将在 Codespace 中[安装 GitHub Copilot CLI][next-lesson]，并使用 GitHub 账户进行身份验证。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [从模板创建存储库][template-repository]
- [Codespaces 入门指南][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-install-copilot-cli/
[codespaces]: https://github.com/features/codespaces
