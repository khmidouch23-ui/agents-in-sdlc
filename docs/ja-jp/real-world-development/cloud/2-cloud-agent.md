---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

多くの組織では技術的負債に問題を抱えています。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がないためバックログに残っている機能リクエストなどがあります。GitHub Copilot の cloud agent は、コード更新や機能追加などのタスクを自律的に実行できます。作業が完了すると、人間の開発者がレビューするためのドラフト PR が作成されます。これにより、定型作業を任せられ、開発者はより重要な作業に集中できます。

この演習で確認する内容は次のとおりです。

- コード生成用の環境をカスタマイズする方法。
- 操作を安全に実行する方法。
- Issue のスコープを明確にすることの重要性。
- Issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toys にも技術的負債があります。最初のサイトを作成した請負業者はドキュメントを十分に整備していませんでした。まず、アプリケーション内のすべてのエクスポート関数に TSDoc ドキュメントコメントを追加することが求められています。

さらに、デザインチームはゲームの発見体験を改善し、各ゲームの詳細ページに関連ゲームを表示したいと考えています。現時点では完成度の高い実装ではなく、UX の受け入れテストに使える状態であれば十分です。

これらは定型作業として優先度が下がりやすいタスクであり、Copilot cloud agent に割り当てるのに適しています。開発者は別の作業を進めながら、完了後に Copilot の成果をレビューできます。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)と、Copilot は進捗を追跡するドラフト pull request を作成し、環境をセットアップして作業を開始します。作業中でも完了後でもセッションを確認でき、提案された解決策がレビュー可能になると Copilot が pull request で通知します。

## タスクのスコープを明確にする

GitHub Copilot にも設計や判断は必要です。[Copilot cloud agent のタスクスコープを検討][cloud-agent-best-practices]してください。人間のペアプログラマーと同じように、段階的に作業し、学習し、実験しながら進めます。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習でカスタム指示と Copilot のガイド方法を確認しました。作業を割り当てる前に、リポジトリに含まれる指示ファイルを読み取り専用で確認し、後でその効果を見つけられるようにします。

GitHub Web UI または実行中の Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` - **Code standards** セクションで、TypeScript の規約と TSDoc ドキュメントコメントの要件を確認します。
- `.github/instructions/unit-tests.instructions.md` - `applyTo` の frontmatter が指示を `**/*.test.ts` ファイルに限定していることを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てた後、生成された pull request に TSDoc コメント、TypeScript の規約、コメントヘッダーが含まれるか確認します。

## Copilot cloud agent の開発環境をセットアップする

コード作成には、関係者にかかわらず通常は特定の環境とセットアップスクリプトが必要です。Copilot にタスクを割り当てる場合も同じです。

cloud agent は作業環境に [GitHub Actions][github-actions]を使用します。`.github/workflows/copilot-setup-steps.yml` に[セットアップワークフロー][setup-workflow]を定義すると、作業前に必要なツールと依存関係を準備できます。このラボでは、Node.js、プロジェクト依存関係、エンドツーエンドテスト用ブラウザー、移行とシード済みの SQLite データベースを使えるよう構成されています。

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Set up the database
        run: npm run db:setup
```

このワークフローには、Copilot が作業を開始する前に GitHub Actions が実行する `copilot-setup-steps` ジョブが含まれます。`workflow_dispatch` により、リポジトリの **Actions** タブから手動でテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く認識されていますが、プロジェクトでは古いままの情報や不足したドキュメントがよくあります。これは生産性を低下させ、新しい開発者の参加を難しくする技術的負債です。Copilot はドキュメント作成に適しているため、この Issue を cloud agent に割り当てます。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** を `Code lacks documentation` に設定します。
6. **Description** を次のように設定します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択します。
8. 右側で **Assign to Copilot** を選択します。

  ![Issue を Copilot に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを開き、`[WIP]: Code lacks documentation` のようなタイトルの新しい pull request を確認します。まだ表示されない場合は、数分待って更新します。

> [!NOTE]
> cloud agent の todo リストが表示されるまで数分かかる場合があります。環境をセットアップし、プロジェクトを分析し、作業方針を決定しています。

11. todo リストと実行予定のタスクを確認します。
12. pull request のタイムラインで Copilot が作業を開始したことを確認します。
13. **View session** を選択します。

  ![Copilot セッションビュー](../../../_images/ex4-view-session.png)

これは数分かかる場合があります。Copilot cloud agent は非同期に作業できるため、別のタスクに集中できます。

## 関連ゲームセクションをゲーム詳細ページに追加する

デザインチーム向けに関連ゲームを表示する機能を、cloud agent に割り当てます。

1. github.com のリポジトリに戻ります。
2. **Issues** タブで **New issue** を選択し、**Blank issue** を選択します。
3. **Title** を `Show related games on the game details page` に設定します。
4. **Description** を次のように設定します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

5. Issue を作成し、右側の **Assign to Copilot** から割り当てます。

短時間で Issue の最初のコメントに 👀 が表示される場合があります。これは Copilot が作業中であることを示します。

![Copilot が作業中を示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

## まとめと次のステップ

このレッスンでは、[GitHub Copilot cloud agent][copilot-agents] を確認しました。cloud agent を使うと、Issue を割り当てて Copilot が非同期に作業を実行できます。

確認した概念は次のとおりです。

- コード生成用の環境をカスタマイズする方法。
- 操作を安全に実行する方法。
- スコープが明確な Issue の重要性。
- Issue を Copilot に割り当てる方法。

次は、[カスタムエージェントの作成と使用][next-lesson]に進みます。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
