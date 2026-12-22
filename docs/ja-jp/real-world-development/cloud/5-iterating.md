---
title: "演習 5: GitHub Copilot の作業を改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加に関する複数のタスクで GitHub Copilot を利用しました。コードへのドキュメント追加、デザインチーム向けの関連ゲーム機能、ハイコントラストモードとライトモードを含むアクセシビリティ機能を依頼しました。コード変更を確認し、必要に応じて Copilot にフィードバックして改善を依頼します。

> [!NOTE]
> cloud agent はリポジトリへの読み取り権限と、コードに使用するブランチへの書き込み権限のみを持ちます。作業は隔離された GitHub Actions 環境で実行されます。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は監督なしで非同期に作業するため、安全性を確保する制約があります。

- Copilot に付与されるリポジトリ権限は読み取り専用です。書き込みは作業ブランチに限定されます。
- cloud agent は GitHub Actions 内で隔離されたエフェメラル環境を作成します。
- GitHub Actions ワークフローは実行前に人間の承認が必要です。
- 外部リソースへのアクセスは、MCP サーバーを含めデフォルトで制限されます。

詳細は [Copilot cloud agent ファイアウォールの設定][agent-firewall]を参照してください。

## 生成されたドキュメントをレビューする

GitHub Copilot cloud agent が生成した最初の pull request (PR)、コードへのドキュメント追加を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** を選択します。
3. **Add missing documentation** のようなタイトルの pull request を開きます。

> [!NOTE]
> Copilot が作業中の場合、pull request に **[WIP]** が表示されることがあります。完了するまで数分待ちます。

4. **Files changed** タブで変更を確認します。
5. 新しく作成された TSDoc ドキュメントコメント、TypeScript の規約、コメントヘッダーなどを確認します。変更内容はタスクごとに異なる場合があります。

## GitHub Copilot に変更を依頼する

pull request で Copilot に変更を依頼できます。コメントやコード行へのインラインコメントで **@copilot** をタグ付けすると、新しいセッションを開始して更新を行います。

依頼例は次のとおりです。

- 各コードファイルの先頭に目的を簡潔に説明するコメントヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc ドキュメントコメントを追加する。
- Astro アプリの構造を説明する README を作成する。

1. 生成されたドキュメントに対する変更をコメントで依頼し、**@copilot** をタグ付けします。
2. **View Session** を選択して Copilot の作業を確認します。
3. 更新が完了したら新しいコミットを確認し、**Files changed** タブで差分をレビューします。

納得できるまで改善を繰り返し、最終的にドラフトを ready にして `main` にマージします。

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue のために Copilot が生成した PR を確認します。

1. リポジトリの **Pull Requests** タブを開きます。
2. **Show related games on the game details page** のようなタイトルの PR を選択します。
3. **Files changed** タブで生成されたコードを確認します。
4. 問題がなければ、**Conversation** タブに戻ってワークフロー承認を確認します。
5. 承認待ちのワークフローがある場合は、**Approve and run workflows** を選択します。

  ![ワークフロー承認画面](../../../_images/shared-approve-workflows.png)

6. チェックが完了し、単一の Astro アプリのプロジェクトチェックが成功することを確認します。
7. 任意で Codespace のブランチを切り替えて、関連ゲーム機能を手動でテストできます。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が生成した関連ゲーム機能を確認しながら、表示件数やドキュメントコメントなどについて反復改善できます。

## アクセシビリティ機能をレビューする

アクセシビリティカスタムエージェントが実装した機能を確認します。この PR には、演習 3 のハイコントラストモードと、演習 4 のライトモードが含まれるはずです。

1. リポジトリに戻り、**Pull Requests** タブを開きます。
2. **Add high contrast mode to website** のようなタイトルの PR を選択します。
3. Copilot の作業が完了していない場合は、数分待ちます。
4. **Files changed** タブで実装を確認します。特に次の項目を確認してください。
   - モード切り替えのトグル UI。
   - ユーザー設定を保持するローカルストレージ。
   - ハイコントラストモードとライトモードの CSS またはスタイル。
   - アクセシビリティ属性（ARIA ラベル、キーボードナビゲーションなど）。
   - モード切り替えを管理する JavaScript または TypeScript。

5. 問題がなければ、ワークフロー承認を確認します。
6. 任意で Codespace でブランチを切り替え、アプリを起動してハイコントラストモードとライトモードをブラウザーでテストします。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

アクセシビリティに関する懸念や改善がある場合は、前の PR と同様にコメントで **@copilot** をタグ付けして更新を依頼できます。

## オプション演習 -委任を続ける

cloud agent は、実際のバックログ項目を任せることで効果を発揮します。リポジトリに追加の Issue を作成して Copilot に割り当ててみてください。

- ゲーム詳細ページにバッカー関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。これらのレッスンで次の作業を行いました。

- **カスタム指示ファイルを確認**し、cloud agent の結果への影響を理解しました。
- **Issue を Copilot cloud agent に割り当て**、環境セットアップ、計画、非同期実行を確認しました。
- **アクセシビリティ用カスタムエージェントを作成して使用**し、ハイコントラストモードとライトモードを追加しました。
- **Copilot エージェントページを Mission control として使用**し、アクセシビリティセッションを監視・操作しました。
- **cloud agent の pull request をレビューして改善**し、`@copilot` に変更を依頼してワークフローを承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。さらに学習する場合は、ほかのハーネスも利用できます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** - IDE 内で Copilot Chat のエージェントモードと MCP 統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)** - Plan モード、Autopilot モード、エージェントスキル、QA カスタムエージェント、Playwright MCP、Agent Merge、任意の `/delegate` を使ってターミナルから変更を提供します。

リポジトリで次のアイデアを試してください。

- リファクタリングまたはテストカバレッジの Issue を cloud agent に割り当てます。
- 別の領域向けにカスタムエージェントを作成します。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定します。

[previous-lesson]: ../4-managing-agents/
[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
