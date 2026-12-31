---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：准备工作][previous-lesson] · [下一课：智能体模式 →][next-lesson]

上下文对生成式 AI 至关重要。如果任务需要按特定方式完成，或 Copilot 需要了解背景信息，就应确保它能够获取这些内容。可以通过多种方式向 Copilot 提供具体上下文，其中重要的一种是[指令文件][instruction-files]，用来说明代码生成的指导要求。

本练习将：

- 了解存储库自定义指令和按路径限定的指令文件如何向 Copilot 提供项目上下文、编码指引和文档规范。
- 在现有指令下生成筛选功能的第一个数据切片（发行商辅助函数）。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级规范。
- 重新发送相同提示，观察生成的代码如何遵循新规范。
- 提交指令更新和筛选功能切片到 `main`，让 Copilot 在下一课中使用更新后的指导。

> [!CAUTION]
> 生成的代码可能不会完全遵循你制定的规范。Copilot 的行为并非确定性结果。本练习旨在观察更新指令前后的行为趋势，而不是要求输出逐字逐句一致。

## 指令文件

### 场景

Tailspin Toys 制定了一系列开发规范和要求，包括：

- 数据层必须始终配有单元测试。
- UI 应采用暗色模式，并具有现代感。
- 应通过 TSDoc 文档注释为代码添加文档。
- 每个文件开头都应添加一段注释，说明文件用途。

通过指令文件，为 Copilot 提供符合这些开发规范所需的信息。

### 自定义指令

自定义指令可以向 Copilot 提供上下文和偏好，帮助它了解编码风格和需求。借助指令，可以引导 Copilot 提供更符合需要的建议和代码片段，例如指定编码约定、库以及注释习惯。指令既可以应用于整个存储库，也可以针对特定文件类型或任务。

指令文件分为两类：

- `.github/copilot-instructions.md`：针对该存储库的每个请求发送给 Copilot 的单个指令文件。它应包含适用于大多数聊天或 CLI 请求的项目级信息，例如技术栈、项目简介、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：针对特定任务或文件类型的指令文件，例如 TypeScript、Astro、UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中，这些指令文件仅用于 Copilot Chat 代码生成，不用于代码补全或下一处编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级指令，以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还支持采用其他标准的指令文件，例如 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

创建指令文件的完整流程超出了本研讨会的范围。不过，示例项目展示了有代表性的做法。概括来说：

- 在 `copilot-instructions.md` 中集中编写项目级指导，例如项目用途、结构和全局编码规范。
- 使用 `*.instructions.md` 为特定文件类型（例如单元测试、Astro 组件和数据层）或任务提供指导。
- 使用自然语言，保持说明清晰，并提供正确和错误代码的示例。

创建指令文件没有唯一正确的方法，使用 AI 也是如此。通过实践找出最适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有完善的指令文件。浏览项目中的指令时，你会看到针对多种任务的说明，例如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成指令文件。各个使用界面提供的入口不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。相关课程会在适用时介绍这些功能。
>
> 需要模板或起点？可以浏览包含大量指令文件、自定义智能体和其他资源的 [awesome-copilot][awesome-copilot]。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索项目中的自定义指令文件

花些时间阅读存储库中的指令文件：其中包含一个核心 `copilot-instructions.md` 和多个针对不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，留意项目简述，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。注意 **Code standards** 下还有 **GitHub Actions Workflows** 相关指导。这些内容适用于你与 Copilot 的各种交互。
3. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意其中包含 Astro、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。查看顶部的 `applyTo` 字段，它使用相对于存储库根目录的 glob 来确定指令适用范围。这里，任何符合 `**/*.test.ts` 的 TypeScript 测试文件都会匹配。
5. 阅读项目中有关创建单元测试的具体指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md` 并查看文件末尾。留意它指向其他指令文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。通过这种方式，可以将大型指令集拆分为可复用的小文件，并提供示例供 Copilot 参考。文件路径相对于指令文件所在目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码规范，但尚未要求添加代码文档。接下来将添加 TSDoc 注释和文件注释头的规则。

## 为更改创建分支

遵循最佳实践，为更改创建分支。

1. 返回上一练习使用的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前先使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，启动全新对话。不同练习使用的模式和模型可能不同，具体步骤会在相应位置说明。

为了了解自定义指令的影响，先使用现有指令发送提示。稍后更新指令后，再发送相同提示并比较结果。

1. 关闭之前练习中打开的编辑器选项卡，让 Copilot 只获取需要的上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 了解辅助函数应放置的位置。
3. 在 Chat 视图的智能体下拉菜单中选择 **Agent**，让 Copilot 可以修改文件。

   ![显示 Chat 视图中智能体选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更改，通常会同时修改辅助函数文件和测试。
6. 留意生成的辅助函数是一个带类型的函数，以 `db` 客户端作为第一个参数，并返回带类型的发行商数组。这遵循 `.github/instructions/drizzle.instructions.md` 中适用于 `src/lib/*.ts` 的数据层约定。
7. 留意生成的代码**没有** TSDoc 文档注释和文件级注释头。

> [!CAUTION]
> Copilot 具有概率性，有时即使没有明确要求也可能添加文档注释。若出现这种情况也没有问题；本练习的重点仍是观察更新指令后行为的一致性变化。

## 添加存储库级规范

如前所述，`.github/copilot-instructions.md` 用于提供项目级信息。接下来添加编码规范，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，位置大约在第 27 行。当前部分记录了项目编码规范，但尚未要求添加代码文档，这也是生成的辅助函数没有文档注释的原因。
3. 在现有规范下方添加以下 Markdown，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 指令文件既可以放在存储库级别（`.github/copilot-instructions.md`），也可以使用 `*.instructions.md` 针对特定语言、文件类型或任务提供说明。存储库级文件适合放置文档注释规则等项目级规范。

## 重新发送提示并观察变化

1. 返回 Copilot Chat 并选择 **New Chat**，清空对话内容。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot 聚焦于正确的文件。
3. 重新发送相同提示：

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

5. 查看生成的函数现在是否包含类似以下 TSDoc 注释：

   ```typescript
   /**
    * 返回包含所有发行商 ID 和名称的列表。
    *
    * @param db - Drizzle 数据库客户端。
    * @returns 解析为发行商对象数组的 Promise。
    */
   ```

现在已经引导 Copilot 遵循新的项目规范，并将其应用于下一练习会继续使用的实际代码。

## 提交指令并推送分支

指令文件与其他项目资源一样，也应使用源代码管理。接下来提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
2. 在终端中运行以下命令，确认指令更新和辅助函数更改均已存在：

   ```bash
   git status
   ```

3. 暂存并提交指令更新，以及 Copilot 为辅助函数基础工作所做的全部更改：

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

分支推送后，创建一个拉取请求，并将其关联到待办列表中有关文档规范的议题。也可以让 Copilot 使用已连接的 GitHub 工具查找议题、创建 PR 并完成合并。

> [!NOTE]
> 这是第一次让 Copilot 代表你在 GitHub 上执行操作。项目模板已配置 GitHub 工具，无需额外设置。Copilot 首次使用 GitHub 工具时，VS Code 可能会提示你登录 GitHub。按提示完成登录即可。后续课程会介绍此连接如何使用 Model Context Protocol。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确认智能体选择器中选中了 **Agent**。
3. 让 Copilot 查找与更新指令文件相关的议题，并根据当前分支创建 PR，说明指令更新和新的发行商辅助函数基础工作：

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会查找议题并创建 PR。
5. 当 Copilot 请求**允许**代表你执行 GitHub 操作时，检查操作内容并酌情选择 **Allow**。
6. PR 创建后，使用以下提示让 Copilot 合并 PR 并将本地分支切回 main：

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 当 Copilot 请求**允许**代表你执行 GitHub 操作和运行 shell 命令时，检查命令并酌情选择 **Allow**。

现在已经借助 GitHub Copilot 创建并合并了一个拉取请求。

## 总结与后续步骤

你已经了解 Copilot 如何读取项目指令，并在 VS Code 中：

- 发送代码生成提示，观察现有指令下生成的代码。
- 在 `.github/copilot-instructions.md` 中添加存储库级规范。
- 重新发送相同提示，观察生成代码如何遵循新规范。
- 将指令更新和辅助函数基础代码提交到 `main`，供下一课继续使用。

接下来在[智能体模式][next-lesson]中应用这些指令，让 Copilot 跨文件添加新功能。

## 资源

- [GitHub Copilot 指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义指令][personal-instructions]
- [Awesome Copilot — 指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
