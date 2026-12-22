---
title: "レッスン 3 - エージェントモード: Plan と Autopilot"
description: "Plan モードでアプローチを合意し、Autopilot モードで Issue からフィルター機能を構築し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

小さな機能を追加した後、より大きな変更では堅実なプロセスが必要です。GitHub Copilot CLI は組織の既存の開発フローに沿って作業できるため、適切なものを適切な方法で構築できます。このレッスンでは、Issue から機能を生成し、コードを検証し、ブラウザーで動作を確認し、最後にプロジェクトへマージする、エージェント主導の標準的な開発プロセスを実践します。

> [!NOTE]
> 機能ワークフローでは同じ会話とブランチを継続します。通常はファイル種別ごとに別のブランチや PR を使用しますが、このワークショップではコア概念に集中できるよう簡略化します。

このレッスンでは、次の作業を行います。

- GitHub Issue から新しい Copilot 会話を開始します。
- Plan モードで要件を定義します。
- Autopilot モードで機能を実装します。
- コードをレビューします。
- 転送されたブラウザーで機能を手動検証します。

この機能を続けるレッスンでは、リポジトリ指示の更新、既存の `quality-checks` スキルのカスタマイズ、MCP 検証、QA エージェントの作成、フィルター機能の PR 作成を行います。

## シナリオ

Tailspin Toys のカタログは拡大しており、利用者はカテゴリと出版社でゲームを絞り込む必要があります。バックログの Issue に機能要件がありますが、カテゴリの組み合わせなどの詳細はコーディング前に合意しておく必要があります。Plan モードで判断を確定し、Autopilot モードで実装範囲を承認します。

## 背景

AI コーディングエージェントを開発フローに導入しても、基本的な考え方は変わりません。むしろ重要性が高まります。多くの開発者は、次のような流れで作業します。

1. 実行すべき作業を記述した Issue から開始します。
2. 構築すべき内容の計画を作成します。
3. コードを構築してレビューします。
4. テストを実行してコードを検証します。
5. 新しい機能を手動で検証します。
6. pull request (PR) を作成します。
7. コードがレビューされ、継続的インテグレーションの処理が成功したら、コードをマージします。

> [!NOTE]
> チームや組織によって具体的な手順は異なりますが、ほとんどは上記の流れの変形です。

この標準的なアプローチに従うことで、AI が生成したコードが要件を満たし、人手で作成したコードと同じ検証を受けられます。

## 会話モード

**会話モード**はエージェントの自律性を制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd>でモードを切り替えます。

- **Interactive**: エージェントが変更案を提示し、次の操作前に利用者の入力を待ちます。
- **Plan**: エージェントが最初に計画を作成し、プロジェクトファイルの編集を行いません。
- **Autopilot**: エージェントがコード作成、テスト、反復を自律的に実行します。

まず Plan モードで計画を確認し、その後 Autopilot モードで実装します。

## Issue から開始する

1. Codespace を開き、リポジトリとターミナルを準備します。
2. 星評価の PR がマージされていることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押します。
4. `main` を更新し、フィルター作業用ブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd>を2回押して **Issues** タブを開きます。
7. <kbd>A</kbd>ですべての Issue を表示します。
8. **Allow users to filter games by category and publisher** を選択します。
9. <kbd>C</kbd>で Issue をプロンプトに追加して **Session** タブへ戻ります。

プロンプトが `#7` のような Issue 参照から始まります。これにより GitHub の Issue または pull request を会話のコンテキストに追加できます。

## フィルター機能を計画する

1. <kbd>Shift</kbd>+<kbd>Tab</kbd>で Plan モードに切り替えます。
2. Issue 参照の後に次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Copilot がプロジェクトを調査し、計画を作成します。
4. フィルターの動作について質問があれば、プロジェクトの方針に合わせて回答します。
5. 計画が完了したら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) で展開して確認します。
6. 判断に合わない部分があれば修正を依頼します。

## Autopilot を承認する

計画をレビューしたら実装を開始します。

1. **Accept plan and build on autopilot (recommended)** または類似のオプションを選択します。
2. モードインジケーターが **Autopilot** になっていることを確認します。
3. Copilot が計画を実行し、コードを生成してテストを実行するのを確認します。

> [!NOTE]
> 承認するとすぐに実装が開始される場合があります。依存関係不足やポート競合があれば、チェックを完了と扱う前に解消してください。

## 実装をレビューして検証する

1. <kbd>Shift</kbd>+<kbd>Tab</kbd>で Interactive モードに切り替えます。
2. `/diff`でフィルター実装とテストを確認します。
3. 結果を Issue と計画で決定した方針と比較します。
4. <kbd>Esc</kbd>で差分画面を終了します。
5. プロジェクトのチェック出力を確認し、失敗があれば修正を依頼します。

## 新機能を確認する

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. ポート `4321` が利用可能になったら **Open in Browser** を選択します。
3. カテゴリフィルター、出版社フィルター、組み合わせフィルターを確認します。
4. リセット動作と結果なしの動作が Issue と計画に一致することを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーの停止を依頼します。

## まとめと次のステップ

このレッスンでは、複数の会話モードを使って機能を構築・レビューしました。次は、[カスタム指示を使用][next-lesson]して、コード生成がドキュメント化されたプラクティスに従う仕組みを確認します。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
