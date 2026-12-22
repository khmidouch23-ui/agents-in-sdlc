---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

[カスタムエージェント][custom-agents-concept]を使用すると、開発ワークフローで特定のタスクや領域に合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを定義すると、Copilot に集中した指示、ベストプラクティス、コーディングパターン、ドメイン固有の知識を提供できます。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダーまたは `~/.copilot/agents` の Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、エージェントの動作を定義する Markdown プロンプトがあります。

> [!NOTE]
> カスタムエージェントの正解となる1つの作成方法はありません。環境やシナリオに合う形になるまでテストと改善を繰り返してください。

## シナリオ

Tailspin Toys は、視覚的な能力や設定にかかわらず、すべての利用者がプラットフォームにアクセスできるよう取り組んでいます。現在のダークテーマはコントラスト不足で読みにくいというフィードバックが寄せられています。デザインチームは、利用者がオン・オフを切り替えられるハイコントラストモードの実装を依頼しています。

この演習では、次の作業を行います。

- 既存のアクセシビリティカスタムエージェントを確認します。
- Copilot Chat のアクセシビリティエージェントを使ってハイコントラストモードを実装します。

## アクセシビリティカスタムエージェントを確認する

1. 演習 3 のフィルター PR とは別のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. `.github/agents/accessibility.md` を開きます。
3. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントでは、`name` と `description` を含む frontmatter が必須です。

4. アクセシブルな Web サイトを生成する際の主要な責務、アクセシビリティのベストプラクティス、HTML/CSS/JavaScript のコード例、よくある落とし穴を確認します。

## Copilot Chat でカスタムエージェントを使用する

VS Code は、`.github/agents` に定義されたカスタムエージェントを Copilot Chat のエージェントドロップダウンに表示します。

> [!TIP]
> **Copilot Chat を開く**
>
> Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を開始します。

1. エージェントドロップダウンで **Agent** を選択します。
2. ドロップダウンから **Accessibility agent** を選択します。
3. 次のプロンプトを送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

4. Copilot Chat がコードベースを調査し、変更案を提示してプロジェクトファイルを編集します。
5. 各編集はチャット内にファイルパスと差分として表示され、**Files changed** インジケーターが更新されます。

> [!NOTE]
> 作業には数分かかる場合があります。Copilot は Astro コンポーネント、CSS、関連テストなどの既存ファイルを編集します。

## まとめと次のステップ

このレッスンでは、特定のタスクや領域に合わせた GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。チームの専門知識と標準を再利用可能なエージェントとして定義できます。

次に、[エージェントの作業を監視・操作][next-lesson]し、変更をレビューしてライトモードの切り替えを追加します。

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
