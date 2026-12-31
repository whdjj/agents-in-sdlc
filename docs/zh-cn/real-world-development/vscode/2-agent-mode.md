---
title: "练习 2 - 使用 Copilot Agent Mode 添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并运行测试等操作。开发者需要查找所有相关文件、进行修改、运行测试、调试、查找遗漏的文件并再次更新，整个过程可能会反复进行。

Copilot Agent Mode 可以帮助处理这些工作。

Copilot Agent Mode 能在 IDE 中更自主地工作。它的工作方式类似开发者：先探索项目结构，再执行必要的更新、运行测试等任务，并自动修复发现的问题。接下来了解如何使用 Agent Mode 为网站添加功能。

> [!NOTE]
> Agent Mode 和 cloud agent 名称相似，但提供的是两种不同体验。Agent Mode 在 IDE 中执行任务，便于快速反馈和交互。Cloud agent 则像团队成员一样异步工作，通过议题和拉取请求与你协作。

本练习将介绍：

- Copilot Agent Mode 如何探索项目、查找相关文件并协调修改。
- GitHub Copilot Agent Mode 如何跨 UI 和数据层实现新功能。
- 合并前如何审查 Copilot Agent Mode 生成的更改和测试。

## 场景

随着游戏列表不断增长，你希望用户可以按类别和发行商筛选。上一练习已添加发行商辅助函数，现在使用 Copilot Agent Mode 完成数据层、UI 和测试中的其余工作。

## 运行 Tailspin Toys 网站

先探索 Tailspin Toys 网站，了解其当前功能，再进行修改。

该网站是一个以开发者为主题的桌游众筹平台，可查看游戏列表和详情。网站是一个 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库；没有单独的后端 API，也没有客户端 UI 框架。可复用的数据访问辅助函数位于 `src/lib/`，交互功能则使用精简且限定作用域的 Astro `<script>` 和标准 DOM API 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动单个 Astro 开发服务器。按以下步骤在 GitHub Codespace 中运行：

1. 返回 Codespace。上一练习结束后应已切换回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），在 Codespace 中打开新终端。
3. 创建筛选功能分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，会显示类似以下地址：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现询问是否打开 `http://localhost:4321` 的对话框，请选择 **x** 关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择终端中的 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 Codespace 中选择终端里的 localhost 链接时，系统会自动将你转到 `https://<your-codespace-name>-4321.app.github.dev/`。这是指向 Codespace 的私有隧道，网站现在由 Codespace 托管。

### 浏览网站

网站运行后，可以查看其功能。主要功能包括：

- **主页**：显示桌游列表，包括标题、图片和描述。
- **游戏详情页**：选择游戏后会打开详情页，显示标题、描述、发行商和类别等信息。

## 通过 Copilot 浏览待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，启动全新对话。不同练习的模式和模型选择可能不同，具体步骤会在相应位置说明。

网站目前已具备基本功能，但还可以添加新能力。先查看待办事项列表。使用项目模板时，系统已自动创建一组议题；让 GitHub Copilot 展示这些议题。

1. 在 Chat 视图的智能体下拉菜单中选择 **Agent**。Agent 可以自主规划和跨文件实现更改、运行终端命令并调用工具。

   ![显示 Chat 视图中智能体选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

2. 在可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会的作者并未推荐特定模型。编写本研讨会时使用的是 Claude Sonnet 4.5，因此练习中列出了该模型，希望生成的代码建议相对一致。不过，LLM 的行为具有概率性，因此收到的建议可能与示例不同。这是正常且符合预期的。

> [!NOTE]
> 由于 LLM 的概率特性，Copilot 可能会使用其他 MCP 命令，但仍应能够完成任务。

3. 发送以下提示，让 Copilot 查看议题待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，允许运行列出所有议题的命令。
5. 查看生成的议题列表。

Copilot 还会根据它认为对用户最有帮助的程度对议题进行排序。

## 查看指令文件

让智能体生成代码前，先查看用于向 Copilot 提供项目上下文的指令文件。`.github/instructions/ui.instructions.md` 文件介绍了如何为网站添加功能。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 查看其中的整体指导，包括：
   - 项目架构概述。
   - 组件设计、可测试性和无障碍原则。
   - 指向特定文件类型指令的链接，包括 Astro、Tailwind CSS 和 Drizzle。

> [!TIP]
> 指令文件可以引用其他指令文件和项目文件。路径相对于指令文件所在位置。这样可以复用指令、拆分大型指令集，并提供模板和示例。

## 实现筛选功能

要完成筛选功能，至少需要对应用进行三项更新：

- 在数据层（`src/lib/`）添加或完善筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页，添加筛选 UI。

此外，合并前还必须运行并通过测试。Copilot Agent Mode 可以完成这些任务。开始添加功能：

1. 可以继续当前 Copilot 对话，也可以选择 **New Chat** 启动新对话。
2. 选择 **Add Context**、**Instructions**，然后选择 **ui** 指令文件。

   ![显示如何选择 UI 指令文件的屏幕截图](../../../_images/ex3-select-instructions-file.png)

3. 确认在 Chat 视图的智能体下拉菜单中仍然选择了 **Agent**。

   ![显示 Chat 视图中智能体选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

4. 确认仍选择 **Claude Sonnet 4.5** 模型。
5. 使用以下提示，让 Copilot 根据待办议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 探索项目并查找相关文件。它会定位数据层辅助函数、UI 和测试，然后修改文件并运行测试。

   ![Copilot 探索项目文件的屏幕截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个步骤，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂程度，这可能需要几分钟。过程中，代码编辑器中可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有更改都会显示相应按钮，因此不必在工作进行时选择它们。

7. Copilot 提示时，选择 **Continue** 运行测试。

   ![Copilot Chat 面板中要求用户确认运行测试的对话框屏幕截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会出现暂停，甚至有测试失败。这是正常现象。Copilot 会在生成代码和运行测试之间反复调整，直到完成任务且未发现错误。

   ![完整 Copilot Agent Mode 对话的屏幕截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码是否存在问题。

> [!CAUTION]
> 始终要审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行网站的浏览器，体验新功能。
11. 确认功能正常并完成代码审查后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结与后续步骤

恭喜！本练习介绍了如何使用 GitHub Copilot Agent Mode 为 Tailspin Toys 网站添加功能。你了解了：

- GitHub Copilot Agent Mode 如何跨 UI 和数据层实现新功能。
- Copilot Agent Mode 如何探索项目、查找相关文件并协调修改。
- 合并前如何审查 Agent Mode 生成的更改和测试。

接下来使用 [Playwright MCP 服务器测试功能][next-lesson]，并创建功能拉取请求。

### 扩展练习：实现分页

随着游戏列表不断增长，网站需要支持分页。使用本练习学到的技能，让 Copilot 更新网站以实现分页。规划代码时可以考虑：

- 遵循现有最佳实践，包括使用现有指令文件。
- 确定分页方式，例如允许用户选择每页大小，或使用固定值。
- 编写提示时，为 Copilot 提供实现所需的指导。
- 根据需要反复与 GitHub Copilot 协作，提供上下文并要求修改。这是正常的工作方式。

## 资源

- [Copilot 的 ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的 Agent Mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
