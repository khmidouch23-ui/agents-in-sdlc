---
title: "演習 1 - カスタム指示（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使って作業する場合、コンテキストが重要です。特定の方法でタスクを完了してほしい場合や、Copilot に伝えておくべき背景がある場合は、そのコンテキストを利用可能にする必要があります。[指示ファイル][instruction-files]を使うと、Copilot に何をしてほしいかだけでなく、どのように実行してほしいかを伝えられます。

この演習では、次の作業を行います。

- リポジトリ全体のカスタム指示とパス別の指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準を Copilot に提供する方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。

> [!NOTE]
> VS Code ハーネスや CLI ハーネスとは異なり、この演習ではビフォー/アフターのプロンプトは実行しません。Copilot cloud agent は GitHub Issue 上で非同期に作業するため、リアルタイムの比較表示は困難です。後の演習で cloud agent が作成した pull request をレビューするときに、指示ファイルの影響を確認できます。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発プラクティスのガイドラインと要件があります。主な要件は次のとおりです。

- データ層には常にユニットテストが必要です。
- UI はダークモードでモダンな外観にします。
- コードには TSDoc ドキュメントコメントでドキュメントを追加します。
- 各ファイルの先頭には、ファイルの目的を説明するコメントブロックを追加します。

指示ファイルを使用することで、これらのプラクティスに沿った作業を Copilot が実行できるようになります。

## このプロジェクトのカスタム指示ファイルを確認する

リポジトリに含まれる指示ファイルを確認します。コアの `.github/copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** にあるネストされた **GitHub Actions Workflows** のガイドラインも確認します。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ層、テストなどの指示が含まれています。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、リポジトリルートからの glob で指示の適用対象を指定します。
5. プロジェクトでユニットテストを作成するための指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾の他の指示ファイルへのリンクを確認します。これにより、大きな指示セットを再利用可能な小さなファイルに分割できます。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング規約が記載されていますが、現在はコード内ドキュメントのルールをまだ要求していません。次の手順で TSDoc ドキュメントコメントとファイルヘッダーのルールを追加します。

## 新しいリポジトリ標準を追加する

この演習で編集する項目は、ドキュメントを TSDoc コメントとファイルレベルのコメントヘッダーとしてコード内に記載するプロジェクト全体のルールです。cloud agent は後で割り当てる Issue の作業時にこのルールを読み取ります。

1. Codespace のターミナルで作業ブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` を開きます。
3. 既存の標準の直下に、ファイルヘッダーと TSDoc コメントを要求する次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリレベルのファイルは、プロジェクト全体の標準に適しています。特定の言語、ファイル種別、タスク向けには `*.instructions.md` ファイルを使用します。

## 指示の更新をコミット、プッシュ、マージする

cloud agent は Issue の対象ブランチから指示ファイルを読み取ります。次の演習で Issue を Copilot に割り当てる前に、変更を `main` に反映する必要があります。

1. ファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. GitHub.com で `custom-instructions-cloud` から `main` に pull request を作成し、マージします。次の演習で割り当てる Issue の作業時に cloud agent が新しい指示を読み取ります。

> [!TIP]
> このワークショップでは `main` で直接作業することもできます。その場合はブランチを省略して `main` にコミットできます。ブランチ手順は実際のプロジェクトでの作業方法に合わせたものです。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルからコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。このワークショップで cloud agent が作成する pull request に、追加した標準が反映されます。

次に、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot カスタマイズ用の指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [より良いカスタム指示を作成するための 5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot - 指示ファイルやリソースのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
