---
title: "レッスン 4 - カスタム指示による Copilot のガイド"
description: "リポジトリ指示を確認し、ドキュメント標準を追加してフィルターコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使って作業する場合、コンテキストが重要です。[指示ファイル][instruction-files]には、どのコードを生成するかだけでなく、どのように構造化するかを記載します。フィルター機能を構築したため、Copilot が使用した指示を確認し、ドキュメント標準を追加してコードへ適用します。

このレッスンでは、次の作業を行います。

- リポジトリ指示とパス別の指示ファイルがエージェントに届く仕組みを確認します。
- 指示ファイルを更新してコーディング標準を適用します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys の開発ガイドラインには次の要件があります。

- コメントはコードの再説明ではなく、意図や分かりにくい判断を説明します。
- `db/` と `src/lib/` のエクスポート関数には、目的、引数、戻り値を TSDoc/JSDoc で記述し、`db` 引数がある場合はその注入可能性を示します。
- 再利用可能な Astro コンポーネントには `Props` の契約を記述し、関連コードの変更時にはコメントも最新に保ちます。
- 既存のフォーマットと lint ガイドラインを維持します。

## 指示ファイル

カスタム指示を使うと、コードスタイルや要件を Copilot に伝えられます。リポジトリ全体または特定のファイル種別に対して指示を作成できます。

指示ファイルには次の2種類があります。

- `.github/copilot-instructions.md`: リポジトリ全体のすべてのリクエストに適用される指示。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル種別、タスク向けの指示。

> [!NOTE]
> 指示形式とサポート状況は環境によって異なる場合があります。特定の形式に依存する前に、[カスタム指示サポート][custom-instructions-support]を確認してください。

## プロジェクトのカスタム指示ファイルを確認する

1. Codespace を開きます。
2. ターミナルではなくエディターで `.github/copilot-instructions.md` を開きます。
3. プロジェクト概要とコーディングガイドラインを確認します。
4. `.github/instructions` フォルダーを開き、Astro、Drizzle、テストなどの指示を確認します。
5. `.github/instructions/unit-tests.instructions.md` の `applyTo` フィールドを確認します。
6. `.github/instructions/drizzle.instructions.md` と、ほかの指示ファイルやプロジェクトファイルへのリンクを確認します。

指示セットを再利用可能な小さなファイルに分割し、Copilot が参照すべきプロジェクト内の例を指定できます。

## チームのガイドラインに合わせて指示を更新する

既存の指示は有用ですが、ギャップがあります。コアの `.github/copilot-instructions.md` を更新し、新しい TypeScript に TSDoc コメントを追加させます。

1. 約35行目付近の **Code formatting guidance** セクションを確認します。
2. 最後の箇条書きとして次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

## 更新したガイドラインを使用する

Copilot CLI は会話開始時にリポジトリ指示を読み取ります。フィルター会話を終了し、保存された会話を再開して新しい指示を読み込ませます。

1. `/exit`でフィルター会話を終了します。
2. `game-filters-cli` ブランチのリポジトリルートから会話を再開します。

   ```bash
   copilot --resume
   ```

3. フィルター会話を選択し、ブランチがチェックアウトされていることを確認します。
4. 更新したガイドラインを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

5. `/diff`で変更された TypeScript ファイルを確認し、新しい TSDoc コメントが正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が指示ファイルからコンテキストを取得する仕組みを確認し、新しい標準をフィルター機能へ適用しました。具体的には、次の作業を行いました。

- リポジトリ指示とパス別の指示ファイルがエージェントに届く仕組みを確認しました。
- コーディング標準を適用するよう指示ファイルを更新しました。
- 指示ファイルがコードに与える影響を確認しました。

次は、[再利用可能な quality-checks スキルをカスタマイズして実行][next-lesson]し、lint とテストを一貫して実行します。

## リソース

- [Copilot CLI 用のカスタム指示を追加する][instruction-files]
- [カスタム指示のサポート][custom-instructions-support]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Awesome Copilot - instruction ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
