---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルター機能を構築しました。pull request を作成する前に、ブラウザーで実際に動作することを確認します。手動で操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実ブラウザーで機能をテストさせます。

この演習では、次の作業を行います。

- Model Context Protocol (MCP) と MCP サーバーが Copilot のツールを拡張する仕組みを学びます。
- Playwright MCP サーバーをワークスペースに追加します。
- ブラウザーでフィルター機能を手動テストするよう Copilot に依頼します。
- ブランチを公開してフィルター機能の pull request を作成します。

## Model Context Protocol (MCP) とは

エージェントモードは、エディター外のツールやサービスに接続すると強力になります。MCP は、Copilot が外部ツールと通信する標準的な方法です。

![エージェントモード、コンテキスト、LLM、MCP サーバーや VS Code 拡張機能から提供されるツールとの対話を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部ツールやサービスと通信する方法を提供します。MCP を使うと、エージェントはリアルタイムで外部ツールやサービスにアクセスし、利用者の代わりに操作を実行できます。

ツールやリソースには MCP サーバーを通じてアクセスします。MCP サーバーは AI エージェントと外部ツールの橋渡しをします。サーバーごとに、エージェントが利用できるツールとリソースが異なります。

代表的な MCP サーバーは次のとおりです。

- **[GitHub MCP サーバー](https://github.com/github/github-mcp-server)**: GitHub リポジトリ管理 API にアクセスし、リポジトリ作成、更新、Issue と pull request 管理を実行できます。
- **[Playwright MCP サーバー](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化機能を提供し、ページ移動、フォーム入力、ボタン選択を実行できます。

GitHub は、MCP エコシステムの発見と貢献を促進する [MCP レジストリ](https://github.com/mcp)を提供しています。

> [!CAUTION]
> MCP サーバーは、プロジェクト内のほかの依存関係と同じようにセキュリティを確認してください。ソースコード、公開者、機密リソースへのアクセス権限を慎重に確認し、信頼できるサーバーのみ使用してください。

## MCP 設定を確認する

`.vscode/mcp.json` は、この VS Code ワークスペースで利用可能な MCP サーバーを設定します。

1. Codespace の `.vscode/mcp.json` を開きます。
2. 次のように `github` サーバーが設定されています。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この設定はプロジェクトテンプレートに含まれているため、前の演習で Copilot がバックログを読み取れました。リモート [GitHub MCP サーバー][remote-github-mcp-server]を HTTP 経由で利用するため、ローカルへのインストールは不要です。

## Playwright MCP サーバーを追加する

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot が制御できるブラウザーを利用できます。

1. `.vscode/mcp.json` の `github` と並べて `playwright` を追加します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーと異なり、`playwright` はローカルサーバーです。VS Code が `npx @playwright/mcp@latest` を実行して開始します。`--headless` はブラウザーウィンドウを表示せずに実行するため、デスクトップ画面がない Codespace に適しています。

> [!NOTE]
> Tailspin Toys プロジェクトではすでに Playwright をエンドツーエンドテストに使用しています。ブラウザーが見つからない場合は、Copilot に `npx playwright install chromium` を実行させて再試行します。

## サーバーを開始して信頼する

VS Code の MCP サーバーは必要時に開始されます。Copilot が初めてツールを使うときに、信頼の確認が表示される場合があります。

1. `.vscode/mcp.json` の `playwright` エントリ上の **Start** を選択します。
2. 設定を確認し、信頼する場合は承認します。

手動で開始しなくても、次のステップで Copilot がツールを必要とした際に開始されます。

## フィルター機能をテストする

サーバーが接続され、アプリが動作している状態で、Copilot にフィルター機能を確認させます。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot がブラウザーを操作し、各ステップの結果を報告します。Issue の受け入れ基準と照らして確認し、問題がある場合は修正を依頼します。

> [!NOTE]
> テストするにはアプリが `http://localhost:4321` で動作している必要があります。ブラウザーが不足している場合は、`npx playwright install chromium` を実行してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開して pull request を作成する

機能が動作することを確認できたら、チームがレビューできるよう pull request を作成します。

1. Codespace の **Source Control** パネルで Copilot が変更したファイルを確認します。
2. **+** アイコンで変更をステージします。
3. **Sparkle** ボタンでコミットメッセージを生成します。
4. **Publish** を選択してブランチをリモートに公開します。

Copilot Chat を使って pull request を作成できます。

1. **New Chat** を選択し、エージェントドロップダウンで **Agent** を選択します。
2. 次のプロンプトを送信します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

3. GitHubツールを初めて使用する場合は認証を求められる場合があります。
4. Copilot が Issue を検索し、pull request を作成するのを確認します。
5. 生成されたリンクを開いて PR をレビューしますが、まだマージしません。

## まとめと次のステップ

この演習では、次の作業を行いました。

- MCP と MCP サーバーによる Copilot の拡張方法を学びました。
- Playwright MCP サーバーをワークスペースに追加しました。
- ブラウザーでフィルター機能をテストしました。
- ブランチを公開し、フィルター機能の pull request を作成しました。

次に、アクセシビリティレビューなどの集中タスクを効率化する[カスタムエージェントを作成][next-lesson]します。

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
