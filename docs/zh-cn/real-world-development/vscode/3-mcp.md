---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：智能体模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

刚才已使用 Agent Mode 构建筛选功能。创建拉取请求前，应确认功能在浏览器中确实可用。不必亲自操作应用，而是连接 **Playwright MCP 服务器**，让 Copilot 使用真实浏览器测试功能，然后发布分支并创建 PR。

本练习将：

- 了解 Model Context Protocol（MCP）以及 MCP 服务器如何扩展 Copilot 工具。
- 在工作区中添加 Playwright MCP 服务器。
- 让 Copilot 使用该服务器在浏览器中手动测试筛选功能。
- 发布分支并创建筛选功能拉取请求。

## 什么是 Model Context Protocol（MCP）？

当 Agent Mode 能够访问编辑器之外的资源时，功能会更强大。Copilot 通过 Model Context Protocol（MCP）与外部工具和服务通信。

![显示 Agent Mode 内部组件及其与上下文、LLM 和工具交互方式的示意图，其中包括 MCP 服务器和 VS Code 扩展提供的工具](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)为 AI 智能体提供了与外部工具和服务通信的方式。借助 MCP，智能体可以实时获取最新信息（使用资源），并代表你执行操作（使用工具）。

智能体通过 MCP 服务器访问这些工具和资源。MCP 服务器充当智能体与外部工具之间的桥梁，并负责管理与外部工具的通信，例如已有 API 或 NPM 包。每个 MCP 服务器都提供一组可供智能体访问的工具和资源。

以下是一些常见的 MCP 服务器：

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：提供一组用于管理 GitHub 存储库的 API。智能体可以创建存储库、更新现有存储库以及管理议题和拉取请求。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：使用 Playwright 提供浏览器自动化功能。智能体可以访问网页、填写表单和选择按钮。

还有许多其他 MCP 服务器，可以访问不同的工具和资源。GitHub 提供 [MCP 注册表](https://github.com/mcp)，帮助用户发现并参与 MCP 生态。

> [!CAUTION]
> 出于安全考虑，应像对待项目中的其他依赖项一样审慎使用 MCP 服务器。使用前仔细审查源代码、验证发布者并评估安全影响。只使用可信的 MCP 服务器，并谨慎授予其访问敏感资源或执行操作的权限。

## 检查 MCP 配置

`.vscode/mcp.json` 文件用于配置 VS Code 工作区中的 MCP 服务器。

1. 在 Codespace 中打开 `.vscode/mcp.json`。
2. 可以看到已配置好的 `github` 服务器：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

此 `github` 配置来自项目模板，因此 Copilot 能在上一练习中读取议题列表。它使用[远程 GitHub MCP 服务器][remote-github-mcp-server]，无需在本地安装；VS Code 通过 HTTP 连接，并在 Copilot 首次调用工具时要求你登录 GitHub。

## 添加 Playwright MCP 服务器

接下来添加第二个服务器。[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供可控浏览器，正好可以用来测试功能。

1. 在 `.vscode/mcp.json` 中的 `github` 同级添加 `playwright` 项，使文件如下所示：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. 保存文件。

与远程 `github` 服务器不同，`playwright` 是**本地**服务器：VS Code 会运行 `npx @playwright/mcp@latest` 来启动它。`--headless` 标志让 Playwright 在后台运行浏览器，无需显示窗口，因此适用于没有桌面环境的 Codespace。

> [!NOTE]
> Tailspin Toys 项目已使用 Playwright 运行端到端测试，因此通常已安装浏览器。如果 Copilot 之后报告缺少浏览器，让它运行 `npx playwright install chromium` 并重试。

## 启动并信任服务器

VS Code 会按需启动 MCP 服务器：Copilot 首次需要服务器工具时，VS Code 会启动服务器并询问你是否信任它。

1. 在 `.vscode/mcp.json` 中，`playwright` 配置上方会显示 **Start** 操作。选择它以立即启动服务器，并确认配置正确。
2. 如果 VS Code 询问是否信任服务器，请先审查配置，再选择信任以启动服务器。

手动启动是可选的。如果跳过，VS Code 会在下一步 Copilot 首次使用服务器工具时启动它，并要求你确认信任。

## 测试筛选功能

[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供真实浏览器。无需亲自操作应用，智能体即可打开页面、导航、应用筛选并读取结果，然后总结观察结果。无需离开对话即可快速确认功能是否符合预期。

Playwright MCP 服务器基于页面的[无障碍树][playwright-mcp-server]而非截图工作。这意味着智能体会读取带标签的结构化元素（如按钮、链接和列表项），与辅助技术的工作方式类似。因此，快速功能检查也可以顺便验证基本的无障碍体验。

连接服务器并启动应用后，发送以下提示，让 Copilot 测试刚构建的筛选功能：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot 会通过 Playwright MCP 服务器启动浏览器、逐步完成测试并报告结果。根据议题验收条件审查总结。如果发现问题，可以提出后续问题，或让 Copilot 修复代码后再创建 PR。

> [!NOTE]
> 执行测试时，应用必须在 `http://localhost:4321` 运行。如果已停止开发服务器，请先重新启动。Copilot 首次使用 Playwright MCP 服务器时，可能需要下载浏览器。如果提示缺少浏览器，让它运行 `npx playwright install chromium` 并重试。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

确认功能正常后，创建拉取请求（PR），供团队审查。首先发布 `filtering-vscode` 分支。

1. 打开 Codespace 中的 **Source Control** 面板，审查 Copilot 所做的更改。
2. 选择 **+** 图标暂存更改。
3. 使用 **Sparkle** 按钮生成提交消息。

   ![显示更改列表的 Source Control 面板屏幕截图](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**，将分支推送到存储库。

## 创建拉取请求

可以通过 github.com、GitHub 命令行界面（CLI）等方式创建拉取请求。也可以让已连接 GitHub 的 Copilot 为你创建 PR，并关联到相关议题。

1. 打开 Copilot Chat 面板并选择 **New Chat**，启动新会话。
2. 确认已在智能体下拉菜单中选择 **Agent**，以便 Copilot 使用 GitHub 工具。
3. 发送以下提示，让 Copilot 创建 PR：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 根据需要选择 **Continue**，允许 Copilot 查找信息并执行操作。首次使用 GitHub 工具时，系统可能会提示你登录 GitHub。按提示完成登录。
5. Copilot 会搜索议题、找到正确的议题并创建 PR。
6. 选择 Copilot 提供的链接以审查 PR，但**不要合并**。

## 总结与后续步骤

恭喜！本练习中你：

- 了解了 Model Context Protocol（MCP）以及 MCP 服务器如何扩展 Copilot 工具。
- 在工作区中添加了 Playwright MCP 服务器。
- 使用它在发布筛选功能前通过浏览器进行手动测试。
- 发布分支并创建了筛选功能 PR。

你已经使用 MCP 服务器测试功能，但 MCP 还有其他扩展 Copilot 的用途。接下来创建一个[自定义智能体][next-lesson]，让无障碍审查等专门任务更高效。

## 资源

- [MCP 是什么，为什么大家都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP 注册表][mcp-registry]
- [VS Code 中的 MCP 服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
