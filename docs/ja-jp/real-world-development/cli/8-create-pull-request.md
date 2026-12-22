---
title: "レッスン 8 - feature PR の作成とマージ"
description: "フィルター機能、指示、スキル更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルター実装、指示更新、スキル更新、QA プロファイル、テストは1つのブランチに保存されています。これらをまとめてレビューし、pull request を作成します。星評価の PR は手動でマージしましたが、今回は **Agent Merge** にマージプロセスを管理させます。

> [!NOTE]
> 通常はフィルター機能、指示更新、スキル更新、QA エージェントを別々の PR に分けます。このワークショップでは、フィルターと品質ワークフローを1つの会話とブランチで進めています。

このレッスンでは、次の作業を行います。

- Agent Merge とマージライフサイクルの自動化を理解します。
- フィルター変更全体と検証証拠を確認します。
- フィルター PR を作成します。
- レビュー後に Agent Merge を有効化し、マージを確認します。

## シナリオ

フィルターワークフロー全体で、Copilot を使って計画、実装、検証を行いました。Tailspin Toys は残りの PR 作業を自動化しながら、マージ承認を開発者が管理できる状態にしたいと考えています。

## Agent Merge の概要

**Agent Merge** は pull request をマージ可能な状態にする作業を自動化します。有効化すると、Copilot は失敗中の継続的インテグレーション (CI) チェックの修正、レビューコメントへの対応、必要に応じたリベースを行い、リポジトリで許可されている場合は GitHub auto-merge を有効化します。

これまでの作業では **Merge pull request** を手動で選択しました。Agent Merge を有効化する前に、作業がレビュー済みでマージ可能と判断してください。

## Agent Mergeで PR を管理する

1. Codespace を開きます。
2. `/agent`を入力してエージェントダイアログを開きます。
3. 一覧から **Default** を選択します。
4. `/pr create`で新しい PR を作成します。
5. `/pr agentmerge`で Agent Merge を有効化します。
6. Copilot が PR の CI を監視します。すべて成功するとマージを実行します。
7. 「PR #14 was squash-merged successfully」のような Copilot のメッセージを確認します。

> [!IMPORTANT]
> Agent Merge は、必須承認、ブランチ保護、マージキュー、リポジトリ設定、権限不足を回避しません。ブロックされた場合は理由を確認し、リポジトリが許可している場合はレビュー済みのマージを手動で完了します。

## まとめと次のステップ

コード生成、テスト、検証、pull request プロセスなど、開発作業の一部を自動化しました。具体的には、次の作業を行いました。

- Agent Merge とマージライフサイクルの自動化を理解しました。
- フィルター変更全体と検証証拠を確認しました。
- フィルター PR を作成しました。
- レビュー後に Agent Merge を有効化し、マージを確認しました。

次は、コンテキスト、モデル、共有、任意のクラウド委任に役立つ[Copilot CLI のスラッシュコマンド][next-lesson]を確認します。

## リソース

- [Copilot CLI で pull request を管理する][manage-prs]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
