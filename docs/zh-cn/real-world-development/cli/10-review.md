---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项和后续资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已经使用 GitHub Copilot CLI 完成了 Tailspin Toys 的连续工作流。你：

- 准备了 Codespace，安装 Copilot CLI，探索项目并找到预置的筛选议题。
- 添加了星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求（PR）。
- 从筛选议题开始，在 Plan 模式中确定方案，在 Autopilot 模式中构建功能，并在 Interactive 模式中审查结果。
- 使用自定义指令指导智能体，自定义现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol（MCP）服务器，并使用它在真实浏览器中体验筛选功能。
- 创建并选择质量保证（QA）自定义智能体，评估需求、覆盖率、技能结果和浏览器证据。
- 审查完整筛选功能更改，并授权 Agent Merge 合并筛选 PR。
- 探索了用于上下文、模型、共享和可选云委派的斜杠命令。

## 完成的工作

本研讨会有两个 PR 里程碑，分别从更新后的 `main` 创建独立分支：

1. **星级评分**：在游戏卡片上显示已有的 `starRating`，并明确显示未评分状态。
2. **筛选和质量工作流**：实现筛选，更新指令并将其应用于功能，自定义 `quality-checks` 报告，创建 QA 配置文件，并包含相关测试。

从规划筛选功能到创建 PR 的过程中，你一直使用同一对话和分支。为了简化研讨会流程，这些工作合并到同一个 PR 中。

## 不同类型的验证

你通过自动化测试、浏览器手动检查，以及 Copilot 通过 MCP 在浏览器中探索来检查代码。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新格式报告结果。QA 则根据这些结果、需求和测试覆盖率进行综合审查。

新增测试应弥补真实缺口；QA 检查后没有新增测试也可能是正确结果。授权合并前，应审查代码和证据。更改后需更新受影响的验证证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作方式。在本研讨会中，你更新了指令、自定义了技能、创建了 QA 配置文件并配置 MCP 服务器。可以在其他对话中复用这些自定义项，并根据团队需求进行调整。指令规定标准，技能描述可重复的任务，自定义智能体定义专家角色，而 MCP 服务器连接外部工具。应审查实际更改和工具结果，而不只是智能体的总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 在实现前规划方案，使用 **Interactive** 协作完成范围明确的更改，使用 **Autopilot** 执行定义清晰的任务。常规编辑可选择速度更快的模型，复杂任务则选择能力更强的模型。

上下文依旧和基础设施一样重要。清楚说明要构建的内容、原因和方式，会显著影响结果。

## 继续探索

核心工作流已经完成。还可以了解以下 CLI 功能：

- `/review`：让代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获取另一种看法。
- `/fleet`：并行协调相互独立的子任务。
- `/worktree`：隔离单独任务。
- `/delegate`：将任务委派给 Copilot 云智能体。

## 后续步骤

熟练使用任何工具的最好方法就是继续使用。可以用它编写生产代码、个人项目，或实现一直想做的小应用。与团队分享经验，也向团队成员学习。一如既往，继续阅读文档。

如需从终端扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列][foundry]。要了解其他环境，请探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
