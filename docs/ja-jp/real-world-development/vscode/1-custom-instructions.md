---
title: "演習 1 - カスタム指示（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使って作業する場合、コンテキストが重要です。[指示ファイル][instruction-files]を使うと、リポジトリ全体または特定のファイルに適用されるコーディングガイドラインを Copilot に提供できます。

この演習では、次の作業を行います。

- リポジトリのカスタム指示とパス別の指示ファイルから Copilot にコンテキストが届く仕組みを確認します。
- 現在の指示を使ってフィルター用の publishers ヘルパーを生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。
- 同じプロンプトを再実行し、新しい標準がコードに反映されることを確認します。
- 指示の更新とフィルター用の基礎を `main` にコミットします。

> [!CAUTION]
> Copilot は確率的に動作するため、生成されるコードは設定した規約と完全には一致しない場合があります。この演習の目的は、指示更新後に動作の傾向が変わることを確認することであり、出力を文字単位で一致させることではありません。

## 指示ファイル

Tailspin Toys の開発ガイドラインには次の要件があります。

- データ層にはユニットテストが必要です。
- UI はダークモードでモダンな外観にします。
- コードには TSDoc ドキュメントコメントでドキュメントを追加します。
- 各ファイルの先頭にはファイルの目的を説明するコメントブロックを追加します。

指示ファイルを使うことで、Copilot にこれらの要件を伝えられます。

### カスタム指示の種類

- `.github/copilot-instructions.md` はリポジトリ全体のすべてのリクエストに送られます。プロジェクト概要、技術スタック、グローバルなコーディング標準などを記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスク向けの指示を提供します。

> [!NOTE]
> Copilot Chat、Copilot CLI、Copilot cloud agent はリポジトリレベルの指示と `applyTo` を持つ `*.instructions.md` の両方を使用します。

## プロジェクトの指示ファイルを確認する

1. `.github/copilot-instructions.md` を開き、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などを確認します。
2. `.github/instructions` フォルダーで Astro、Drizzle、テストなどの指示ファイルを確認します。
3. `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` がどのファイルに指示を適用するか確認します。
4. `.github/instructions/drizzle.instructions.md` を確認し、ほかの指示ファイルへのリンクや再利用方法を確認します。

> [!NOTE]
> **Code formatting requirements** セクションにはコーディング標準がありますが、現在は TSDoc コメントやファイルヘッダーを要求していません。次の手順でルールを追加します。

## 指示更新前の Copilot Chat を使用する

1. Copilot Chat を開き、**New Chat** を選択します。
2. `src/lib/publishers.ts` を開きます。
3. エージェントドロップダウンから **Agent** を選択します。
4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調査し、ヘルパーとテストを更新するのを確認します。
6. 提案されたヘルパーには型付きの `db` クライアント引数やパブリッシャー配列の型が含まれます。これは Drizzle の指示によるものです。
7. 提案されたコードに TSDoc コメントとファイルレベルのコメントヘッダーがないことを確認します。

## 新しいリポジトリ標準を追加する

1. `.github/copilot-instructions.md` を開きます。
2. **Code formatting requirements** セクションを確認します。
3. 次の Markdown を既存の標準の直下に追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. ファイルを保存します。

> [!TIP]
> プロジェクト全体の標準にはリポジトリレベルの指示ファイルを使用します。特定の言語やファイル種別には `*.instructions.md` を使用します。

## プロンプトを再実行して変更を確認する

1. Copilot Chat の内容をクリアするため **New Chat** を選択します。
2. `src/lib/publishers.ts` に戻り、同じプロンプトを再送します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

3. 提案されたファイルの先頭に目的を説明するコメントブロックが追加され、関数に TSDoc コメントが付いていることを確認します。

## 指示とヘルパーをコミットする

1. ターミナルで変更を確認します。

   ```bash
   git status
   ```

2. 指示ファイルとヘルパーをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. ブランチをリモートにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

Copilot を使って pull request を作成し、関連 Issue を閉じる形でマージします。次に `main` に戻って最新のコードを取得します。

```bash
git checkout main
git pull
```

## まとめと次のステップ

このレッスンでは、Copilot が指示ファイルからコンテキストを取得する仕組みを確認し、新しいリポジトリ標準を追加しました。Copilot Chat の再実行により、提案されたコードが新しい標準に沿っていることを確認できます。

次は、[エージェントモード][next-lesson]でフィルター機能を構築します。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
