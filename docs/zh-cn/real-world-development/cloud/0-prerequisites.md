---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云代理练习之前，需要先完成环境准备。你将创建 Tailspin Toys 仓库的副本，并启动一个 [Codespace][codespaces]，以便编辑指令文件并审查云代理产生的工作成果。

## 设置实验仓库

要创建用于编写代码的仓库副本，请根据[模板][template-repository]创建实例。新实例将包含实验所需的全部文件；接下来的练习中也会使用它。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验仓库页面选择 **Use this template** 按钮，为自己创建一份副本，然后选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果参加由 GitHub 或 Microsoft 主持的活动，请按导师提供的说明操作。否则，请在可使用 GitHub Copilot 的组织中创建新仓库。

    ![输入仓库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下所创建仓库的路径（**organization-or-user-name/repository-name**），后续实验中需要用到它。

## 创建 Codespace

接下来使用 Codespace 完成实验。

[GitHub Codespaces][codespaces] 是一种云端开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能完整的 IDE，并支持多种编程语言、扩展和工具。

1. 打开新创建的仓库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 标签页，再选择 **+** 按钮创建新的 Codespace。

    ![创建新的 Codespace](../../../_images/ex0-create-codespace.png)

Codespace 的创建可能需要几分钟；但这仍然比手动安装所有服务快得多。在等待期间，你可以先了解 GitHub Copilot 的其他功能，下一步会用到这些功能。

> [!CAUTION]
> 后续练习还会继续使用这个 Codespace。暂时先将它保留在浏览器标签页中。

> [!NOTE]
> 本研讨会应在 Codespace 或本地 [开发容器][dev-containers] 中运行。这两种环境都已预装必要的先决条件，可确保实验顺利进行。如果希望在本地运行，请打开克隆的仓库，在 VS Code 中看到提示时选择 **Reopen in Container**；VS Code 会构建与 Codespace 相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜，你已创建实验仓库副本，并开始创建 Codespace。后续将使用这个 Codespace 与 Copilot 云代理协作。

## 下一步

接下来添加云代理需要遵循的自定义指令。继续学习[练习 1 - 自定义指令][next-lesson]。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建仓库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
