---
title: "第 10 课 - 总结和后续步骤"
description: "回顾 Copilot CLI工作流、两个拉取请求、可复用自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在连续的 Tailspin Toys工作流中使用 GitHub Copilot CLI。你：

- 准备了 Codespace，安装 Copilot CLI，浏览项目并找到已预置的筛选 Issue。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并第一个拉取请求（PR）。
- 从筛选 Issue开始，在 Plan 模式中确定方案，在 Autopilot 模式中构建，并在 Interactive 模式中审查。
- 使用自定义指令指导代理，然后自定义现有 `quality-checks`技能，并用它运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol（MCP）服务器，并在真实浏览器中浏览筛选功能。
- 创建并选择质量保障（QA）自定义代理，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查完整筛选更改，并为筛选 PR授权 Agent Merge。
- 浏览了用于上下文、模型、分享和可选云委派的斜杠命令。

## 交付成果

研讨会包含两个 PR里程碑，每个都位于基于更新后 `main`创建的独立分支：

1. **星级评分：**在游戏卡片上显示现有 `starRating`和明确的未评分状态。
2. **筛选和质量工作流：**实现筛选，更新指令并应用于功能，自定义 `quality-checks`报告，创建 QA配置，并包含相关测试。

从规划筛选到创建 PR，你一直使用相同的对话和分支。为简化研讨会，这些工作已合并到一个 PR中。

## 不同类型的验证

你通过多种方式检查代码：自动测试、浏览器检查，以及 Copilot通过 MCP进行的浏览器探索。`quality-checks`技能运行单元测试、lint 和类型检查，并按新格式报告。QA将这些结果与需求审查和测试覆盖率结合起来，供 PR审查。

新增测试应弥补真实缺口；无需新增测试且通过的 QA运行也可能是正确的。授权合并前，应审查代码和证据，并在更改后刷新受影响的证据。

## 最佳实践

提供给 Copilot的上下文和工具会影响其工作。在本研讨会中，你更新了指令、自定义了技能、创建了 QA配置并配置了 MCP服务器。应在不同对话中复用这些自定义项，并根据团队需求调整。指令设定标准，技能描述可重复任务，自定义代理定义专用角色，MCP服务器连接外部工具。应审查实际更改和工具结果，而不仅是代理摘要。

根据任务匹配**模式和模型**。使用 **Plan**在构建前思考方案，使用 **Interactive**跟进聚焦更改，使用 **Autopilot**处理范围明确的任务。例行编辑可选择更快的模型，复杂工作可选择能力更强的模型。

上下文的重要性不亚于基础设施。清楚说明希望构建**什么**、**为什么**以及**如何**构建，会显著影响结果。

## 更多探索内容

核心工作流已完成。以下 CLI功能值得了解：

- `/review`：请代码审查代理分析更改。
- `/rubber-duck`：讨论问题并获得另一种视角。
- `/fleet`：并行编排独立子任务。
- `/worktree`：隔离独立任务。
- `/delegate`：将任务发送给 Copilot 云代理。

## 后续步骤

提高任何工具使用能力的最佳方式就是持续使用！可将它用于生产代码、兴趣项目，或那个酝酿多年但一直没有实现的小应用。与团队分享经验，也向他们学习。并且，一如既往，浏览文档。

如果希望从终端扩展 Tailspin Toys，可继续学习可选的 [Foundry Backer Concierge 系列][foundry]。要比较其他环境，可探索 [VS Code研讨会][vscode]、[GitHub Copilot app研讨会][app]或[Copilot 云代理研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
