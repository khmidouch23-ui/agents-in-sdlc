---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を始める前に、必要な環境を準備します。Tailspin Toys リポジトリの自分用コピーを作成し、指示ファイルの編集と cloud agent の作業レビューに使用できる [Codespace][codespaces] を作成します。

## ラボリポジトリをセットアップする

作業で使用するコードのコピーを作成するには、[テンプレート][template-repository]からインスタンスを作成します。新しいリポジトリには演習に必要なファイルが含まれます。

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. ラボリポジトリページの **Use this template** を選択し、**Create a new repository** を選択して自分用コピーを作成します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの演習を行う場合は、メンターから提供された手順に従います。それ以外の場合は、GitHub Copilot を利用できる組織で新しいリポジトリを作成できます。

    ![リポジトリテンプレートの設定を入力](../../../_images/ex0-repository-settings.png)

4. 後で参照するため、作成したリポジトリパス（**organization-or-user-name/repository-name**）をメモします。

## Codespace を作成する

次に、Codespace を使って演習を進めます。[GitHub Codespaces][codespaces] は、ブラウザーでコードの作成、実行、デバッグを行えるクラウド開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする完全な IDE を利用できます。

1. 作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンで新しい Codespace を作成します。

    ![新しい Codespace を作成](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかる場合がありますが、サービスを手動でインストールする場合と比べると大幅に短縮できます。次の演習で使用するため、作成中はブラウザーのタブを開いたままにして構いません。

> [!CAUTION]
> 後の演習でこの Codespace を再び使用します。今はブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers]で実行できます。どちらも必要な前提ソフトウェアが事前に用意されます。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、求められたら **Reopen in Container** を選択してください。Codespace と同じ dev container を構築できます。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## まとめ

ラボリポジトリのコピーを作成し、Copilot cloud agent と作業するための Codespace の作成を開始できました。

## 次のステップ

cloud agent が従うカスタム指示を追加します。[演習 1: カスタム指示][next-lesson]に進んでください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使って開始する][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
