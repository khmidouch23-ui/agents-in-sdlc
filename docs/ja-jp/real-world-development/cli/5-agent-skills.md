---
title: "レッスン 5 - quality-checks スキルのカスタマイズと使用"
description: "既存の quality-checks スキルを確認し、レポート形式をカスタマイズしてフィルター機能の検証に使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コード作成だけでなく、コードが動作することを検証し、instruction ファイルでコーディング標準に沿っていることを確認する必要があります。テスト、lint、継続的インテグレーション (CI) のほかの処理はどのように実行すればよいでしょうか。

このようなタスクには、**エージェントスキル**が適しています。スキルを使うと、テストや lint などの操作を Copilot が適切に実行する方法を伝えられます。

このレッスンでは、次の作業を行います。

- 既存の `quality-checks` スキルを確認します。
- 結果のレポート形式をカスタマイズします。
- スキルを再読み込みして実行します。

## シナリオ

Tailspin Toys は `quality-checks` スキルを使ってユニットテスト、lint、型チェックを実行します。チームは結果を読みやすくするため、レポートの改善を希望しています。

## 指示、スクリプト、リソース

エージェントスキルは、再利用可能なタスク指示、実行可能なスクリプト、補助リソースをまとめます。基本は、スキル名のフォルダーと、その中の `SKILL.md` Markdown ファイルです。`SKILL.md` の frontmatter にはスキルの名前と説明、概要、呼び出すべき状況が記載されています。フォルダーには、スキルが使用するスクリプトやリソースのサブフォルダーを含められます。

> [!NOTE]
> スキルに追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` スキルには、プロジェクトの既存コマンドを使用するため `SKILL.md` のみが含まれています。

スキルはプロジェクトの `.github/skills` フォルダーに配置すると、チームで共有・再利用できるリポジトリアセットになります。ユーザーのスキルフォルダーは `~/.copilot/skills`です。

## スキルを確認する

Tailspin Toys チームがユニットテスト、lint、型チェックを実行するために作成した `quality-checks` スキルを確認します。

1. Codespace に戻り、エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 冒頭の `name` と `description` を読みます。`description` は Copilot がスキルをいつ呼び出すかを判断するために使用されます。
3. 指示を読み、テストと lint の手順をスキルがどのように案内するか確認します。
4. スキルに **Results output formatting** セクションがまだないことに注目します。

## スキルを変更前に実行する

スキルは Copilot CLI から直接呼び出せるほか、自然言語でも呼び出せます。3種類のチェックをスキルに実行させます。

1. Interactive モードでフィルター会話に戻ります。
2. 次のプロンプトを使用します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後のレポートを確認します。

## レポートをカスタマイズする

実行した内容、成功または失敗、ツールが実際に報告した内容を示す、読みやすいレポートが必要です。スキルを更新して新しいレポートを作成します。

1. `.github/skills/quality-checks/SKILL.md` を開きます。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動保存されます。

## 更新したスキルを実行する

変更を保存したら、動作を確認します。Copilot CLI は会話を再起動せずに編集したスキルを再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 変更前と同じプロンプトを使用します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後のレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存のエージェントスキルをカスタマイズして使用しました。このレッスンでは、次の作業を行いました。

- ユニットテスト、lint、型チェック用の `quality-checks` スキルを確認しました。
- 結果のレポート形式をカスタマイズしました。
- スキルを再読み込みして実行しました。

この変更はフィルター機能の PR に含まれます。次は、[Playwright MCP サーバー経由][next-lesson]で Copilot がサイトを直接操作できるようにします。

## その他のスキル例

次のコミュニティ例は参考であり、追加のタスクではありません。

- [Agent Skills specification][skill-spec]
- [コントリビューションワークフロー: `make-repo-contribution`][contribution-example]
- [要件文書: `prd`][prd-example]
- [図とバンドルエクスポートスクリプト: `drawio`][drawio-example]
- [ブラウザーテスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
