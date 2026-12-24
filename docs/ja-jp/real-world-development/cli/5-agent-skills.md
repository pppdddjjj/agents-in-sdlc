---
title: "レッスン 5 - quality-checks スキルをカスタマイズして使う"
description: "既存の quality-checks スキルを確認し、結果のレポート形式をカスタマイズして、絞り込み機能の検証に使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くことは、単にコードを書くだけではありません。これまでは、コードが動作することを手動で検証し、指示ファイルを使ってチームの標準に従うようにしてきました。では、テストや lint、継続的インテグレーション (CI) のほかの作業はどうでしょうか。

このような作業には、**エージェントスキル**が最適です。スキルを使うと、こうした処理を適切に実行する方法を Copilot に伝えられます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` スキルを確認します。
- 結果のレポート形式をカスタマイズします。
- スキルを再読み込みして実行します。

## シナリオ

Tailspin Toys では、ユニットテスト、lint、型チェックに `quality-checks` スキルを使っています。チームは、結果を読みやすくするため、レポートを改善したいと考えています。

## 指示、スクリプト、リソース

エージェントスキルは、再利用可能なタスクの指示、実行可能なスクリプト、補助リソースをまとめたもので、エージェントが必要に応じて読み込みます。基本的には、スキル名のフォルダーと、その中の `SKILL.md` で構成されます。Markdown ファイルには、スキルの内容を定義する `name` と `description` を含む frontmatter、スキルの概要、呼び出すタイミングのガイダンスが含まれます。フォルダーには、呼び出されたスキルが使用するスクリプトやその他のリソースを含むサブフォルダーを追加できます。

> [!NOTE]
> 追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` スキルは、プロジェクトにある既存のコマンドを使うため、`SKILL.md` だけで構成されています。

スキルはプロジェクトの `.github/skills` フォルダーに配置して、チームで共有および再利用できるリポジトリの資産にできます。また、ユーザーのスキルフォルダー `~/.copilot/skills` に配置することもできます。

## スキルを確認する

Tailspin Toys チームがユニットテスト、lint、型チェックの実行用に作成した `quality-checks` スキルを確認しましょう。

1. Codespace に戻ります。Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭にある `name` と `description` を読みます。`description` は、Copilot がスキルを呼び出すタイミングを判断するのに役立ちます。
3. 指示を読み、テストと lint の手順をどのように案内しているか確認します。
4. スキルに **Results output formatting** セクションがまだないことを確認します。

## 変更前にスキルを実行する

スキルは Copilot CLI から直接呼び出すことも、自然言語を使って呼び出すこともできます。3種類のチェックを実行するよう Copilot に依頼しましょう。

1. Interactive mode の絞り込み機能の会話に戻ります。
2. 次のプロンプトを使います。

   ```plaintext
   quality-checks スキルを実行して、ユニットテスト、lint、型チェックを行ってください。
   ```

3. 最後に出力されるレポートを確認します。

## レポートをカスタマイズする

実行した内容、その成功または失敗、ツールが実際に報告した内容が分かる、より良いレポートにしましょう。スキルを更新してその形式でレポートを作成させます。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## 結果の出力形式

   完了したら、実行した各コマンドと、その成功、失敗、またはブロックされたかどうかを報告します。テスト件数、所要時間、エラー、警告、その他の指標は、ツールが報告した場合に限り含めます。失敗やブロックがあった場合は、次に行う対応を示します。スキップされたチェックや未完了のチェックを、成功したと表現してはいけません。
   ```

3. ファイルは自動的に保存されます。

## 更新したスキルを実行する

変更を加えたので、スキルの動作を確認しましょう。Copilot CLI は、会話を再起動せずに編集したスキルを再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 先ほどとまったく同じプロンプトを使います。

   ```plaintext
   quality-checks スキルを実行して、ユニットテスト、lint、型チェックを行ってください。
   ```

3. 最後に出力されるレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存のエージェントスキルをカスタマイズして使いました。このレッスンでは、次のことを行いました。

- ユニットテスト、lint、型チェック用の `quality-checks` スキルを確認しました。
- 結果のレポート形式をカスタマイズしました。
- スキルを再読み込みして実行しました。

この変更は、絞り込み機能の feature PR に含めます。次は、[Playwright MCP サーバーを使って][next-lesson] Copilot がサイトを直接操作できるようにします。

## スキルの例

次のコミュニティ例は参考資料であり、追加のタスクではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューションのワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図と同梱のエクスポートスクリプト: `drawio`][drawio-example]
- [ブラウザーテスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
