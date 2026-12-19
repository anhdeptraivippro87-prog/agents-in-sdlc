---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を始める前に、必要な環境を準備します。[Tailspin Toys リポジトリ][tailspin-template]のコピーを作成し、指示ファイルの編集と cloud agent の作業確認に使う [Codespace][codespaces] を起動します。

## ラボリポジトリをセットアップする

[テンプレートリポジトリ][template-repository]から、自分のリポジトリを作成します。

1. 新しいブラウザーウィンドウで [Tailspin Toys template][tailspin-template] を開きます。
2. ラボリポジトリのページで **Use this template** を選択し、**Create a new repository** を選択します。

   ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. イベントが GitHub または Microsoft によって主催されている場合は、メンターの指示に従います。それ以外の場合は、GitHub Copilot にアクセスできる Organization にリポジトリを作成します。

   ![リポジトリテンプレートの設定](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリパス（**organization-or-user-name/repository-name**）をメモします。

## Codespace を作成する

次に、演習を完了するための Codespace を作成します。[GitHub Codespaces][codespaces] はブラウザー上でコードを作成、実行、デバッグできるクラウド開発環境です。

1. 新しく作成したリポジトリへ移動します。
2. 緑色の **Code** ボタンを選択します。
3. **Codespaces** タブを選択し、**+** ボタンで新しい Codespace を作成します。

   ![Codespace を作成](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかります。作成中は GitHub Copilot のその他の機能を確認してかまいません。

> [!CAUTION]
> 後の演習で Codespace に戻ります。ブラウザーのタブを開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers]で実行できます。どちらも必要な前提環境を備えます。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、プロンプトが表示されたら **Reopen in Container** を選択します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## まとめ

ラボリポジトリと Codespace を作成し、Copilot cloud agent と並行して作業する準備ができました。

## 次のステップ

cloud agent が従うカスタム指示を追加します。[演習 1 - カスタム指示][next-lesson]に進んでください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces 入門][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
