---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几课中，你让 GitHub Copilot cloud agent 承担了三项与改善用户体验和添加功能有关的任务。虽然 cloud agent 可以异步自主工作，但监控任务仍然很重要。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制中心，可以查看所有拥有未关闭拉取请求（PR）的智能体任务、检查已执行的操作，还可以引导正在进行的会话。

本课将：

- 浏览智能体页面并监控 cloud agent 任务。
- 引导正在进行的会话，让智能体添加其他功能。

## 场景

将高对比度模式分配给智能体后，团队意识到也可以同时添加浅色模式。由于目前正修改网站样式并添加模式切换功能，因此一起实现浅色模式很合适。你将引导智能体在实现高对比度模式的同时添加浅色模式。

## 查看 Copilot cloud agent 任务

查看分配给 Copilot cloud agent 的所有任务当前状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到已分配给 Copilot 的任务，包括：
   - 为代码库补充文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建环境。
   - 设置 MCP 服务器。
   - 执行完成所分配任务的各项步骤。

> [!NOTE]
> 列出的具体步骤会因 Copilot 的工作状态和采用的方案而异。

4. 同时查看右侧显示的拉取请求（PR）面板，了解 PR 和已更改文件，以便进一步监控。

## 引导 cloud agent

已了解当前任务的状态，现在要求 Copilot 在实现高对比度模式时也加入浅色模式切换。

1. 选择与添加高对比度模式相关的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

   ![控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 等待几分钟，直到会话显示已完成环境设置并开始工作。此时会出现类似下面的消息。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面中突出显示“Steer active session while Copilot is working”对话框的截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 观察 Copilot 如何确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会继续处理更新后的任务。它会先完成收到消息时正在执行的步骤，然后将新要求加入工作流程。

这也需要几分钟，期间可以暂停一下，回顾目前学习和体验的内容。

## 总结与后续步骤

本课介绍了 Copilot agents 页面，这是监控和引导 GitHub Copilot cloud agent 任务的中心位置。你可以通过这个控制中心跟踪所有进行中和已完成的任务、审查正在执行的工作，以及调整进行中任务的范围或提供更多指导。

本课中你：

- 使用控制中心和智能体页面监控 cloud agent 任务。
- 引导正在进行的会话，让智能体添加其他功能。

Copilot 正在完成无障碍功能，接下来审查它创建的[拉取请求并迭代改进][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
