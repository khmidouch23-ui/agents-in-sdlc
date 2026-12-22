---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code 演習を始める前に、必要な環境を準備します。Tailspin Toys リポジトリの自分用コピーを作成し、作業用の [Codespace][codespaces] を起動して、エディターで GitHub Copilot Chat が動作することを確認します。

## ラボリポジトリをセットアップする

作業で使用するコードのコピーを作成するには、[テンプレート][template-repository]からインスタンスを作成します。

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. ラボリポジトリページの **Use this template** を選択し、**Create a new repository** を選択します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの演習を行う場合は、メンターから提供された手順に従います。それ以外の場合は、GitHub Copilot を利用できる組織で新しいリポジトリを作成できます。

    ![リポジトリテンプレートの設定を入力](../../../_images/ex0-repository-settings.png)

4. 後で参照するリポジトリパス（**organization-or-user-name/repository-name**）をメモします。

> [!NOTE]
> **バックログは準備済みです**
>
> テンプレートからリポジトリを作成すると、GitHub Issue のバックログも自動的に作成されます。このワークショップではそれらを使用します。Issue を手動で登録する必要はありません。

## Codespace を作成する

[GitHub Codespaces][codespaces] はブラウザーでコードを作成、実行、デバッグできるクラウド開発環境です。

1. 作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンで新しい Codespace を作成します。

    ![新しい Codespace を作成](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> 後の演習でこの Codespace を再び使用します。今はブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers]で実行できます。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、求められたら **Reopen in Container** を選択してください。

## GitHub Copilot Chat とエージェントモードを使用する

GitHub Copilot Chat エージェントモードを利用するには、IDE に GitHub Copilot Chat 拡張機能が必要です。GitHub Codespace を使用している場合は、通常すでにインストールされています。

> [!TIP]
> 拡張機能がインストールされていない場合は、[Visual Studio Code Marketplace][copilot-chat-extension]からインストールするか、拡張機能ビューで **GitHub Copilot Chat** を検索して **Install** を選択します。

1. Codespace に戻ります。
2. エディターの右側に Copilot Chat が表示されていない場合は、Codespace 上部の **Copilot Chat** アイコンを選択します。
3. Copilot Chat ウィンドウに「Hello world」などのメッセージを入力し、Enter キーを押します。
4. 認証が必要な場合は、GitHub アカウントへのサインイン手順に従います。

    ![Copilot Chat の認証プロンプト例](../../../_images/ex1-copilot-authentication.png)

認証後、Copilot Chat ウィンドウが表示されます。

## まとめ

ラボリポジトリのコピーを作成し、コードの作成に使用する Codespace と Copilot Chat を準備できました。

## 次のステップ

Copilot にプロジェクトの規約を学習させます。[演習 1: カスタム指示][next-lesson]に進んでください。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
