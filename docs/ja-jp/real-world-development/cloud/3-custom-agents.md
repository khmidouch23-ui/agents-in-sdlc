---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

[カスタムエージェント][custom-agents-concept]を使用すると、開発ワークフローで特定のタスクや領域に合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを追加し、集中した指示、ベストプラクティス、コーディングパターン、ドメイン固有の知識を Copilot に提供できます。アクセシビリティエージェント、セキュリティエージェント、テストエージェントなど、チームの専門知識を再利用可能なエージェントとして定義できます。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダーまたは `~/.copilot/agents` の Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門知識、指示を定義する Markdown プロンプトがあります。

### カスタムエージェントとエージェントスキルの違い

カスタムエージェントと[エージェントスキル][agent-skills-concept]はどちらも Markdown ファイルで定義し、AI の操作方法を指定します。シンプルに分けると、**カスタムエージェント**は作業者、**スキル**はツールです。

> [!NOTE]
> カスタムエージェントの正解となる1つの作成方法はありません。環境やシナリオに合う形になるまでテストと改善を繰り返してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚的な能力や設定にかかわらず、すべての利用者がクラウドファンディングプラットフォームにアクセスできるよう取り組んでいます。現在のダークテーマは、テキストと背景のコントラストが不足して読みにくいというフィードバックが寄せられています。デザインチームは、利用者がオン・オフを切り替えられるハイコントラストモードの実装を依頼しています。

アクセシビリティは重要な要件であるため、カスタムエージェントを使って機能を生成します。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントがすでに作成されています。内容を確認して、Copilot をどのようにガイドするかを理解します。

1. Codespace を開き、`.github/agents/accessibility.md` を確認します。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントでは、`name` と `description` を含む frontmatter が必須です。

3. 次の項目を確認します。
   - アクセシブルな Web サイトを生成する際の主要な責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と問題。

## Issue を作成して割り当てる

Mission control は、環境内のすべてのエージェントで作業するための中心的な場所です。タスクを Copilot cloud agent に割り当て、進捗を監視し、作業を方向付けられます。まずハイコントラストモードを作成するタスクを割り当てます。

1. リポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** を `Add high contrast mode to website` に設定します。
6. **Description** を次のように設定します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. Issue を作成します。
8. 右側で **Assign to Copilot** を選択します。
9. カスタムエージェントの一覧から **Accessibility agent** を選択します。

    ![カスタムエージェントと Accessibility の強調表示を示す cloud agent 割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドでタスクを開始します。

## まとめと次のステップ

このレッスンでは、特定のタスクや領域に合わせた専門 AI アシスタントである GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。チームの専門知識と標準を再利用可能なエージェントに定義すると、Copilot をより効果的にガイドできます。

確認した概念は次のとおりです。

- カスタムエージェントの定義方法。
- タスクをカスタムエージェントに割り当てる方法。

Copilot がハイコントラストモードの実装を進めている間、Mission control から[エージェントセッションの監視と操作][next-lesson]に進みます。

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
