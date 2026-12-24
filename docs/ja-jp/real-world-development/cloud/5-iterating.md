---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善や機能追加を目的に、GitHub Copilot と複数のタスクに取り組みました。コードにドキュメントを追加し、デザインチームが反復改善できる関連ゲーム機能を作成し、ハイコントラストとライトモードを切り替えるアクセシビリティ機能を実装するよう依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを送って作業を改善しましょう。

### シナリオ

生成 AI を利用しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスを進める必要があります。チームメンバーによるレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した内容を確認しましょう。

## セキュリティと GitHub Copilot クラウドエージェント

Copilot クラウドエージェントは監視なしで非同期にタスクを実行するため、安全性を保つための制約があります。

- Copilot はリポジトリへの読み取りアクセス権を持ち、コードを変更するブランチへの書き込みアクセス権のみを持ちます。
- クラウドエージェントは GitHub Actions 内で実行され、作業用の一時的な環境を作成します。
- GitHub Actions ワークフローの実行には、人間による承認が必要です。
- MCP サーバーを含む[外部リソースへのアクセスは、既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

GitHub Copilot クラウドエージェントが作成した最初のプルリクエスト (PR)、つまりコードへのドキュメント追加を確認します。GitHub.com の標準 PR インターフェイスを使います。

> [!NOTE]
> PR を確認する際に、GitHub Copilot がファイアウォールでブロックされているという警告が表示される場合があります。MCP サーバーなどの外部リソースへのアクセスは既定で制限されているため、これは**想定された動作**です。必要であれば、Copilot クラウドエージェントの[ファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. GitHub.com でリポジトリを開きます。
2. **Pull Requests** を選択して PR の一覧を開きます。
3. **Add missing documentation** など、同様のタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。その場合は作業が完了するまで待ちます。数分かかることもあるため、休憩したり、これまでに学んだことを振り返ったりしてください。

4. PR の準備ができたら **Files changed** タブを選び、変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しい TSDoc ドキュメントコメントなど、更新されたコードを確認します。具体的な変更内容は異なります。

   変更を確認するときは、演習 2 の最初に確認したカスタム指示ファイルから反映された TSDoc、TypeScript の規約、コメントヘッダーに注目してください。
6. 更新をレビューし問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローが承認待ちになっていることを示す表示を探します。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)
9. PR のチェックセクションでワークフローがキューに登録されたことを確認します。問題がなければ、単一の Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

プルリクエストでは、Copilot にコメントでフィードバックできます。チームメンバーと同様に PR のコメントやコード内の行コメントで Copilot にメンションすると、Copilot はコメントを認識し、対応する新しいセッションを開始します。結果は確率的に変わるため、定型のプロンプトはありません。次のような修正を依頼できます。

- 各コードファイルの先頭に、内容を簡潔に説明するコメントヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc ドキュメントコメントを追加する。
- Astro アプリの構成を説明する README を作成する。

1. 上記の例などを使い、生成されたドキュメントへの変更を依頼するコメントを追加します。他のユーザーと同じように **@copilot** をメンションしてください。
2. **View Session** を選び、Copilot が作業する様子を確認します。Copilot は変更用に新しいセッションを開始します。
3. **Back to pull request** を選ぶと PR に戻れます。

    ![プルリクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot の変更が完了すると、PR に新しいコミットが表示されます。
5. **Files changed** タブを選び、変更を確認します。

納得できるまで反復を続けてください。完了したら、PR をドラフトからレビュー可能な状態に変更して `main` ブランチにマージできます。

![レビュー可能な状態に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲームの詳細ページに関連ゲームを表示する Issue を解決するため、Copilot が生成した PR を確認します。

1. GitHub.com でリポジトリを開きます。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** など、同様のタイトルが付いた PR を選択します。
4. **Files changed** タブを選び、生成されたコードをレビューします。
5. 更新をレビューし問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. ワークフローが承認待ちになっていることを示す表示を探します。
7. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)
8. PR のチェックセクションでワークフローがキューに登録されたことを確認します。問題がなければ、単一の Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動でテストできます。Codespace に移動してターミナルを開き、Copilot が作成したブランチ名（例: **copilot/fix-8**）に `<branch-name>` を置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。クラウドエージェントへの新しいコメントで、表示する関連ゲームの数やコメントヘッダー、TSDoc などを変更するよう依頼できます。カスタム指示を更新する前に割り当てたタスクなので、コメントヘッダーと TSDoc を求めてもよいでしょう。Copilot は **Conversation** タブのコメントを認識し、新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティカスタムエージェントを使って実装した機能をレビューします。この PR には、演習 3 で依頼したハイコントラストモードと、演習 4 のミッションコントロールから依頼したライトモードの両方が含まれているはずです。

1. GitHub.com でリポジトリを開きます。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** など、同様のタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。その場合は完了するまで数分待ちます。

4. **Files changed** タブを選び、生成されたコードをレビューします。
5. 次の点に注意して実装を確認します。
   - モード切り替え用の UI コンポーネント
   - ユーザーの設定を保持するためのローカルストレージの利用
   - ハイコントラストモードとライトモードの CSS またはスタイルの変更
   - アクセシビリティ属性（ARIA ラベル、キーボード操作など）
   - モード切り替えを管理する JavaScript/TypeScript コード
6. 更新をレビューし問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローが承認待ちになっていることを示す表示を探します。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)
9. PR のチェックセクションでワークフローがキューに登録されたことを確認します。問題がなければ、単一の Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。
10. **任意:** Codespace でこのブランチに切り替えてアクセシビリティ機能を手動でテストできます。ターミナルを開き、Copilot が作成したブランチ名に `<branch-name>` を置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    その後、アプリケーションを起動し、ブラウザーでハイコントラストモードとライトモードの切り替えをテストします。ページを再読み込みしても設定が保持されることを確認します。

アクセシビリティカスタムエージェントが、アクセシビリティのベストプラクティスに沿うよう Copilot を導いたことを確認してください。懸念や改善点があれば、前の PR と同様に **@copilot** をコメントでメンションして修正を依頼できます。

## 任意の演習 — 委任を続ける

バックログの実際の項目をエージェントに任せ、自分は別の作業に取り組めるとき、クラウドエージェントの効果を発揮できます。いくつか Issue を作成して Copilot に割り当ててみましょう。次のようなタスクがあります。

- ゲームの詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。各レッスンで、次のことを行いました。

- **このリポジトリに用意されたカスタム指示ファイルを確認**し、その内容が後のクラウドエージェントの出力にどう反映されるかを確認しました。
- **GitHub Issues を Copilot クラウドエージェントに割り当て**、環境のセットアップ、計画、非同期の実行を確認しました。
- アクセシビリティ用の**カスタムエージェントを作成して使い**、ハイコントラストとライトモードの切り替えを追加しました。
- **Copilot エージェントページをミッションコントロールとして使い**、アクセシビリティセッションを監視して調整しました。
- クラウドエージェントのプルリクエストをレビューして反復し、**@copilot** に変更を依頼し、ワークフローを承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。他のハーネスでは、ここで学んだ内容を補完する内容を扱います。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から直接 Copilot Chat の Agent モードと MCP 連携を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan、Autopilot、エージェントスキル、QA カスタムエージェント、Playwright MCP、Agent Merge、任意の `/delegate` によるクラウドエージェント連携を使い、ターミナルからレビュー済みの変更を2つリリースします。

自分のリポジトリでは、次の内容を試してください。

- リファクタリングやテストカバレッジの Issue をクラウドエージェントに割り当てる。
- 別の分野向けのカスタムエージェントを作成する。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issues を Copilot に割り当てる][assign-issue]
- [Copilot クラウドエージェントのセットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot クラウドエージェントのファイアウォールを設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
