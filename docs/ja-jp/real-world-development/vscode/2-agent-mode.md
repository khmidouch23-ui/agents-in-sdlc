---
title: "演習 2 - Copilot エージェントモードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの小さな更新でも、複数のファイル更新、テスト、デバッグ、見落としの修正などが必要になることがあります。Copilot エージェントモードは、プロジェクト構造を調査し、必要な更新を行い、テストなどのタスクを実行し、発見した問題を修正しながら自律的に作業できます。

> [!NOTE]
> エージェントモードは IDE 内で素早いフィードバックサイクルを提供します。cloud agent は Issue と pull request を通じて非同期にチームメンバーとして作業するため、用途が異なります。

この演習では、次の方法を学びます。

- Copilot エージェントモードがプロジェクトを調査し、関連ファイルを特定して連携した変更を行う方法。
- UI とデータ層にまたがる機能を実装する方法。
- マージ前に Copilot が生成した変更とテストをレビューする方法。

## シナリオ

ゲーム数が増えるため、利用者がカテゴリと出版社でフィルターできるようにします。前の演習で publishers ヘルパーを追加したため、エージェントモードで残りのデータ層、UI、テストを完成させます。

## Tailspin Toys Web サイトを実行する

変更前にサイトの現在の動作を確認します。

1. 前の演習後は `main` に戻っているはずなので、Codespace を開きます。
2. 新しいターミナルを開き、フィルター作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. 開発サーバーを開始します。

   ```bash
   npm run dev
   ```

4. ターミナルに表示された `http://localhost:4321` を開きます。Codespace の場合、この URL は `https://<codespace-name>-4321.app.github.dev/` にリダイレクトされる場合があります。

> [!NOTE]
> localhost リンクをブラウザーで開くためのダイアログが表示された場合は、閉じてターミナルのリンクを選択してください。

## Copilot でバックログを確認する

1. Copilot Chat のエージェントドロップダウンから **Agent** を選択します。
2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> LLM の結果は確率的なため、ワークショップで示した出張と異なる提案が得られる場合があります。これは想定された動作です。

3. GitHub リポジトリのバックログと優先順位付けを Copilot に依頼します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. コマンドを実行して Issue 一覧を確認し、生成された優先順位をレビューします。

## 指示ファイルを確認する

1. `.github/instructions/ui.instructions.md` を開きます。
2. アーキテクチャ、コンポーネント設計、テスト容易性、アクセシビリティに関するガイダンスを確認します。
3. Astro、Tailwind CSS、Drizzle などのファイル種別ごとの指示へのリンクを確認します。

指示ファイルはほかの指示ファイルやプロジェクト内ファイルを参照できるため、複雑なガイダンスを再利用可能な小さな単位に分割できます。

## フィルター機能を実装する

フィルター機能の完了には、少なくとも次の3つの更新が必要です。

- データ層のフィルター処理を追加または改善する。
- フィルター動作のテストを追加または更新する。
- ゲーム一覧ページにフィルター UI を追加する。

すべてのテストはマージ前に成功させる必要があります。

1. Copilot Chat で **Add Context**、**Instructions** を選択し、`ui` 指示ファイルを追加します。
2. エージェントドロップダウンで **Agent** が選択されていることを確認します。
3. バックログの関連 Issue に基づいて機能を実装するよう依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

4. Copilot がプロジェクトを調査し、データ層、UI、テストを特定して変更を開始するのを確認します。
5. テスト実行の確認が表示されたら、**Continue** を選択します。
6. テストが失敗しても Copilot はコードとテストを往復して修正する場合があります。
7. 生成されたコードを確認し、問題がないことを確認します。
8. 問題がなければブラウザーでフィルター機能を確認し、Copilot Chat の **Keep** を選択します。

> [!CAUTION]
> Copilot またはほかの AI ツールが生成したコードは、必ずレビューする必要があります。

## まとめと次のステップ

この演習では、GitHub Copilot エージェントモードを使って Tailspin Toys サイトにフィルター機能を追加しました。

- エージェントモードがプロジェクトを調査し、関連ファイルを特定して連携した変更を行う方法。
- UI とデータ層にまたがる機能を実装する方法。
- マージ前に生成された変更とテストをレビューする方法。

次に、[Playwright MCP サーバーで機能をテスト][next-lesson]し、pull request を作成します。

### ボーナス演習 - ページネーションを実装する

ゲーム一覧が増える場合はページネーションが必要になります。この演習で学んだ方法を使って、Copilot にページネーションを実装するよう依頼します。

- 既存の指示ファイルを含め、プロジェクトのベストプラクティスに従います。
- ページサイズを利用者が選択できるか、固定するかを決定します。
- 必要な要件をプロンプトに明記します。
- 必要に応じて Copilot と改善を繰り返します。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
