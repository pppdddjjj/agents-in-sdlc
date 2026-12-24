---
title: "演習 2 - GitHub Copilot クラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩まされていない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能要望などがあります。GitHub Copilot のクラウドエージェントは、コードの更新や機能追加などを自律的に行います。作業を終えると、人間の開発者がレビューできるドラフト PR を作成します。面倒なタスクを任せて開発を加速し、開発者がより大きな課題に集中できるようにします。

Copilot クラウドエージェントを使って、次のことを確認します。

- コード生成環境をカスタマイズする。
- 操作が安全に行われるようにする。
- 範囲を明確に定めた Issue の重要性。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には解決したい技術的負債があります。最初のサイトを作成した委託先がドキュメントを残さず、コードの説明がまったくありません。最初の課題として、アプリケーションのすべてのエクスポート関数に TSDoc ドキュメントコメントを追加します。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリの他のタイトルを「関連ゲーム」として表示し、閲覧を続けられるようにします。現時点では完成度の高い実装より、UX の受け入れテストに使えるものを求めています。この作業はブロッカーですが、優先度がより高い Issue もあります。

どちらも優先順位が下がりやすいタスクです。Copilot クラウドエージェントに割り当てれば、開発者が別の作業に取り組んでいる間に非同期で進められ、後から Copilot の作業をレビューできます。

## GitHub Copilot クラウドエージェントとは

[GitHub Copilot クラウドエージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)は、人間の開発者と同様にバックグラウンドでタスクを実行できます。たとえば [GitHub Issue を Copilot に割り当てる][assign-issue]ことで作業を依頼できます。割り当て後、Copilot は進行状況を追跡するドラフトプルリクエストを作成し、環境をセットアップしてタスクを開始します。作業中でも完了後でもセッションを確認できます。提案内容のレビュー準備ができると、プルリクエストであなたに通知します。

## 範囲を明確に定めた指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。簡単そうに見える操作にも、詳しく調べると複雑さがあります。[Copilot クラウドエージェントに依頼するタスクの範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペアプログラマーとして扱い、段階的に進め、学び、試し、必要に応じて調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と Copilot への影響を確認しました。カスタム指示の演習をすでに行っていれば、`.github/copilot-instructions.md` を実際に確認しています。まだの場合は、今のうちに内容を見ておきましょう。Copilot クラウドエージェントに作業を割り当てる前に、このリポジトリの指示ファイルを読み取り専用で確認しておくと、後でその影響を見つけやすくなります。

リポジトリの GitHub Web UI、または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクションを確認します。特に TypeScript の規約と TSDoc ドキュメントコメントに関する要件に注目してください。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` フロントマターが `**/*.test.ts` ファイルに指示を適用することを確認します。

次のセクションで **Code lacks documentation** Issue をクラウドエージェントに割り当てるとき、プルリクエストに TSDoc、TypeScript の規約、コメントヘッダーが反映されているか確認してください。後の演習で PR をレビューするときに、改めて説明します。

## Copilot クラウドエージェントの開発環境を準備する

コードの作成では、通常、適切な状態を保つために特定の環境とセットアップスクリプトが必要です。ソフトウェアエンジニアのように作業する Copilot にタスクを割り当てる場合も同様です。

クラウドエージェントは、作業環境として [GitHub Actions][github-actions] を使います。作業を始める前に実行する[セットアップワークフロー][setup-workflow]を `.github/workflows/copilot-setup-steps.yml` に作成すると、必要な開発ツールや依存関係を利用できるようになります。ラボの流れを簡単にし、学習機会を提供するため、この設定はあらかじめ用意されています。単一の Astro アプリ向けに、Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、マイグレーションとシードが済んだ SQLite データベースを利用できるようにします。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 手順に必要な最小限の権限を設定します。Copilot は操作に独自のトークンを使用します。
    permissions:
      # 依存関係のインストールなど、セットアップ手順の一部としてリポジトリをクローンする場合は、`contents: read` 権限が必要です。セットアップ手順でクローンしない場合は、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js（アプリ全体は Astro + Drizzle/libSQL です）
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

      # ビルドとテスト用のデータを用意するため、ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローファイルと同じ形式ですが、次の点に注目してください。

- `copilot-setup-steps` という単一のジョブがあります。このジョブは、Copilot が PR の作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーがあり、リポジトリの **Actions** タブからワークフローを手動実行できます。Copilot の実行を待たずに、正常に動くかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、情報が古いか、まったく不足しているプロジェクトは少なくありません。こうした技術的負債は放置されがちで、生産性を下げ、コードベースの保守や新しいメンバーの受け入れを難しくします。Copilot はドキュメント作成が得意なので、この Issue を Copilot クラウドエージェントに割り当てましょう。必要なドキュメントをバックグラウンドで生成します。後の演習で結果をレビューします。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選びます。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択して Issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次を入力します。

    ```plaintext
    組織では、役立つ場合に関数やメソッドへ TSDoc ドキュメントコメントを含めることが求められています。しかし、最近の更新ではこの標準が守られていません。動作を明確にするドキュメントコメントが含まれるよう、既存のコードを更新してください。
    ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選び、割り当てダイアログを開きます。

  ![Issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく生成された PR を開きます。タイトルは `[WIP]: Code lacks documentation` のような内容です。一覧に表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が ToDo リストを作成します。

> [!NOTE]
> Copilot の ToDo リストが PR に表示されるまで数分かかることがあります。Copilot は環境を作成し（先ほどのワークフローを実行）、プロジェクトを分析して、問題への最適な取り組み方を判断しています。

13. リストを確認し、Copilot が実行するタスクを読みます。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue の作業を始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot のセッションビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するには、ブラウザーを更新する必要がある場合があります。

16. 実行中のセッションをスクロールして、Copilot が問題に取り組む様子を確認します。コードを調べて状態を理解し、適切な計画を考え、コードを作成する手順が含まれます。

完了まで数分かかることがあります。Copilot クラウドエージェントの主な目的は、非同期にタスクを実行し、自分が別の作業に取り組めるようにすることです。この機能を活用し、別のタスクをクラウドエージェントに割り当てた後、アプリケーションの機能を追加する作業に移ります。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot クラウドエージェントの利点のひとつは、作業を分けられることです。デザインチーム向けに関連ゲーム機能を追加するのに時間がかからないとしても、その時間を別の作業に使える場合があります。タスクを Copilot クラウドエージェントに割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選びます。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択して、空のテンプレートを使います。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次を入力します。

    ```markdown
    ゲームの詳細ページに関連ゲームを表示し、ユーザーがさらにゲームを見つけられるようにしたいと考えています。デザインチームは UX を検討し、受け入れテストを行う予定です。要件は次のとおりです。

   - `src/lib/` にデータアクセスヘルパーを追加し、指定したゲームを除く同じカテゴリの他のゲームを返す。
   - ゲーム詳細ページにヘルパーを使う "Related games" セクションを表示する。
   - 関連ゲームがない場合を処理する。
   - 新しいヘルパーの単体テストを作成する。
   - PR を作成する前に、すべてのテストが成功することを確認する。
    ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選び、割り当てダイアログを開きます。

  ![Issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Copilot が作業を始めたことを示す 👀 が Issue の最初のコメントに表示されます。

![Copilot が Issue に取り組んでいることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目の依頼にも取り組んでいます。クラウドエージェントはソフトウェアエンジニアと同じように作業するため、常に監視する必要はありません。完了後にレビューします。次はカスタムエージェントの作成と使用を確認しましょう。

## まとめと次のステップ

このレッスンでは [GitHub Copilot クラウドエージェント][copilot-agents]を確認しました。Issue を Copilot に割り当て、非同期で作業を実行できます。技術的負債の解消、新機能の作成、別のフレームワークからのコード移行などを依頼できます。

このレッスンでは次のことを確認しました。

- コード生成環境をカスタマイズする。
- 操作が安全に行われるようにする。
- 範囲を明確に定めた Issue の重要性。
- Issue を Copilot に割り当てる。

クラウドエージェントがバックグラウンドで作業している間に、カスタムエージェントの作成と使用に進みます。[Copilot クラウドエージェントは MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム指示も利用できます。

## リソース

- [Copilot クラウドエージェントについて][copilot-agents]
- [GitHub Issues を Copilot に割り当てる][assign-issue]
- [Copilot クラウドエージェントのセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
