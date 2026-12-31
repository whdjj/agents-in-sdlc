---
title: "第 4 课 - 使用自定义指令指导 Copilot"
description: "了解存储库指令，添加文档规范，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

上下文对生成式 AI 至关重要。如果任务需要按特定方式完成，应让 Copilot 能够获取相关指导。[指令文件][instruction-files]不仅说明需要编写什么代码，还说明代码应如何组织。现在已经实现筛选功能，接下来了解 Copilot 使用的指令、添加文档规范，并将其应用于代码。

本课将：

- 了解存储库指令和按路径限定的指令文件如何传递给智能体。
- 更新指令文件，确保遵循编码规范。
- 了解指令文件对代码的影响。

## 场景

Tailspin Toys 制定了一系列开发规范和要求，包括：

- 注释应说明意图和不明显的决定，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值；如果存在可注入的 `db` 参数，也应予以说明。
- 可复用 Astro 组件应说明其 `Props` 契约；相关代码变化时，注释也应保持更新。
- 保留现有格式和 lint 指引。

使用指令文件，为 Copilot 提供符合这些开发规范所需的信息。

## 指令文件

自定义指令可以为 Copilot 提供上下文和偏好，帮助它了解编码风格和需求。通过指令，可以引导 Copilot 提供更符合需求的建议和代码片段，例如指定编码约定、库以及注释习惯。指令既可以应用于整个存储库，也可以仅应用于特定文件类型或任务。

指令文件分为两类：

- `.github/copilot-instructions.md`：针对该存储库所有请求发送给 Copilot 的单个指令文件，应包含适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导的指令文件。

> [!NOTE]
> 其他指令格式及其支持情况因环境而异。使用前请查阅[自定义指令支持参考][custom-instructions-support]。

## 探索项目中的自定义指令文件

先查看入门项目中已有的指令文件，再进行修改，以便了解其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而非终端）中打开 `.github/copilot-instructions.md`。
3. 查看项目简介和编码指引。这些指令适用于在此存储库中与 Copilot 进行的所有交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件，例如 Astro、Drizzle 数据层和测试相关指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。查看顶部的 `applyTo` 字段，它指定了指令适用的文件 glob。
6. 查看 `.github/instructions/drizzle.instructions.md` 中指向其他指令文件和项目文件的链接。通过这种方式，可以将较大的指令集拆分成小型可复用文件，并提供示例供 Copilot 参考。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting guidance** 部分介绍了项目编码规范，但目前尚未要求添加代码文档。接下来将添加 TSDoc 注释和文件注释头的规则。

## 创建分支

遵循最佳实践，为更改创建分支。

1. 返回上一课使用的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前先使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 下面的练习开始前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，以启动全新的对话。不同练习的模式和模型选择可能不同，具体步骤会在相应位置说明。

先使用现有指令发送提示，再修改指令文件，以便观察影响。

1. 关闭之前练习中打开的编辑器选项卡，让 Copilot 只获取所需的上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 了解辅助函数应放置的位置。
3. 在 Chat 视图的智能体下拉菜单中选择 **Agent**，以便 Copilot 修改文件。

   ![显示 Chat 视图中智能体选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更改，通常会同时修改辅助函数文件和测试。
6. 留意生成的辅助函数是带类型的函数，以 `db` 客户端作为第一个参数，并返回带类型的发行商数组。这遵循了 `.github/instructions/drizzle.instructions.md` 中适用于 `src/lib/*.ts` 的数据层约定。
7. 留意生成的代码**没有** TSDoc 注释和文件级注释头。

> [!CAUTION]
> Copilot 具有概率性，有时即使未明确要求，也可能添加文档注释。若出现这种情况也没有问题；本练习重点是观察更新指令后行为的一致性变化。

## 添加存储库级规范

`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。接下来添加编码规范，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，位置大约在第 27 行。当前规范尚未提及代码文档，这也是生成的辅助函数没有文档注释的原因。
3. 在现有规范下方添加以下内容，要求 Copilot 添加文件注释头和 TSDoc 注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 指令文件既可以放在存储库级别（`.github/copilot-instructions.md`），也可以通过 `*.instructions.md` 针对特定语言、文件类型或任务提供指导。存储库级文件适合放置文档注释规则等适用于整个项目的规范。

## 重新发送提示并观察变化

1. 返回 Copilot Chat 并选择 **New Chat**，清空对话内容。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot 聚焦于正确的文件。
3. 重新发送相同的提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 查看生成的文件现在是否以类似以下注释开头：

   ```typescript
   /**
    * Tailspin Toys 众筹平台的发行商数据访问辅助函数。
    * 提供从数据库检索发行商信息的函数。
    */
   ```

5. 查看生成的函数现在是否包含类似以下的 TSDoc 注释：

   ```typescript
   /**
    * 返回包含所有发行商 ID 和名称的列表。
    *
    * @param db - Drizzle 数据库客户端。
    * @returns 解析为发行商对象数组的 Promise。
    */
   ```

现在已经引导 Copilot 遵循新规范，并将其应用于后续练习会继续使用的实际代码。

## 提交指令并推送分支

指令文件和其他项目资源一样，也应通过源代码管理进行维护。接下来提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
2. 在终端中运行以下命令，确认指令更新和辅助函数更改均已存在：

   ```bash
   git status
   ```

3. 暂存并提交指令更新，以及 Copilot 为辅助函数基础代码所做的所有更改：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示其他配套更新（例如测试），也要添加这些文件。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，创建拉取请求并将其关联到待办事项中的文档规范议题。也可以让 Copilot 使用已连接的 GitHub 工具查找议题、创建 PR 并完成合并。

> [!NOTE]
> 这是第一次让 Copilot 代表你在 GitHub 上执行操作。项目模板已配置 GitHub 工具，无需额外设置。Copilot 首次使用工具时，VS Code 可能会要求登录 GitHub。按提示完成登录即可。后续课程会介绍此连接如何通过 Model Context Protocol 工作。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确保在智能体选择器中选择了 **Agent**。
3. 让 Copilot 查找与更新指令文件相关的议题，并根据当前分支创建 PR，说明指令更新和新的发行商辅助函数基础代码：

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会查找议题并创建 PR。
5. 当 Copilot 请求**允许**代表你执行 GitHub 操作时，检查操作内容并酌情选择 **Allow**。
6. PR 创建后，让 Copilot 合并 PR 并将本地分支切回 main：

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 当 Copilot 请求**允许**代表你执行 GitHub 操作和运行 shell 命令时，先检查命令，再酌情选择 **Allow**。

现在已经借助 GitHub Copilot 创建并合并了拉取请求。

## 总结与后续步骤

你已经了解 Copilot 如何读取指令文件，并在 VS Code 中：

- 发送代码生成提示，观察现有指令下 Copilot 的输出。
- 在 `.github/copilot-instructions.md` 中添加存储库级规范。
- 重新发送相同提示，观察代码如何遵循新规范。
- 将指令更新和辅助函数基础代码提交到 `main`，供下一课继续使用。

接下来在[智能体模式][next-lesson]中应用这些指令，让 Copilot 跨文件添加新功能。

## 资源

- [自定义 GitHub Copilot 指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义指令][personal-instructions]
- [Awesome Copilot — 指令文件及其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
