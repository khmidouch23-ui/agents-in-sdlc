---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI ワークフロー、2件の pull request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

連続した Tailspin Toys ワークフローで GitHub Copilot CLI を使用しました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトとフィルター Issue を確認しました。
- 星評価を追加し、転送されたブラウザーで結果をレビューして、最初の pull request を手動でマージしました。
- フィルター Issue から開始し、Plan モードでアプローチを定義し、Autopilot モードで構築し、Interactive モードでレビューしました。
- カスタム指示でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズしてユニットテスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実ブラウザーでフィルター機能を確認しました。
- 品質保証 (QA) カスタムエージェントを作成・選択し、要件、カバレッジ、スキル結果、ブラウザー証拠を評価しました。
- フィルター変更全体をレビューし、フィルター PR に Agent Merge を承認しました。
- コンテキスト、モデル、共有、任意のクラウド委任に関するスラッシュコマンドを確認しました。

## 提供した成果

ワークショップには、更新済みの `main` から作成する2つの PR マイルストーンがあります。

1. **星評価:** 既存の `starRating` と評価なしの明示的な表示をゲームカードに追加します。
2. **フィルターと品質ワークフロー:** フィルターを実装し、指示を更新して機能へ適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルを作成し、関連テストを含めます。

フィルター機能の計画から PR 作成まで、同じ会話とブランチを使用しました。ワークショップを簡潔にするため、作業を1つの PR にまとめました。

## 検証方法の種類

コードは次の複数の方法で確認しました。

- 自動テスト。
- 自分でブラウザーを操作しての確認。
- MCP 経由の Copilot によるブラウザー確認。

`quality-checks` スキルはユニットテスト、lint、型チェックを実行し、新しい形式で報告しました。QA は要件とテストカバレッジのレビューと併せて結果を統合しました。

テストの追加は実際の不足を埋める必要があります。新しいテストが不要な QA 実行でも正しい場合があります。マージ承認前にコードと証拠をレビューし、変更後に影響を受ける証拠を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが作業に影響します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。チームのニーズに合わせて会話間で再利用し、調整してください。

- 指示: 標準を設定します。
- スキル: 繰り返し可能なタスクを記述します。
- カスタムエージェント: 専門ロールを定義します。
- MCP サーバー: 外部ツールを接続します。

エージェントの要約だけでなく、実際の変更とツール結果をレビューしてください。

タスクに合わせてモードとモデルを選択します。

- **Plan**: 構築前にアプローチを検討します。
- **Interactive**: 集中した変更を確認しながら進めます。
- **Autopilot**: スコープが明確なタスクを任せます。

ルーティンな編集には高速なモデル、複雑な作業には高性能なモデルを選ぶことができます。インフラと同様にコンテキストも重要です。何を構築するか、なぜ必要か、どのように実装するかを明確にすると、結果が大きく変わります。

## さらに確認する機能

コアワークフローを確認できました。CLI の追加機能には次があります。

- `/review`: コードレビューエージェントに変更の分析を依頼します。
- `/rubber-duck`: 問題を一緒に整理して別の視点を得ます。
- `/fleet`: 独立したサブタスクを並列に調整します。
- `/worktree`: 別タスクを隔離します。
- `/delegate`: タスクを Copilot cloud agent に送ります。

## 次のステップ

ツールを習得するための最良の方法は継続して使用することです。本番コード、趣味のコード、長く構想していた小さなアプリに活用してください。チームと学習内容を共有し、チームの知見にも学びましょう。ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張する場合は、任意の [Foundry Backer Conciergeシリーズ][foundry]に進んでください。ほかの環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLIについて][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のカスタマイズ][customize-cli]
- [Copilot CLI で pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
