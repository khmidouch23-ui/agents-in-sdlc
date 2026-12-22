---
title: "レッスン 2 - 星評価を追加する: 最初の小さな成果"
description: "Copilot CLI を使ってゲームカードに小さな変更を加え、転送されたブラウザーでレビューし、最初の pull request としてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールして会話を試したため、次はプロジェクトに最初の変更を加えます。変更は小さくします。ゲームには既に星評価のデータがありますが、ホームページのゲームカードには表示されていません。エージェントに表示を依頼し、変更をレビューして、最初の pull request としてマージします。

このレッスンでは、次の作業を行います。

- 機能ブランチで集中した Copilot 会話を開始します。
- エージェントにプロジェクトへの小さな変更を依頼します。
- `/diff`で変更をレビューします。
- 転送されたブラウザーでアプリを実行し、変更を確認します。
- 最初の pull request を作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページではすでに表示されています。一方、ホームページのゲームカードにはタイトル、カテゴリ、出版社、説明のみが表示されています。ウォームアップとして、エージェントに既存の評価を各カードへ表示させます。これは小さく独立した変更で、最初のセッションに適しています。

## 会話の構造

**会話**は、Copilot CLI とタスクを進める場所です。通常の CLI 会話では、専用の worktree を作成するのではなく、ターミナルで現在チェックアウトされているリポジトリと Git ブランチを使用します。保存された会話から後で同じ議論を再開できます。

会話には、プロンプトとエージェントの応答、プロジェクトを調査・編集するツールの操作、`/diff`で確認できる変更があります。

## 会話を開始して変更を依頼する

1. Codespace を開きます。
2. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押します。
3. 次のコマンドで Copilot を起動します。

   ```bash
   copilot --yolo
   ```

4. `/new`スラッシュコマンドで新しいセッションを開始します。
5. 次のプロンプトで変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot がプロジェクトを調査し、ゲーム詳細の表示に使用するファイルを特定して必要なコードを作成します。

## 差分をレビューする

AI が生成した小さな変更も、マージ前にレビューします。

1. `/diff`を入力し、変更されたすべてのファイルを確認します。
2. 評価がある場合は数値が表示され、`starRating`が `null` の場合は `No rating yet` が表示されることを確認します。
3. テストが両方の状態をカバーしていることを確認します。
4. Copilot が実行したチェック結果を確認し、失敗があれば修正を依頼します。
5. レビューが完了したら <kbd>Esc</kbd> を押して差分画面を終了します。

> [!NOTE]
> Copilot を含む生成 AI は確率的で決定論的ではないため、生成されるコードは異なる場合があります。特定の実装ではなく動作をレビューしてください。

## 変更を確認する

コードを読むだけでなく、ブラウザーで動作を確認します。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能として報告したら、**Open in Browser** を選択します。
3. ゲームカードに5段階評価が表示されることを確認します。
4. Copilot に開発サーバーの停止を依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初の pull request を作成してマージする

1. デフォルトエージェントに変更のコミットを依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create`を入力します。Copilot CLI は既存のコミットをプッシュして PR URL を表示します。
3. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、Copilot CLI が表示した URL を選択して PR を開きます。
4. 問題がなければ **Merge pull request** を選択し、マージを確認します。
5. Codespace に戻り、`/exit`で Copilot CLI を終了します。
6. ローカルの `main` を更新します。

   ```bash
   git checkout main
   git pull
   ```

## まとめと次のステップ

おめでとうございます。GitHub Copilot CLI を使って最初の変更を提供できました。具体的には、次の作業を行いました。

- 機能ブランチで集中した Copilot 会話を開始しました。
- エージェントにゲームカードへの小さな変更を依頼しました。
- `/diff`で変更をレビューしました。
- 転送されたブラウザーでアプリを実行し、星評価を確認しました。
- 最初の pull request を作成してマージしました。

次は、[フィルター Issue を基点に Plan モードと Autopilot モード][next-lesson]を使って、より大きな機能を構築します。

## リソース

- [GitHub Copilot CLIについて][about-copilot-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
