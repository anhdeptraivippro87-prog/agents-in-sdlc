---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

cloud agent は非同期かつ自律的に動作しますが、割り当てたタスクを監視し、必要に応じて操作できることが重要です。GitHub.com の[agents ページ][agents-page]では、プルリクエストを持つすべてのエージェントタスクを確認し、実行中のセッションを操作できます。

このレッスンでは、次の作業を行います。

- agents ページで cloud agent のタスクを監視する
- 実行中のセッションに追加機能を要求する

## タスクを確認する

1. [Copilot agents ページ][agents-page]に移動します。
2. 割り当てたタスクと、Copilot が実行した操作を確認します。
3. 実行中のタスクを選択し、リポジトリのチェックアウト、環境の準備、MCP サーバーのセットアップ、タスクの実行などを確認します。
4. 右側のプルリクエストペインで、変更されたファイルを確認します。

## セッションを操作する

ハイコントラストモードに加えてライトモードも追加してもらいます。

1. ハイコントラストモードに関係するセッションを選択します。
2. セットアップが完了し、作業を開始するまでセッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け入れ、作業フローに反映することを確認します。

> [!NOTE]
> 表示される正確な手順は、Copilot の作業状況と採用した方法によって異なる場合があります。

## まとめと次のステップ

agents ページを使ってタスクを監視し、実行中のセッションに追加の要件を伝える方法を確認しました。次は [Copilot が作成したプルリクエストを反復改善][next-lesson]します。

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
