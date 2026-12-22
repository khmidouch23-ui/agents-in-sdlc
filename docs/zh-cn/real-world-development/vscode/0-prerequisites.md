---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，需要先完成环境准备。你将创建 Tailspin Toys 仓库的副本，启动一个 [Codespace][codespaces]，并确认编辑器中的 GitHub Copilot Chat 已正常运行。

## 设置实验仓库

要创建用于编写代码的仓库副本，请根据[模板][template-repository]创建实例。新实例包含实验所需的全部文件；接下来的练习也会使用它。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验仓库页面选择 **Use this template** 按钮，为自己创建一份副本，然后选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果参加由 GitHub 或 Microsoft 主持的活动，请按导师提供的说明操作。否则，请在可使用 GitHub Copilot 的组织中创建新仓库。

    ![输入仓库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下所创建仓库的路径（**organization-or-user-name/repository-name**），后续实验中会用到它。

> [!NOTE]
> **待办事项已准备好**
>
> 从模板创建仓库时，仓库会自动创建 GitHub Issues 待办事项。整个研讨会都会使用这些 Issue，无需自行创建。

## 创建 Codespace

接下来使用 Codespace 完成实验。

[GitHub Codespaces][codespaces] 是一种云端开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能完整的 IDE，并支持多种编程语言、扩展和工具。

1. 打开新创建的仓库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 标签页，再选择 **+** 按钮创建新的 Codespace。

    ![创建新的 Codespace](../../../_images/ex0-create-codespace.png)

Codespace 的创建可能需要几分钟，但仍比手动安装所有服务快得多。在等待期间，你可以先了解 GitHub Copilot 的其他功能。

> [!CAUTION]
> 后续练习还会继续使用这个 Codespace。暂时先将它保留在浏览器标签页中。

> [!NOTE]
> 本研讨会应在 Codespace 或本地 [开发容器][dev-containers] 中运行。这两种环境都已预装必要的先决条件。如果希望在本地运行，请打开克隆的仓库，在 VS Code 中看到提示时选择 **Reopen in Container**；VS Code 会构建与 Codespace 相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 使用 GitHub Copilot Chat 和代理模式

要使用 GitHub Copilot Chat 代理模式，需要在 IDE 中安装 GitHub Copilot Chat 扩展。如果你使用的是 GitHub Codespace，该扩展通常已经安装。

> [!TIP]
> 如果尚未安装 GitHub Copilot Chat 扩展，可从 [Visual Studio Code Marketplace][copilot-chat-extension] 安装。也可以在 Visual Studio Code 中打开扩展视图，搜索 **GitHub Copilot Chat**，然后选择 **Install**。

安装扩展后，可能需要使用 GitHub 帐户进行身份验证。

1. 返回 Codespace。
2. 如果编辑器右侧看不到 Copilot Chat，请选择 Codespace 顶部的 **Copilot Chat** 图标。
3. 在 Copilot Chat 窗口中输入类似 "Hello world" 的消息并按回车。这应会激活 Copilot Chat。
4. 如果尚未完成身份验证，系统会提示登录 GitHub 帐户，请按说明完成身份验证。

    ![Copilot Chat 身份验证提示示例](../../../_images/ex1-copilot-authentication.png)

5. 完成身份验证后，应能看到 Copilot Chat 窗口。

## 总结

恭喜，你已创建实验仓库副本，并开始创建 Codespace。接下来开始编写代码时会继续使用这个 Codespace。

## 下一步

现在让 Copilot 开始工作。继续学习[练习 1 - 自定义指令][next-lesson]，教 Copilot 遵循项目约定。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建仓库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
