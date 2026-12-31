---
title: "第 9 课 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选云委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

像其他 CLI 工具一样，GitHub Copilot CLI 也提供许多用于交互的斜杠命令。这些命令提供高级功能、后台信息和其他配置选项。你已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令。接下来了解其他一些实用命令。

本课将：

- 使用 `/context` 和 `/compact` 了解 Copilot 如何管理对话上下文。
- 使用 `/model` 查看可用模型。
- 了解 `/share` 如何导出或共享会话。
- 了解用于并行工作、工作树和委派到云智能体的可选命令。

## 场景

CLI 核心工作流已经完成。现在了解其他一些功能：管理上下文、切换模型、共享会话，以及可选地将任务委派给 [Copilot 云智能体][about-cloud-agent]。

## 探索 Copilot CLI 上下文

处理大型或复杂任务时，可能会接近模型的最大上下文窗口。Copilot CLI 会在必要时自动压缩对话；也可以使用斜杠命令查看或手动压缩上下文。

1. 返回 Codespace。如果 Copilot CLI 尚未打开，请在存储库根目录启动它。
2. 输入：

   ```plaintext
   /context
   ```

3. 查看模型、当前令牌使用量，以及系统指令、工具、消息和剩余空间分别占用的上下文。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context` 并比较结果。如果当前对话较短，变化可能不明显。

> [!NOTE]
> Copilot CLI 会在上下文窗口快满时自动压缩上下文。需要自行决定压缩时机时，可使用 `/compact`。切换到无关任务并需要全新对话时，可使用 `/clear` 或 `/new`。

## 选择模型

不同模型各有所长，开发者的偏好也各不相同。Copilot CLI 可以列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 查看可用模型和使用信息。
3. 保留当前模型、选择其他模型，或按 <kbd>Esc</kbd> 关闭列表。

## 共享会话

团队协作并分享经验，有助于提升大家使用 AI 工具的能力。`/share` 命令可以将会话导出为 Markdown 或 HTML 文件、创建可共享链接，或发布 GitHub gist。

1. 输入 `/help`，查看当前安装版本中 `/share` 的选项。
2. 如需共享会话，请选择合适的目标，例如使用 `/share file` 导出本地 Markdown 文件。
3. 发送给他人或发布前先审查导出内容。会话导出文件可能包含提示、回复和项目详细信息。

是否发布链接或 gist 由你决定。不要发布团队不打算共享的存储库或对话内容。

## 可选：扩展并行工作或委派任务

核心研讨会已经完成。Copilot CLI 还提供了处理大型任务的命令：

- `/fleet` 可将相互独立的子任务分配给子智能体并行处理。
- `/worktree` 可为单独任务创建隔离的 Git 工作树。
- `/delegate` 可将任务发送给异步工作的 Copilot 云智能体，后者可能会创建拉取请求。

这些命令是可选的，因为它们可能创建额外的工作树或远程工作。尝试前先开始一个全新且范围明确的任务，并通过常规工作流审查结果。如需深入了解异步智能体工作，请继续学习[云智能体研讨会][cloud-workshop]。

## 总结与后续步骤

通过 Copilot CLI 斜杠命令，可以进行配置、共享会话，并了解 CLI 的后台状态。本课中你：

- 使用 `/context` 和 `/compact` 了解 Copilot 如何管理对话上下文。
- 使用 `/model` 查看可用模型。
- 了解 `/share` 如何导出或共享会话。
- 了解用于并行工作、工作树和委派到云智能体的可选命令。

Copilot CLI 还有更多斜杠命令值得探索。最后，让我们[回顾所学内容][next-lesson]并了解后续学习资源。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 中的上下文管理][context-management]
- [关于 Copilot 云智能体][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
