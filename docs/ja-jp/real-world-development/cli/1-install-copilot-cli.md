---
title: "レッスン 1 - GitHub Copilot CLI のインストール"
description: "Codespace に Copilot CLI をインストールして認証し、操作方法を確認し、用意されたフィルター Issue を見つけます。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli] は、ターミナルで動作する強力なエージェント型コーディングアシスタントです。コードベースを調査し、コードを生成し、コマンドを実行し、外部ツールと連携できます。タスクを任せたり変更を依頼したりしながら、作業に集中できます。まずはツールをインストールします。すでに使い慣れているツールで簡単に実行できます。

このレッスンでは、次の作業を行います。

- npm を使って GitHub Copilot CLI をインストールします。
- GitHub アカウントで認証します。
- ワークショップリポジトリを信頼し、簡単な会話を試します。
- 組み込みの GitHub MCP サーバーからフィルター Issue を見つけます。

## シナリオ

チームは増え続けるバックログに AI エージェントで取り組み始めています。Copilot CLI は、その機能を多くの開発者が日常的に使うターミナルに提供します。このレッスンでは、インストールと認証を完了し、ワークショップの残りの作業で使える状態にします。

## Copilot CLI をインストールする

Copilot CLI は [npm][install-cli]、WinGet、Homebrew でインストールできます。GitHub Codespaces には Node.js があらかじめインストールされているため、npm を使用します。

1. Codespace に戻り、ターミナルを開きます。
2. Node.js がインストールされ、バージョン要件を満たしていることを確認します。

   ```bash
   node --version
   ```

   バージョン 24 以上が表示されるはずです。

3. Copilot CLI をグローバルにインストールします。

   ```bash
   npm install -g @github/copilot
   ```

4. インストールを確認します。

   ```bash
   copilot --version
   ```

   バージョン番号が表示されます。

## GitHub で認証する

初回起動時に、GitHub アカウントでの認証を求められます。

1. Copilot CLI を起動します。

   ```bash
   copilot
   ```

2. 認証を求められたら、device code の指示に従って Copilot CLI を承認します。
3. 次のプロンプトが表示されます。

   ```plaintext
   Copilot can read files in this folder and, with your permission, edit them or run code and shell commands. It will remember your permissions for the rest of this session.

   Do you trust the files in this folder?
   ```

4. パスが Tailspin Toys リポジトリであることを確認し、**Yes, and remember this folder for future sessions** を選択します。

> [!NOTE]
> Codespaceでは、GitHub セッションを通じてすでに認証されている場合があります。Copilot CLI が認証を求めずに起動した場合は、そのまま続行できます。

## 操作に慣れる

通常のシェルプロンプトで入力したコマンドは Codespace で直接実行されます。Copilot CLI を起動した後は、自然言語がエージェントに送られ、スラッシュコマンドで会話を制御します。

1. `/model`を入力し、矢印キーで **Auto** を選択して <kbd>Enter</kbd> を押し、もう一度 <kbd>Enter</kbd>を押して確定します。
2. `/help`を入力して利用可能なコマンドを確認し、<kbd>Esc</kbd>でヘルプ画面を閉じます。
3. 簡単な質問をして動作を確認します。

   ```plaintext
   What are the key files in this project?
   ```

4. 応答を読み、Copilot が回答前にリポジトリを調査する仕組みを確認します。
5. `/mcp list`を入力し、組み込みの GitHub MCP サーバーが利用可能であることを確認します。
6. Copilot にフィルター Issue を検索させます。

   ```plaintext
   Using GitHub MCP, find the issue in this repository titled "Allow users to filter games by category and publisher." Give me its URL and a short summary. Don't change anything.
   ```

7. URL を開いて Issue を読みます。簡単な最初の変更を完了した後に、この Issue を使用します。

> [!TIP]
> 通常の Copilot CLI セッションは、ターミナルで現在チェックアウトされているブランチで動作します。worktree は自動的に作成されません。変更ごとに機能ブランチを作成します。

## ワークショップ用ショートカット

Copilot CLI は通常、設定済みの権限以外を使用する前に確認します。このワークショップでは、承認プロンプトをなくして演習に集中できる、ユーザー承認済みショートカット `--yolo` を付けて再起動します。

> [!CAUTION]
> `--yolo` は完全な自動権限（`--allow-all-tools`、`--allow-all-paths`、`--allow-all-urls`）を有効にします。Codespace や VM などの隔離された環境でのみ使用し、日常的な開発で既定のエイリアスとして使用しないでください。詳細は[ツールの許可と拒否][allow-all-warning]を参照してください。

このワークショップでは、`--enable-all-github-mcp-tools` を指定すると、後続のレッスンで Issue と pull request を扱うための GitHub MCP 読み取り/書き込みツールが有効になります。Codespace からローカルコンピューターへのアクセスは制限されていますが、認証済みの GitHub リソースには接続できます。公開やマージの前に変更内容を確認してください。

1. `/exit`で Copilot CLI を終了します。
2. リポジトリルートから再起動します。

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

3. プロジェクトについて簡単な質問をして会話が動作することを確認し、`/exit`で終了します。

Copilot は会話を自動保存します。指示を変更したりエージェントを追加したりした後は、`copilot --resume` を使って同じ機能会話とブランチに戻れます。

## まとめと次のステップ

おめでとうございます。このレッスンでは、次の作業を行いました。

- npm を使って GitHub Copilot CLI をインストールしました。
- GitHub アカウントで認証しました。
- ワークショップリポジトリを信頼し、簡単な会話を試しました。
- 組み込みの GitHub MCP サーバーからフィルター Issue を見つけました。

次は、[最初の小さな変更を開始][next-lesson]し、Copilot CLI を使ってゲームカードに星評価を表示します。

## リソース

- [GitHub Copilot CLI のインストール][install-cli]
- [GitHub Copilot CLIについて][about-copilot-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[allow-all-warning]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli#allowing-and-denying-tool-use
