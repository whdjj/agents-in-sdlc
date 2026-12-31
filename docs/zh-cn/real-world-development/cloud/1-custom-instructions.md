---
title: "练习 1 - 自定义指令（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：准备工作][previous-lesson] · [下一课：Copilot cloud agent →][next-lesson]

上下文对生成式 AI 至关重要。如果任务需要按特定方式完成，或 Copilot 需要了解背景信息，就应确保它能够获取相关内容。[指令文件][instruction-files]可以提供指导，让 Copilot 不仅了解要做什么，也了解如何完成。

本练习将：

- 了解存储库自定义指令和按路径限定的指令文件如何向 Copilot 提供项目上下文、编码指引和文档规范。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级规范。

> [!NOTE]
> 与 VS Code 和 CLI 练习不同，本练习不会比较更新指令前后的提示结果。Copilot cloud agent 会异步处理 GitHub 议题，因此很难实时并排展示影响。稍后审查 cloud agent 创建的拉取请求时，可以观察指令文件发挥的作用。

## 指令文件

### 场景

Tailspin Toys 制定了一系列开发规范和要求，包括：

- 数据层必须始终配有单元测试。
- UI 应采用暗色模式，并具有现代感。
- 应通过 TSDoc 文档注释为代码添加文档。
- 每个文件开头都应添加一段注释，说明文件用途。

使用指令文件，为 Copilot 提供符合这些开发规范所需的信息。

### 自定义指令

自定义指令可以向 Copilot 提供上下文和偏好，帮助它了解编码风格和需求。通过指令，可以引导 Copilot 提供更符合需要的建议和代码片段，例如指定编码约定、库以及注释习惯。指令既可以应用于整个存储库，也可以针对特定文件类型或任务。

指令文件分为两类：

- `.github/copilot-instructions.md`：针对该存储库的每个请求发送给 Copilot 的单个指令文件。它应包含适用于大多数聊天或 CLI 请求的项目级信息，例如技术栈、项目简介、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：针对特定任务或文件类型的指令文件，例如 TypeScript、Astro、UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中，这些指令文件仅用于 Copilot Chat 代码生成，不用于代码补全或下一处编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 在生成代码时都会使用存储库级指令，以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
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
2. 浏览文件，留意项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。注意 **Code standards** 下还有 **GitHub Actions Workflows** 相关指导。这些内容适用于你与 Copilot 的各种交互。
3. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意其中包含 Astro、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。查看顶部的 `applyTo` 字段，它指定了指令适用的文件 glob。这里，符合 `**/*.test.ts` 的 TypeScript 测试文件都会匹配。
5. 查看项目中特定的单元测试编写说明。
6. 最后打开 `.github/instructions/drizzle.instructions.md` 并查看文件末尾。留意它指向其他指令文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。通过这种方式，可以将大型指令集拆分为可复用的小文件，并提供示例供 Copilot 参考。文件路径相对于指令文件所在目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码规范，但尚未要求添加代码文档。接下来将添加 TSDoc 注释和文件注释头的规则。

## 添加存储库级规范

接下来在项目范围的规则中添加 TSDoc 文档注释和文件级注释头。稍后分配给 cloud agent 的议题将使用这些指令。

编辑前，先创建分支（cloud agent 会从议题目标分支读取指令，但仍应规范地提交更改）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

之前介绍过，`.github/copilot-instructions.md` 用于提供项目级信息。现在将编码规范记录下来，以改善 Copilot 的代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，位置大约在第 27 行。当前部分记录了项目编码规范，但没有代码文档要求，这也是生成的辅助函数没有文档注释的原因。
3. 在现有规范下方添加以下 Markdown，要求 Copilot 添加文件注释头和 TSDoc 注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 指令文件既可以放在存储库级别（`.github/copilot-instructions.md`），也可以使用 `*.instructions.md` 针对特定语言、文件类型或任务提供说明。存储库级文件适合放置文档注释规则等项目级规范。

## 提交并合并指令更新

Cloud agent 会从议题目标分支读取指令。下一课将把议题分配给 Copilot，因此指令更改必须先合入 `main`，cloud agent 才能读取。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。下一课将议题分配给 Copilot 时，cloud agent 会读取这些指令。

> [!TIP]
> 如果希望直接在 `main` 上完成本练习，可以跳过分支步骤并直接提交到 `main`。本练习创建分支是为了模拟真实项目中的开发流程。

## 总结与后续步骤

你已经了解 Copilot 如何读取项目中的指令文件，并向 `.github/copilot-instructions.md` 添加了新的存储库级规范。稍后的练习中，可以看到这些规范如何影响 cloud agent 创建的拉取请求。

接下来将[第一个议题分配给 Copilot cloud agent][next-lesson]。

## 资源

- [GitHub Copilot 的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
