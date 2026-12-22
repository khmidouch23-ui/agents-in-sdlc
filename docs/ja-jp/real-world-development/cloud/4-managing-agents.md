---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習では、ユーザー体験の改善と機能追加を目的に3つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視できることも重要です。GitHub.com の[エージェントページ][agents-page]などのツールを使うと、Mission control から pull request が開いているすべてのエージェントタスクを確認し、実行内容を調査し、進行中のセッションを操作できます。

このレッスンでは、次の作業を行います。

- エージェントページで cloud agent のタスクを監視します。
- 実行中のセッションを操作して追加機能を依頼します。

## シナリオ

ハイコントラストモードの作成をエージェントに依頼した後、チームはライトモードも追加した方がよいと判断しました。すでにサイトのスタイルと切り替え機能を更新しているため、ハイコントラストモードだけでなくライトモードも追加するようエージェントを操作します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認します。

1. [Copilot エージェントページ](https://github.com/copilot/agents)を開きます。
2. メインペインと左ペインのタスク一覧を確認します。割り当てたタスクには次のようなものが含まれます。
   - コードベースのドキュメント更新。
   - ゲームを変更する API の生成。
   - Web サイトへのハイコントラストモードの追加。
3. 実行中のタスクを1つ選択し、Copilot が実行した操作を確認します。次のような内容が含まれる場合があります。
   - リポジトリのコードをチェックアウトする。
   - Copilot の作業環境を作成する。
   - MCP サーバーをセットアップする。
   - 割り当てられたタスクを完了するための各ステップを実行する。

> [!NOTE]
> 表示されるステップは、Copilot の作業状態と選択したアプローチによって異なります。

4. 右側の pull request (PR) ペインも確認します。監視対象の PR と変更されたファイルを確認できます。

## cloud agent を操作する

ハイコントラストモードの作業中に、ライトモード切り替えも追加するよう Copilot に依頼します。

1. ハイコントラストモードの追加に関するセッションを選択します。Copilot が使用する名前と現在の作業状態によってタイトルは異なります。

    ![Mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を開始したことを示すまで数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを追加します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![操作ダイアログを表示した Copilot エージェントタスク](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> キーを押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業フローに反映することを確認します。

## Copilot の作業を完了させる

新しい要望は、現在進行中のステップが完了した後の作業フローに組み込まれます。Copilot に作業を完了させます。通常は数分かかるため、ここまでに学んだ内容を振り返るよい機会です。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視・操作するための中心的なハブである Copilot エージェントページを確認しました。Mission control では、進行中または完了したタスクを追跡し、作業をレビューし、実行中のタスクのスコープや追加ガイダンスを変更できます。

確認した概念は次のとおりです。

- Mission control とエージェントページで cloud agent のタスクを監視する。
- 実行中のセッションを操作して追加機能を依頼する。

Copilot がアクセシビリティ機能の実装を完了したら、[Copilot が作成した pull request の改善][next-lesson]に進みます。

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
