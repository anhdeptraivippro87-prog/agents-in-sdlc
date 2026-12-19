---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を始める前に、Tailspin Toys リポジトリのコピーを作成し、作業用の [Codespace][codespaces] を準備し、エディターで GitHub Copilot Chat が利用できることを確認します。

## ラボリポジトリをセットアップする

[テンプレートリポジトリ][template-repository]から、自分のコピーを作成します。

1. 新しいブラウザーウィンドウで [Tailspin Toys template][tailspin-template] を開きます。
2. **Use this template** を選択し、**Create a new repository** を選択してリポジトリを作成します。

   ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. イベント主催者の指示に従うか、GitHub Copilot にアクセスできる Organization にリポジトリを作成します。

   ![リポジトリテンプレートの設定](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリパス（**organization-or-user-name/repository-name**）をメモします。

> [!NOTE]
> **バックログは準備済みです**
>
> テンプレートからリポジトリを作成すると、GitHub Issue のバックログが自動的に作成されます。このワークショップでは、その Issue を使用します。

## Codespace を作成する

1. 新しく作成したリポジトリへ移動します。
2. 緑色の **Code** ボタンを選択します。

   ![Code ボタンを選択](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンで新しい Codespace を作成します。

   ![Codespace を作成](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> 後の演習で Codespace に戻ります。ブラウザーのタブを開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers]で実行できます。どちらでも必要な前提環境が揃います。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、プロンプトが表示されたら **Reopen in Container** を選択します。

## GitHub Copilot Chat とエージェントモードを使う

GitHub Codespace を使用している場合、GitHub Copilot Chat 拡張機能は通常インストール済みです。

1. Codespace に戻ります。
2. エディター右側に Copilot Chat が表示されていない場合、上部の **Copilot Chat** アイコンを選択します。
3. Copilot Chat ウィンドウに "Hello world" と入力して送信し、Copilot Chat が有効になっていることを確認します。
4. 認証が必要な場合は、GitHub アカウントへのサインインを行います。

## まとめ

ラボリポジトリと Codespace を作成し、Copilot Chat を使える状態にしました。

## 次のステップ

[演習 1 - カスタム指示][next-lesson]で、Copilot にプロジェクトの規約を教えます。

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[next-lesson]: ../1-custom-instructions/
