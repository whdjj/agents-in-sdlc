---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 确认方案，使用 Autopilot 根据议题构建筛选功能，并通过 Interactive 模式审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

刚才已经为项目添加了一项小功能。更大的改动需要更完善的流程。GitHub Copilot CLI 可以配合组织现有的开发流程，帮助团队以正确的方式构建正确的功能。本课将开始一系列课程，带你走过典型的智能体开发流程：从议题开始开发新功能，确保代码有效、功能符合预期，最后成功合并到项目中。

> [!NOTE]
> 后续课程将继续使用同一对话和分支。通常，不同文件类型的工作会放在不同分支或 PR 中；为了聚焦核心概念，本练习会简化流程。

本课将：

- 根据 GitHub 议题启动新的 Copilot 对话。
- 在 Plan 模式中明确需求。
- 使用 Autopilot 模式实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

继续实现此功能时，还会更新存储库指令、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体，并打开功能 PR。

## 场景

Tailspin Toys 的目录不断扩大，用户需要按类别和发行商筛选游戏。待办议题描述了这项功能，但组合类别等细节需要在编码前确定。使用 Plan 模式确认这些决定，再授权 Autopilot 执行范围明确的实现。

## 背景

将 AI 编码智能体加入开发流程，并不会改变软件开发的基本原则；这些原则反而更加重要。大多数开发者遵循的流程大致如下：

1. 从已提交的议题开始，了解需要完成的工作。
2. 制定实现计划。
3. 编写并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 代码通过审查且持续集成检查成功后，合并代码。

> [!NOTE]
> 具体流程因团队和组织而异，但通常都与上述流程大同小异。

遵循这样的标准流程，可以确保 AI 生成的代码满足要求，并像手写代码一样经过验证。

## 对话模式

**对话模式**决定智能体具有多大自主权。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可在不同模式之间切换：

- **Interactive**：你与智能体协作。智能体提出更改建议，并等待你的输入后再继续。
- **Plan**：智能体先制定计划，且不能编辑项目文件。
- **Autopilot**：智能体自主工作，编写代码、运行测试并反复调整，直到任务完成。

先使用 Plan 模式，审查计划，然后使用 Autopilot 实现计划。

## 从议题开始

开始筛选功能之前，返回 Codespace 并确认存储库和终端已准备就绪。

1. 返回 Codespace。如果它已停止，请先重新启动。
2. 确认星级评分 PR 已合并。
3. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选功能创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd> 打开 **Issues** 选项卡。
7. 按 <kbd>A</kbd> 显示所有议题。
8. 使用方向键选中标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd> 将议题添加到提示中，并返回 **Session** 选项卡。

此时提示开头会显示 `#7`（或类似编号）。`#` 用于将 GitHub 上的议题或拉取请求（PR）添加到上下文中。

## 规划筛选功能

规划可以先明确实现功能或执行任务的方案，再交给 Copilot。处理复杂任务时，花些时间规划总是有益的。切换到 Plan 模式，让 Copilot 制定计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式。确认提示框下方的模式指示器显示 **Plan**。
2. 在上一步添加的议题引用后，输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 会先探索项目，再确定合适的方案并制定计划。

3. Copilot 可能会询问筛选功能应如何工作。根据偏好回答即可，没有唯一正确答案。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 浏览计划内容。
6. 如果计划与已确定的方案不符，让 Copilot 修改相应部分。

## 授权 Autopilot

计划已经编写并审查完毕，现在开始实现。使用 Autopilot 让 Copilot 自主处理任务，直到认为任务已完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或当前安装版本中含义相近的选项。
2. 确认提示框下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按照计划反复生成代码并运行测试。

> [!NOTE]
> 批准计划后，可能会立即开始实现，因此应先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决环境问题，再判断检查是否完成。

## 审查并验证实现

代码生成后，应像审查其他代码一样先进行审查，再合并。接下来一起检查代码并运行网站，确认一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`，检查筛选实现和测试。
3. 根据议题和规划阶段确定的方案审查结果。
4. 审查完成后，按 <kbd>Esc</kbd> 退出差异视图。
5. 检查项目验证结果，并让 Copilot 修复任何失败项。

## 体验新功能

代码看起来没问题，但能否正常运行？像之前一样启动应用，通过 Codespaces 转发端口打开网站。

1. 让 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 显示端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试按类别筛选、按发行商筛选，以及计划中确定的组合方式。
4. 确认重置和空结果的行为符合议题要求和已确定的方案。
5. 返回 Codespace，让 Copilot 停止它启动的开发服务器。

## 总结与后续步骤

你已经使用不同的对话模式构建并审查功能。本课中你：

- 根据 GitHub 议题启动了新的 Copilot 对话。
- 在 Plan 模式中明确了需求。
- 使用 Autopilot 模式实现了功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，深入了解代码生成方式，确保代码遵循已记录的开发规范：[使用自定义指令][next-lesson]。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
