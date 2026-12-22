---
slug: zh-cn/real-world-development/cli
title: "GitHub Copilot CLI"
description: "在学习 Copilot CLI 模式、自定义项、MCP工具和拉取请求自动化的同时，构建、验证并交付两个 Tailspin Toys 更改。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** 将 GitHub Copilot 作为代理式编码助手带入终端。它可以探索代码库、生成代码、运行命令并连接外部工具；全部通过命令行完成，无需切换到图形编辑器即可保持工作流畅。

研讨会使用一个连续的 Tailspin Toys工作流：

1. 在 GitHub Codespaces中准备项目，安装 Copilot CLI并熟悉环境。
2. 进行聚焦的星级评分更改，在浏览器中审查并手动合并第一个拉取请求（PR）。
3. 从筛选 Issue出发，在 Plan 模式中确定方案，在 Autopilot 模式中构建，再在 Interactive 模式中审查。
4. 更新仓库指令并应用于筛选工作。
5. 自定义现有 `quality-checks`技能，并使用它运行项目检查。
6. 添加 Playwright Model Context Protocol（MCP）服务器，并在浏览器中探索筛选功能。
7. 创建质量保障（QA）自定义代理，并用它审查需求、覆盖率和验证证据。
8. 审查完整筛选更改，并为筛选 PR使用 Agent Merge。
9. 浏览用于上下文、模型、分享和可选云委派的实用斜杠命令。

为保持研讨会聚焦，你将创建两个 PR：星级评分；以及包含指令更新、技能更新、QA配置和测试的筛选功能。筛选和质量工作流共享一个对话和分支，方便在探索每个工具时延续工作。

## 课程

| 课程 | 主题 | 说明 |
| ------ | ----- | ----------- |
| [0. 先决条件][ex0] | 设置 | 创建仓库和 Codespace |
| [1. 安装 Copilot CLI][ex1] | 安装 | 安装并验证 Copilot CLI，然后熟悉环境 |
| [2. 添加星级评分：快速获得成果][ex2] | 第一次更改 | 展示现有评分和 null 回退状态，然后合并第一个 PR |
| [3. 代理模式：Plan 和 Autopilot][ex3] | 代理模式 | 根据 Issue规划功能，使用 Autopilot构建，再在 Interactive 模式中审查 |
| [4. 使用自定义指令指导 Copilot][ex4] | 上下文 | 浏览并更新指令，然后应用于筛选 |
| [5. 自定义并使用 quality-checks 技能][ex5] | 可重复检查 | 浏览现有技能、修改报告格式并运行 |
| [6. 使用 Playwright MCP 验证功能][ex6] | 浏览器观察 | 在 CLI中配置 MCP并检查筛选行为 |
| [7. 创建并使用 QA代理][ex7] | 需求和覆盖率 | 创建并选择专用配置，然后收集最终验证证据 |
| [8. 创建并合并功能 PR][ex8] | 审查和合并 | 审查完整更改、创建 PR并使用 Agent Merge |
| [9. GitHub Copilot CLI中的斜杠命令][ex9] | CLI功能 | 浏览上下文、模型、分享和可选云委派 |
| [10. 总结和后续步骤][ex10] | 总结 | 回顾工作流、可复用自定义项和其他资源 |
| [可选：集成 Foundry][foundry] | 托管代理 | 准备模型、部署基于目录的代理，并将其连接到网站 |

## 先决条件

参加本研讨会前，请确保具备：

- [ ] 已拥有有效 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 帐户
- [ ] 有权创建仓库和 Codespace
- [ ] 基本熟悉终端或命令行操作

> [!TIP]
> 没有付费计划？经验证的学生可通过 [GitHub Education][student-plan]免费使用 GitHub Copilot。**Copilot Student** 计划包含本研讨会使用的代理、MCP、代码审查和 Copilot CLI功能。

> [!NOTE]
> 如果使用 Copilot Business 或 Copilot Enterprise，请确保管理员已启用 Copilot CLI。

## 开始

**[从先决条件开始 →][ex0]**

[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
