---
title: "レッスン 12 - GitHub Pages でサイトを公開する"
description: "GitHub Copilot app を使用して Pages ワークフローを設定し、pull request をレビューして、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って Space Quiz を一般公開します。Copilot はワークフローの準備と公開作業を案内できますが、変更をレビューし、サイトが稼働していることを確認する責任はユーザーにあります。

このレッスンでは、次の作業を行います。

- Copilot に GitHub Pages の公開設定を依頼する。
- マージ前にワークフローと pull request をレビューする。
- 公開を確認し、公開されたサイトを検証する。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、利用者が簡単に試せる公開方法が必要です。単一ファイルのサイトを GitHub Pages で公開すると、サーバーやランタイム依存関係を追加せず、公開 URL から利用できます。

## Copilot に公開設定を依頼する

> [!WARNING]
> pull request の作成ではコードのコミットとプッシュが行われる場合があります。送信前に承認設定と対象リポジトリを確認してください。**Approve all** を選択している場合は、個別の確認プロンプトが表示されない可能性があります。

`space-quiz` の Copilot app セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローと pull request をレビューする

1. README を追加するかどうかが、リポジトリに README がすでに存在しない場合に限定されていることを確認します。
2. pull request の変更を確認します。ワークフローのビルド、公開手順、トリガー、権限が含まれます。
3. ワークフローが、未マージの pull request ではなくデフォルトブランチから公開することを確認します。
4. 修正を依頼し、更新された差分をレビューします。マージを承認する前に、必要な pull request チェックがすべて完了していることを確認します。

## マージと公開を承認する

> [!WARNING]
> 次のプロンプトを送信すると、エージェントはレビュー済みの pull request をマージし、リポジトリの Pages 設定を変更してサイトを公開します。レビューを完了し、リポジトリと pull request を確認してから送信してください。承認設定によっては、追加の確認プロンプトなしでこれらの操作が実行される場合があります。

`<PR_NUMBER>` をレビューした pull request の番号に置き換えて、次のプロンプトを個別に送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![merged space-quiz pull request、Build website、Upload artifact、Deploy to Pages の各ステップを含む GitHub Actions の Deploy website 実行、公開された yourname.github.io/space-quiz/ の Space Quiz を示す3段階の図](../../../_images/first-steps-app-pages-deploy.svg)

## 公開を確認する

1. GitHub Actions の公開実行が成功するまで確認します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages の有効化や pull request のマージを実行できない場合は、指示された手順に従ってください。公開が完了し、運用中のサイトが読み込まれるまで、タスクを完了したことにはしません。

## まとめと次のステップ

Space Quiz が公開サイトとして利用可能になり、エージェントの報告だけでなく実際の公開状態も確認できました。[レッスン 13: レビューと次のステップ][next-lesson] に進んでください。

[next-lesson]: ../13-review/
