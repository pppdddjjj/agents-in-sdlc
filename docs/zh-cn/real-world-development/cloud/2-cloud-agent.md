---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债务问题，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云智能体可以自主执行更新代码、添加功能等任务。完成后，它会创建草稿 PR，供开发人员审查。这样可以将繁琐任务交给智能体处理，加快开发流程，让开发人员专注于更重要的工作。

本课将探索 Copilot 云智能体的以下用法：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 了解明确界定议题范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初承包网站开发工作的团队没有留下完善的文档，事实上，你会发现项目完全缺少文档。团队希望首先为应用程序中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队也准备改善游戏发现体验。他们希望在每个游戏的详情页面上显示相关游戏，也就是属于相同类别的其他游戏，方便用户继续浏览。团队目前不需要完善的实现，只需要一个可用于验收测试用户体验的初步版本。这项工作目前受阻，不过还有其他优先级更高的议题。

这些任务很容易被搁置，因此很适合交给 Copilot 云智能体处理。它可以异步工作，让开发人员继续处理其他任务；之后再回来审查 Copilot 的成果，确认是否符合预期。

## 认识 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像开发人员一样在后台执行任务。你可以通过多种方式启动任务，例如[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求来跟踪进度、设置工作环境，并开始处理任务。你可以在 Copilot 会话进行期间或完成后查看详情。解决方案准备好供你审查时，Copilot 会在拉取请求中提及你。

## 明确界定说明范围的重要性

GitHub Copilot 并非魔法——它不能代替思考。即使看似简单的操作，深入分析后也会发现其中的复杂性，因此要留意如何为 Copilot 云智能体界定任务范围，详见[云智能体最佳实践][cloud-agent-best-practices]。可以把它当作 AI 结对程序员：分阶段工作、学习、试验并根据结果调整。加入生成式 AI 并不会改变软件开发的基本原则。

## 此存储库中的自定义说明

前面的练习介绍了自定义说明及其对 Copilot 的引导作用。如果已完成自定义说明练习，就会看到 `.github/copilot-instructions.md` 的实际效果；如果还没完成，现在可以快速查看。将任务分配给 Copilot 云智能体前，先只读查看存储库中已有的说明文件，以便稍后观察它们产生的影响。

在 GitHub 网页界面中打开存储库的以下文件；如果已有运行中的 codespace，也可以在那里查看：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 规范和 TSDoc 文档注释的要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo` frontmatter，它将说明限定为 `**/*.test.ts` 文件。

下一部分会将 `Code lacks documentation` 议题分配给云智能体。观察生成的 PR 是否包含 TSDoc 文档注释、TypeScript 规范和文件头注释；这些内容来自说明文件。后续练习审查 PR 时还会再次介绍。

## 设置 Copilot 云智能体的开发环境

无论由谁编写代码，通常都需要特定环境和一些设置脚本，确保开发环境处于良好状态。将任务分配给 Copilot 时也是如此，因为它会以类似软件工程师的方式执行任务。

云智能体使用 [GitHub Actions][github-actions] 执行工作。你可以创建[专用设置工作流][setup-workflow]，在 `.github/workflows/copilot-setup-steps.yml` 中进行配置，让 Copilot 开始工作前先运行工作流。这可以为它准备所需的开发工具和依赖项。练习所需的环境已预先配置，以确保流程顺利并方便学习。该配置会准备 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及已迁移并填充数据的 SQLite 数据库（供单个 Astro 应用使用）：

```yaml
name: "Copilot Setup Steps"

# 可在存储库的 "Actions" 选项卡中测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 仅为这些步骤设置所需的最低权限。Copilot 将使用自己的令牌执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），则需要 `contents: read` 权限。如果未在设置步骤中克隆存储库，Copilot 会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

这看起来和其他 GitHub 工作流文件类似，但有几个要点：

- 其中只有一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- 注意 `workflow_dispatch` 触发器。它可以让你在存储库的 **Actions** 选项卡中手动运行工作流，便于确认工作流能成功运行，而不必等待 Copilot 启动它。

## 添加文档

大家都知道文档很重要，但多数项目的信息要么已过时，要么完全缺失。这类技术债务经常无人处理，会拖慢工作效率，也会让代码库更难维护或让新开发人员更难上手。Copilot 擅长编写文档，因此很适合将这项任务交给 Copilot 云智能体。它会在后台生成所需文档，你将在后续练习中回来审查结果。

1. 在新的浏览器选项卡中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建新议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开刚创建的拉取请求 (PR)，其标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中没有出现新的 PR，请等待一两分钟，然后刷新浏览器窗口。
12. 几分钟后，Copilot 应会创建待办事项列表。

> [!NOTE]
> Copilot 可能需要几分钟才会在 PR 中显示待办事项列表。它需要先创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方法。

13. 查看待办事项列表和即将执行的任务。
14. 向下滚动 PR 时间线，应该会看到 Copilot 已开始处理议题的提示。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新页面才能看到更新后的状态。

16. 浏览实时会话，了解 Copilot 如何解决问题，包括探索代码和理解当前状态、暂停下来思考并决定合适的计划，以及编写代码。

这可能需要几分钟。Copilot 云智能体的主要优势之一是能够异步执行任务，让我们腾出时间处理其他工作。接下来会利用这一点：先给云智能体分配另一个任务，然后转而编写代码，为应用添加功能。

## 为游戏详情页面添加相关游戏部分

如前所述，GitHub Copilot 云智能体的一大优势是可以拆分工作，你可以专注于一部分任务，同时让它处理另一部分。即使为设计团队添加相关游戏部分不会花太多时间，这些时间也可以用于其他任务。现在将此工作分配给 Copilot 云智能体。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久后，议题的第一条评论中会出现一组 👀，表示 Copilot 已开始处理任务。

![Copilot 使用眼睛表情符号表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理第二项请求！Copilot 云智能体的工作方式类似软件工程师，因此你不需要一直监控它，可以等它完成后再审查结果。现在继续了解自定义智能体。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]。可以将议题分配给云智能体，让它异步处理任务。你可以借助 Copilot 处理技术债务、创建新功能，或协助将代码从一种框架迁移到另一种框架。

你探索了以下内容：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 了解明确界定议题范围的重要性。
- 将议题分配给 Copilot。

Copilot 云智能体正在后台工作，现在可以转而创建和使用自定义智能体。[Copilot 云智能体也可以使用 MCP 服务器][cloud-agent-mcp]，并且可以读取自定义说明；前面的模块已经介绍过这些内容。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
