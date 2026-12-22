---
title: "レッスン 7 - QA エージェントの作成と使用"
description: "Issue 要件、quality-checks スキル、Playwright MCP を組み合わせる QA カスタムエージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` スキルで自動チェックを実行し、Playwright MCP でブラウザーからフィルター機能を確認しました。次は、明確に定義された QA プロセスを持つカスタムエージェントにこれらの機能を統合します。

このレッスンでは、次の作業を行います。

- カスタムエージェントが指示、スキル、MCP ツールと連携する仕組みを確認します。
- 再利用可能な品質保証プロファイルを作成して確認します。
- QA エージェントを選択し、フィルター Issue に対する結果をレビューします。

## シナリオ

Tailspin Toys は pull request を作成する前に、要件、コード品質、自動チェック、テストカバレッジ、ブラウザー動作を一貫してレビューしたいと考えています。カスタムエージェントが QA プロセスを調整し、再利用可能なレポートを提供します。

## カスタムエージェントとは

カスタムエージェントは、Markdown プロファイルで定義する Copilot の専門的な役割です。目的、指示、利用可能なツールを記述します。このワークショップでは、`.github/agents/qa.agent.md` に QA 役割を定義し、Copilot CLI で選択します。

- リポジトリ指示: チームの標準を記述します。
- `quality-checks` スキル: 繰り返し実行するチェックをまとめます。
- Playwright MCP: ブラウザーツールを提供します。
- QA プロファイル: これらを使って要件を評価し、結果を報告する方法を定義します。

QA プロファイルは既存の機能を置き換えたり、別の会話を必要としたりしません。

## QA プロファイルを作成する

フィルター PR を作成する前に、再利用可能な QA プロファイルを作成します。

1. Codespace を開き、フィルター会話が Interactive モードであることを確認します。
2. デフォルトエージェントに新しいカスタムエージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

1. `/diff`で `.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須で、`name` は省略可能ですが、表示名を明確にします。
3. プロファイルが要件確認、リポジトリ指示、`quality-checks` スキル、Playwright MCP の使用を含むことを確認します。
4. 証拠付きの報告、実装コード変更前の確認、コミットや PR 作成を行わないことを確認します。
5. 欠けている責務や境界があれば、続行前にデフォルトエージェントへ修正を依頼します。

## Issue に対して QA を実行する

プロファイル作成後、同じフィルター会話を再開し、QA エージェントを選択します。

1. 次のプロンプトでエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成直後はエージェント一覧に表示されない場合がありますが、上記のコマンドで有効化できます。

2. 次のプロンプトでフィルター機能をレビューするよう依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントのレポートを確認します。

## まとめと次のステップ

再利用可能な専門ロールをワークフローに追加し、その作業をレビューしました。このレッスンでは、次の作業を行いました。

- カスタムエージェントが指示、スキル、MCP ツールと連携する仕組みを確認しました。
- 再利用可能な品質保証プロファイルを作成して確認しました。
- QA エージェントを選択し、フィルター Issue に対する結果をレビューしました。

実装、スキル更新、QA プロファイル、テスト、検証レポートがレビュー可能な状態になりました。次は、[フィルター機能の feature PR を作成し、Agent Merge を使用][next-lesson]します。

## リソース

- [Copilot CLI 用のカスタムエージェントを作成する][create-agents]
- [カスタムエージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
