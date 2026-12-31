---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本练习中，你已经与 GitHub Copilot 协作完成多项改善用户体验和添加功能的任务：为代码添加文档、为设计团队构建相关游戏功能，以及实现包括高对比度和浅色模式切换在内的无障碍功能。接下来检查代码更改，并在必要时向 Copilot 提供反馈，改进实现。

### 场景

如前面多次提到的，加入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。始终应审查生成的代码并遵循常规 DevOps 流程。现在先审查 GitHub Copilot 为代码文档、相关游戏功能和无障碍功能提出的更改，再为团队其他成员启用审查。

## 安全与 GitHub Copilot cloud agent

Copilot cloud agent 会在无人监督的情况下异步执行任务，因此设有若干安全限制：

- Copilot 只能读取存储库，并且仅能写入用于其工作的分支。
- Cloud agent 在 GitHub Actions 中运行，并创建独立的一次性环境来执行工作。
- 任何 GitHub Actions 工作流都必须经过人工批准后才能运行。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，MCP 服务器也不例外。

## 审查生成的文档

先探索 GitHub Copilot cloud agent 创建的第一个拉取请求（PR）：为代码添加文档。此练习将使用 GitHub.com 上标准的 PR 界面。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是预期情况，因为 Copilot 默认情况下只能有限访问外部资源，包括外部 MCP 服务器。如果需要，可以[自定义或禁用 Copilot cloud agent 防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开 PR 列表。
3. 打开标题类似 **Add missing documentation** 的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 会带有 **[WIP]** 标记。此时等待 Copilot 完成任务即可。这可能需要几分钟，可以趁机休息一下或回顾已学内容。

4. PR 准备就绪后，选择 **Files changed** 选项卡并审查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新增或更新的代码文档。具体更改可能因情况而异。

   审查更改时，查看是否包含 TSDoc 文档注释、TypeScript 约定和注释头。这些内容遵循你在练习 2 开始时查看的自定义指令文件。

6. 审查完成且确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流正在等待批准。
8. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流应会出现在 PR 的检查区域中并开始运行。如果一切正常，单个 Astro 应用的项目检查应全部通过。此过程可能需要几分钟。

## 请求 GitHub Copilot 修改

与 Copilot 协作并非单向流程。你可以像提及团队成员一样，在 PR 评论或代码内联评论中提及 Copilot。Copilot 会读取评论并启动另一个会话来处理意见。由于结果不是确定性的，无法提供固定提示文本。可以让 Copilot：

- 为每个代码文件顶部添加简短说明其用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用结构。

1. 在评论中使用 **@copilot** 提及 Copilot，要求它修改生成的文档。可以使用上述建议，也可以提出其他与代码文档有关的改进要求。
2. 选择 **View Session**，观察 Copilot 完成工作。Copilot 会启动新会话来进行更新。
3. 选择 **Back to pull request**，返回 PR。

   ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成修改后，PR 中会出现新的提交。
5. 选择 **Files changed** 选项卡并审查更改。

如果满意，可以继续迭代。准备就绪后，将 PR 从草稿状态改为可审查，然后合并。

![将 PR 转为可审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

返回 Copilot 为“在游戏详情页显示相关游戏”议题创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 打开标题类似 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查完成且确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有工作流正在等待批准。
7. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 工作流应会出现在 PR 的检查区域中并开始运行。如果一切正常，单个 Astro 应用的项目检查应全部通过。此过程可能需要几分钟。
9. **可选：** 可以在 Codespace 中切换到此分支，手动测试相关游戏功能。打开 Codespace 终端，将 `<branch-name>` 替换为 Copilot 创建的分支名称（例如 **copilot/fix-8**），然后运行以下命令：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot 已构建相关游戏功能。与之前一样，可以通过迭代让 Copilot 更新功能，例如调整显示的相关游戏数量，或为代码文件添加注释头和 TSDoc 注释（请记住，分配此任务时自定义指令还没有更新）。与之前一样，在 **Conversation** 选项卡添加评论，Copilot 就会启动新会话处理请求。

## 审查无障碍功能

最后，审查通过自定义无障碍智能体实现的功能。此 PR 应同时包含练习 3 中分配的高对比度模式，以及练习 4 在控制中心中要求添加的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 打开标题类似 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 会带有 **[WIP]** 标记。此时等待 Copilot 完成即可，可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查实现时，特别留意：
   - 用于切换显示模式的 UI 组件。
   - 使用本地存储持久化用户偏好。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 审查完成且确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流正在等待批准。
8. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流应会出现在 PR 的检查区域中并开始运行。如果一切正常，单个 Astro 应用的项目检查应全部通过。此过程可能需要几分钟。
10. **可选：** 可以在 Codespace 中切换到此分支，手动测试无障碍功能。在 Codespace 中打开终端，将 `<branch-name>` 替换为 Copilot 创建的分支名称，然后运行以下命令：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，并在浏览器中测试高对比度和浅色模式开关，确认它们工作正常且在重新加载页面后仍能保持设置。

注意自定义无障碍智能体如何帮助 Copilot 遵循无障碍最佳实践来实现这些功能。如果发现无障碍方面的问题或可改进之处，可以像处理之前的 PR 一样，在评论中提及 **@copilot** 并要求更新。

## 可选练习：继续委派任务

Cloud agent 最适合处理可以交给它并由你继续其他工作的待办事项。可以向存储库提交几个新议题并分配给 Copilot，练习这种协作方式。例如：

- 在游戏详情页创建支持者兴趣表单。
- 为游戏列表页添加分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成 Cloud agent 练习。在这些课程中，你：

- **检查了存储库中的自定义指令文件**，以便稍后观察它们对 cloud agent 输出的影响。
- **将议题分配给 Copilot cloud agent**，观察它设置环境、规划并异步执行任务。
- **创建并使用自定义智能体**实现无障碍功能，包括高对比度和浅色模式切换。
- **使用 Copilot agents 页面作为控制中心**，监控并引导正在进行的无障碍会话。
- **审查并迭代改进 cloud agent 创建的 PR**，通过提及 `@copilot` 请求更改并批准工作流。

## 回顾与后续步骤

你已完成 Cloud agent 练习。若要继续探索，其他练习可以补充本次学习内容：

- 🖥️ **[VS Code 练习](../../vscode/)** — 直接在 IDE 中体验 Copilot Chat Agent Mode 和 MCP 集成。
- 💻 **[CLI 练习](../../cli/)** — 在终端中交付两项经过审查的更改，体验 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体桥接功能。

也可以在自己的存储库中尝试以下后续练习：

- 将重构或测试覆盖率议题分配给 cloud agent。
- 为其他领域创建自定义智能体。
- 为其他技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot cloud agent 防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
