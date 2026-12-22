---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキスト管理、モデル選択、セッション共有、任意のクラウド委任に使うスラッシュコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI は多くのスラッシュコマンドを備えています。高度な機能、内部情報、追加設定を操作できます。これまで `/diff`、`/mcp`、`/skills`、`/agent`、`/pr`などを使用しました。ここではさらに便利なコマンドを確認します。

このレッスンでは、次の作業を行います。

- `/context`と `/compact`で Copilot の会話コンテキスト管理を確認します。
- `/model`で利用可能なモデルを確認します。
- `/share`でセッションをエクスポートまたは共有する方法を学びます。
- 並列作業、worktree、cloud agent への委任コマンドを確認します。

## シナリオ

コアとなる CLI ワークフローは完了しました。次に、コンテキスト管理、モデル切り替え、セッション共有、[Copilot cloud agent][about-cloud-agent]への任意の委任など、追加機能を確認します。

## Copilot CLI のコンテキストを確認する

大規模または複雑なタスクでは、モデルのコンテキストウィンドウ上限に達する場合があります。Copilot CLI は必要に応じて会話をコンパクト化し、スラッシュコマンドで確認や実行もできます。

1. Codespace を開き、リポジトリルートから Copilot CLI を起動します。
2. `/context`を入力します。
3. モデル、トークン使用量、システム指示、ツール、メッセージ、空き領域へのコンテキスト分割を確認します。
4. `/compact`で会話をコンパクト化します。
5. `/context`を再度入力して結果を比較します。

> [!NOTE]
> コンテキストウィンドウが満杯になると Copilot CLI は自動的にコンパクト化します。タイミングを選ぶ場合は `/compact`を使用します。無関係なタスクへ切り替える場合は `/clear`または `/new`で新しい会話を開始します。

## モデルを選択する

モデルごとに得意分野や結果が異なります。Copilot CLI では利用可能なモデルを一覧表示して選択できます。

1. `/model`を入力します。
2. 利用可能なモデルと使用情報を確認します。
3. 現在のモデルを維持するか、別のモデルを選択します。選択せずに閉じる場合は <kbd>Esc</kbd>を押します。

## セッションを共有する

チームで学習を共有すると、AI ツールの利用方法を改善できます。`/share`はセッションを Markdown または HTML ファイルへエクスポートし、共有リンクや GitHub gist を作成できます。

1. `/help`でインストール済みバージョンの `/share`オプションを確認します。
2. 必要に応じて `/share file`などの宛先を選択します。
3. プロンプト、応答、プロジェクト詳細が含まれる可能性があるため、公開前にエクスポート内容を確認します。

公開リンクや gist は任意です。チームが共有する意図のないリポジトリや会話内容は公開しません。

## オプション: スケールアウトまたは委任

Copilot CLI の高度なコマンドは次のとおりです。

- `/fleet`: 独立したサブタスクをサブエージェントに分割して並列実行します。
- `/worktree`: 別タスク用の隔離された Git worktree を作成します。
- `/delegate`: タスクを Copilot cloud agent に送り、非同期で pull request を作成させる場合があります。

これらは追加の worktree やリモート作業を作成する可能性があるため任意です。新しい明確なスコープのタスクから始め、通常のワークフローで結果をレビューします。非同期エージェント作業を深く学ぶ場合は、[cloud agent ワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

スラッシュコマンドを使うと、設定、セッション共有、内部の動作を確認できます。このレッスンでは、次の作業を行いました。

- `/context`と `/compact`で Copilot の会話コンテキスト管理を確認しました。
- `/model`で利用可能なモデルを確認しました。
- `/share`でセッションをエクスポートまたは共有する方法を学びました。
- 並列作業、worktree、cloud agent への委任コマンドを確認しました。

Copilot CLI のスラッシュコマンドは他にも多数あります。最後に、[学習内容と次のステップを振り返り][next-lesson]ます。

## リソース

- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agentについて][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
