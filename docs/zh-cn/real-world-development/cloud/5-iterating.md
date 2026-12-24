---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作成果

在本系列练习中，你让 GitHub Copilot 处理了多个任务，以改善用户体验并添加功能。你要求 Copilot 为代码添加文档、构建供设计团队迭代的相关游戏功能，以及实现包括高对比度和浅色模式切换开关在内的无障碍功能。现在来检查代码更改；必要时，可以向 Copilot 提供反馈，改进其工作成果。

### 场景

如前面多次强调，加入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要审查生成的代码，并遵循正常的 DevOps 流程。接下来，在为团队其他成员启用审查前，先审查 GitHub Copilot 为代码文档、相关游戏功能和无障碍功能所做的更改。

## 安全与 GitHub Copilot 云智能体

由于 Copilot 云智能体会异步且自主地执行任务，因此设置了一些安全限制，以确保操作安全。这些限制包括：

- Copilot 仅对存储库具有读取权限，并且**仅**能写入它用于修改代码的分支。
- 云智能体在 GitHub Actions 中运行，并会在独立的临时环境中工作。
- 运行任何 GitHub Actions 工作流前，都需要人工批准。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括对 MCP 服务器的访问。

## 审查生成的文档

先查看 GitHub Copilot 云智能体生成的第一个拉取请求 (PR)，其中包含为代码添加的文档。你将使用 GitHub.com 上的标准 PR 界面完成审查。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限地访问外部资源，包括外部 MCP 服务器。如果需要，可以[自定义或禁用 Copilot 云智能体的防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开拉取请求列表。
3. 打开标题类似于 **Add missing documentation** 的 PR，也可能是更详细的标题。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会包含 **[WIP]**。此时请等待 Copilot 完成工作。这可能需要几分钟，可以趁此休息一下，或回顾目前学到的内容。

4. PR 准备就绪后，选择 **Files changed** 选项卡并审查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新添加的 TSDoc 文档注释和其他文档。具体更改可能会有所不同。

   浏览更改时，留意 TSDoc 文档注释、TypeScript 规范和文件头注释。这些要求来自练习 2 开始时查看的自定义说明文件。

6. 审查完毕并确认没有问题后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流正在等待批准。
8. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流应出现在 PR 的检查部分并进入队列。如果一切正常，单个 Astro 应用的项目检查将通过。此过程可能需要几分钟。

## 请求 GitHub Copilot 修改

与 Copilot 协作审查 PR 并非单向过程。你可以像提及团队成员一样，在 PR 评论或代码内联评论中提及 Copilot。Copilot 会读取这些评论，并启动新的会话来处理反馈。由于生成结果并非确定，因此无法提供固定的提示文本。你可以要求 Copilot 修改以下内容：

- 在每个代码文件顶部添加简要说明文件用途的注释。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用的结构。

1. 添加评论，请求修改生成的文档，并像提及其他用户一样标记 **@copilot**。可以使用上面的一条建议，也可以提出其他希望 Copilot 在代码库文档中改进的内容。
2. 选择 **View Session**，观察 Copilot 执行修改。注意 Copilot 会启动一个新会话来进行更新。
3. 选择 **Back to pull request** 返回 PR。

    ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，PR 中会出现新的提交。
5. 选择 **Files changed** 选项卡审查更改。

你可以继续迭代，直到满意为止。确认结果后，可以将 PR 从草稿转换为准备好审查，然后合并到 main 分支。

![将 PR 转为准备好审查](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在，返回 Copilot 为解决“在游戏详情页面上显示相关游戏”议题而创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Show related games on the game details page** 的 PR，也可能是更详细的标题。
4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查完毕并确认没有问题后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有工作流正在等待批准。
7. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

8. 工作流应出现在 PR 的检查部分并进入队列。如果一切正常，单个 Astro 应用的项目检查将通过。此过程可能需要几分钟。
9. **可选：**也可以在 Codespace 中切换到此分支，手动测试相关游戏功能。打开 Codespace 终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已经构建了相关游戏功能！与之前一样，可以迭代改进云智能体的工作。例如，可以要求 Copilot 调整显示的相关游戏数量，或添加文件头注释和 TSDoc 文档注释（请记住，分配此任务时，你还没有更新自定义说明！）。和之前一样，可以在 **Conversation** 选项卡中添加评论，Copilot 会读取评论并启动新会话。

## 审查无障碍功能

最后，审查由无障碍自定义智能体实现的功能。此 PR 应同时包含练习 3 中分配的高对比度模式，以及练习 4 在控制面板中要求添加的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Add high contrast mode to website** 的 PR，也可能是更详细的标题。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会包含 **[WIP]**。请等待 Copilot 完成工作，这可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 查看实现，尤其注意：
   - 用于切换模式的 UI 组件。
   - 用于保存用户偏好的本地存储。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 审查完毕并确认没有问题后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流正在等待批准。
8. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流应出现在 PR 的检查部分并进入队列。如果一切正常，单个 Astro 应用的项目检查将通过。此过程可能需要几分钟。
10. **可选：**可以在 Codespace 中切换到此分支，手动测试无障碍功能。打开 Codespace 终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，并在浏览器中测试高对比度和浅色模式切换开关，确认功能正常且设置在页面重新加载后仍然保留。

请注意，无障碍自定义智能体如何引导 Copilot 遵循无障碍最佳实践来实现这些功能。如果发现无障碍问题或改进点，可以像处理前面几个 PR 一样，在评论中标记 **@copilot** 并请求更新。

## 可选练习：继续委派工作

云智能体适合处理待办列表中的实际任务，让你可以转而处理其他工作。继续练习这种工作方式：在存储库中创建更多议题，并将它们分配给 Copilot。可以尝试以下任务：

- 在游戏详情页面上创建支持者意向表单。
- 为游戏列表实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云智能体路径。通过这些课程，你：

- **查看了存储库中的自定义说明文件**，了解它们如何影响云智能体稍后生成的内容。
- **将议题分配给 Copilot 云智能体**，并观察它如何设置环境、制定计划并异步执行任务。
- **创建并使用自定义智能体**，添加高对比度和浅色模式切换开关以改善无障碍访问。
- **使用 Copilot agents 页面作为控制面板**，在无障碍会话进行时监控并引导智能体。
- **审查并迭代改进云智能体的拉取请求**，通过标记 `@copilot` 请求修改并批准工作流。

## 回顾和后续步骤

你已完成云智能体路径。还可以继续学习其他路径，巩固本次练习的内容：

- 🖥️ **[VS Code 路径](../../vscode/)** — 直接在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 路径](../../cli/)** — 在终端中交付两项经过审查的更改，体验 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体桥接。

也可以在自己的存储库中尝试以下后续任务：

- 将重构或测试覆盖率议题分配给云智能体。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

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
