---
title: "レッスン 6 - Playwright MCPで機能を検証する"
description: "Copilot CLI の Playwright MCP を確認または設定し、ブラウザーでフィルター機能を調査します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コード作成だけでなく、データ、外部サービス、追加の自動化も必要になります。MCP サーバーを使用すると、Copilot は CLI の組み込み機能を超えてツールやサービスを利用できます。

このレッスンでは、次の作業を行います。

- Model Context Protocol (MCP) と Copilot CLI の利用方法を理解します。
- Playwright MCP サーバーを追加します（未設定の場合）。
- エージェントにブラウザーを操作させてフィルター機能を確認します。

## シナリオ

ユニットテストやエンドツーエンドテストも重要ですが、UI の更新は実際に操作して検証する必要があります。Copilot に利用者と同じ操作で Web サイトを確認させ、更新が期待通り動作するかの信頼性を高めます。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI エージェントが外部ツールやサービスとリアルタイムに通信する方法を提供します。MCP を使うと、エージェントは最新情報にアクセスし、ユーザーに代わって操作を実行できます。

MCP サーバーはエージェントと外部ツール・サービスの橋渡しです。サーバーごとに利用できるツールやリソースが異なります。

代表的な MCP サーバーは次のとおりです。

- **[GitHub MCP サーバー][github-mcp]**: GitHub リポジトリ、Issue、pull request の API にアクセスします。
- **[Playwright MCP サーバー][playwright-mcp-server]**: Playwright を使ったブラウザー自動化機能を提供します。

GitHub は、MCP エコシステムの発見と貢献を促進する [MCP レジストリ][mcp-registry]を提供しています。

> [!CAUTION]
> MCP サーバーはほかの依存関係と同じようにセキュリティを確認してください。ソースコード、公開者、セキュリティ影響を確認してから使用します。

## Playwright MCP サーバーを追加する

1. Codespace を開きます。
2. Copilot CLI に次のコマンドを入力します。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` を入力して <kbd>Tab</kbd>を押します。
4. サーバータイプ **STDIO** を選択し、<kbd>Tab</kbd>を押します。
5. **Command** に次を入力します。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) で保存します。
7. <kbd>Esc</kbd>で MCP ダイアログを終了します。

すでに設定済みの場合はセットアップを省略できます。

## Playwright MCPでフィルター機能を確認する

前に手動で機能を確認しました。ここでは、Playwright MCP サーバーを使って同じ確認を自動化します。

1. 次のプロンプトを使って、Playwright MCP を使用して機能を検証するよう Copilot に依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 通常は Copilot が MCP サーバーを自動選択しますが、明示するとより一貫した結果を得やすくなります。

2. Copilot がブラウザーで実行する各操作を確認します。
3. レポートを読み、すべてが期待通りに動作するか確認します。

Copilot はサーバーを起動し、Playwright で Web サイトを操作し、サーバーを停止してレポートを返します。

## まとめと次のステップ

おめでとうございます。Playwright MCP サーバーを使って、Copilot CLI から実ブラウザーでフィルター機能を確認できました。振り返ると、次の作業を行いました。

- Model Context Protocol (MCP) と Copilot CLI での利用方法を理解しました。
- 未設定の場合は Playwright MCP サーバーを追加しました。
- エージェントにブラウザーを操作させてフィルター機能を確認しました。

次は、スキルとブラウザーツールを専門ロールとして統合する[QA カスタムエージェントを作成][next-lesson]します。

## リソース

- [MCP とその重要性について][mcp-blog-post]
- [Microsoft Playwright MCP サーバー][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
