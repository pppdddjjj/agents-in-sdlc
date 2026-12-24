---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent モード →][next-lesson]

生成 AI を利用する際は、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot が背景情報を知る必要がある場合は、そのコンテキストを参照できるようにします。コード生成の指針を伝える主な方法が[指示ファイル][instruction-files]です。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス別の指示ファイルを使い、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に渡る仕組みを確認します。
- 現在の指示を使って、フィルタリング用データスライスの最初の部分（発行元ヘルパー）を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。
- 同じプロンプトを再実行し、生成コードに新しい標準が反映される様子を確認します。
- 次の演習で Copilot が更新されたガイダンスを使えるよう、指示の変更とフィルタリングの基礎を `main` にコミットします。

> [!CAUTION]
> 生成コードは、設定した標準から外れる場合があります。Copilot の動作は確率的です。この演習の目的は、指示を更新した後の動作の「傾向」を確認することであり、出力が文字単位で一致することではありません。

## 指示ファイル

### シナリオ

Tailspin Toys には開発手法に関するガイドラインと要件があります。たとえば次のとおりです。

- データレイヤーには必ず単体テストを用意します。
- UI はダークモードで、現代的な見た目にします。
- TSDoc のドキュメントコメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

指示ファイルを使い、Copilot がこれらの慣行に沿ってタスクを実行できるようにします。

### カスタム指示

カスタム指示を使うと、Copilot がコーディングスタイルや要件を理解するためのコンテキストや好みを与えられます。コーディング規約、ライブラリ、記述したいコメントの種類などを指定して、より適切な提案やコードスニペットを得ることができます。リポジトリ全体、または特定のファイル種別やタスクを対象に指示を作成できます。

指示ファイルには次の2種類があります。

- `.github/copilot-instructions.md`: リポジトリのすべてのリクエストで Copilot に送られる指示ファイルです。Copilot との多くのやりとりに関係するプロジェクト全体の情報を記載します。技術スタック、開発中の内容、ベストプラクティス、全体に適用するガイダンスなどが該当します。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイル種別向けの指示を作成できます。TypeScript や Astro などの言語、UI コンポーネントの作成、新しい単体テストの作成などを対象にできます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot クラウドエージェントは、リポジトリレベルの指示と、`applyTo` フロントマターを持つ `*.instructions.md` ファイルの両方をコード生成時に使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、[他の標準形式の指示ファイル][custom-instructions-support]もサポートしています。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルを作成する方法を詳しく説明することは、このワークショップの範囲外です。サンプルプロジェクトの例から、一般的なアプローチを確認できます。

- `copilot-instructions.md` には、構築中の内容、プロジェクト構成、全体に適用するコーディング標準など、プロジェクトレベルのガイダンスを記載します。
- `*.instructions.md` には、ファイル種別（単体テスト、Astro コンポーネント、データレイヤーなど）や特定のタスクに関する指示を記載します。
- 自然な言葉で明確に記述し、コードをどのように書くべきか、またどのように書くべきでないか、例を示します。

指示ファイルの作り方はひとつではありません。AI の使い方と同様に、試しながらプロジェクトに合った方法を見つけましょう。

> [!TIP]
> GitHub Copilot を利用するプロジェクトには、充実した指示ファイルを用意してください。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot に指示ファイルを生成してもらうこともできます。VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` など、環境によって方法が異なります。該当するレッスンで手順を説明します。
>
> テンプレートや出発点を探す場合は、指示ファイル、カスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに用意されている指示ファイルを確認します。主要な `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には **GitHub Actions Workflows** の指針があります。これらは Copilot とのすべてのやりとりに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro ファイル、Drizzle データレイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、リポジトリのルートからの相対 glob を指定します。ここでは、`**/*.test.ts` に一致するファイルなど、TypeScript のテストファイルに適用されます。
5. このプロジェクトの単体テスト作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾を確認します。`unit-tests.instructions.md` などの指示ファイルや、既存のプロジェクトファイルへのリンクがあります。大きな指示を再利用できる小さなファイルに分け、Copilot に例を示せます（パスはリポジトリのルートではなく指示ファイルからの相対です）。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションではプロジェクトのコーディング標準を説明していますが、コード内のドキュメントはまだ必須ではありません。次の手順で TSDoc とファイル先頭コメントのルールを追加します。

## 変更用ブランチを作成する

ベストプラクティスに従い、変更用ブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は手順で説明します。

カスタム指示の効果を確認するため、まず現在の指示ファイルのままでプロンプトを送信します。後で指示を更新し、同じプロンプトを再送信して違いを見ます。

1. 前の演習で開いたエディタータブを閉じ、Copilot に必要なコンテキストだけを残します。
2. `src/lib/publishers.ts` を開き、ヘルパーを置く場所を Copilot に伝えます。
3. Chat ビューのエージェント一覧から **Agent** を選び、ファイル変更を適用できるようにします。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   `src/lib/publishers.ts` を作成または更新し、すべての発行元について名前と ID の一覧を返すデータアクセスヘルパーを追加してください。ファイルの変更を適用してください。
   ```

5. Copilot はプロジェクトを確認し、ヘルパーファイルとテストなどのコードを変更します。
6. 提案されたヘルパーが、最初の引数に `db` クライアントを受け取り、発行元の型付き配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約に基づいています。
7. 提案されたコードに TSDoc ドキュメントコメントとファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもドキュメントコメントを追加する可能性があります。その場合も問題ありません。指示を更新した後に一貫性が改善されることが、この演習の目的です。

## リポジトリ全体の標準を追加する

`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を提供します。コード提案の改善に役立つよう、リポジトリのコーディング標準を記載しましょう。

1. `.github/copilot-instructions.md` を開きます。
2. 27行目付近にある **Code formatting requirements** セクションを探します。既存のコーディング標準は記載されていますが、コード内ドキュメントのルールはありません。そのため生成されたヘルパーにはドキュメントコメントがありませんでした。
3. 既存の標準の直後に、ファイルコメントヘッダーと TSDoc を追加する次の Markdown 行を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで説明したように、指示ファイルは `.github/copilot-instructions.md` のようにリポジトリ全体を対象にすることも、特定の言語、ファイル種別、タスクを対象とする `*.instructions.md` にすることもできます。今回追加したドキュメントコメントのルールなど、プロジェクト全体の標準はリポジトリレベルのファイルに記載します。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択してバッファーをクリアします。
2. `src/lib/publishers.ts` を再度開き、Copilot が対象ファイルに集中できるようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   `src/lib/publishers.ts` を作成または更新し、すべての発行元について名前と ID の一覧を返すデータアクセスヘルパーを追加してください。ファイルの変更を適用してください。
   ```

4. 提案されたファイルが、次のようなコメントブロックから始まることを確認します。

   ```typescript
   /**
    * Tailspin Toys クラウドファンディングプラットフォームの発行元データアクセスヘルパーです。
    * データベースから発行元情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが含まれていることを確認します。

   ```typescript
   /**
    * すべての発行元について ID と名前の一覧を返します。
    *
    * @param db - Drizzle データベースクライアントです。
    * @returns 発行元オブジェクトの配列を解決する Promise です。
    */
   ```

新しい標準に従うよう Copilot を導き、次の演習で使う実際のコードに適用しました。

## 指示とブランチをコミットしてプッシュする

指示ファイルもリポジトリの他のファイルと同じようにソース管理します。変更をコミットしてブランチをプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）を押して、新しいターミナルを開きます。
2. ターミナルで次を実行し、指示とヘルパーの変更があることを確認します。

   ```bash
   git status
   ```

3. ターミナルで指示の変更と Copilot がヘルパーの基礎に加えたファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の関連変更（テストなど）が表示された場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログのドキュメント標準 Issue に関連付けてプルリクエストを作成します。手動で行う代わりに、プロジェクトに接続済みの GitHub ツールを使って Copilot に依頼できます。Issue を検索し、Issue を解決する PR を作成してからマージするよう促します。

> [!NOTE]
> この演習では、Copilot が初めてあなたに代わって GitHub を操作します。プロジェクトのテンプレートでは GitHub のツールがワークスペースに接続済みなので、セットアップは不要です。Copilot が初めてツールを使うときに、VS Code で GitHub へのサインインを求められる場合があります。画面の指示に従ってください。後の演習でこの接続の仕組み (Model Context Protocol) を学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）を押して Copilot Chat ビューを開き、エージェント選択から **Agent** を選びます。
3. 指示ファイルを更新する Issue を探し、現在のブランチから PR を作成して、指示の更新と発行元ヘルパーの基礎の両方を説明するよう Copilot に依頼します。

   ```
   指示ファイルの更新に関する Issue を探してください。現在のブランチから新しい PR を作成し、その Issue をクローズすることを明記してください。また、今後のフィルタリング作業に向けて発行元ヘルパーの基礎も追加したことを含めてください。
   ```

4. Copilot が Issue を探して PR を作成します。
5. Copilot が GitHub 操作の許可を求めたら、コマンドを確認して必要に応じて **Allow** を選びます。
6. PR が作成されたら、次のプロンプトでマージし、ブランチを `main` に戻すよう依頼します。

   ```
   PR を main にマージしてください。その後、ローカルで main に戻り、最新のコードを pull して最新状態にしてください。
   ```

7. Copilot が GitHub 操作やシェルコマンドの許可を求めたら、コマンドを確認して必要に応じて許可します。

GitHub Copilot のサポートを受けてプルリクエストを作成し、マージできました。

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを得る方法を確認し、VS Code の Copilot Chat で次のことを行いました。

- 既存の指示に基づくコード生成プロンプトを送り、Copilot の生成結果を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。
- 同じプロンプトを再実行し、提案コードに新しい標準が反映されることを確認しました。
- 次の演習で利用できるよう、指示とヘルパーの基礎をコミットして `main` に反映しました。

次は [Agent モード][next-lesson]で指示を使い、コードベース全体に新機能を追加します。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
