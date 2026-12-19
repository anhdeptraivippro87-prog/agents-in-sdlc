---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このワークショップでは、ドキュメントの追加、関連ゲーム機能、ハイコントラストモードやライトモードなどのアクセシビリティ機能を Copilot に依頼しました。生成されたコードを確認し、必要に応じてフィードバックを送ります。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は監督なしで非同期に作業するため、リポジトリへの読み取り権限と、作業用ブランチへの書き込み権限のみを持ちます。GitHub Actions 内の一時的な環境で実行され、ワークフローは人間の承認が必要です。[外部リソースへのアクセス][agent-firewall]は既定で制限されています。

## 生成されたドキュメントをレビューする

1. リポジトリで **Pull Requests** を開きます。
2. **Add missing documentation** に類似したタイトルのプルリクエストを開きます。
3. **Files changed** タブで変更を確認します。
4. TSDoc コメント、TypeScript の規約、ファイルヘッダーがカスタム指示に従っているか確認します。
5. ワークフロー承認が必要な場合は、**Approve and run workflows** を選択します。

レビュー後、**@copilot** に変更依頼をコメントして追加セッションを開始できます。

## 関連ゲーム機能をレビューする

**Show related games on the game details page** に類似したプルリクエストを開きます。生成されたコード、データアクセスヘルパー、テストを確認し、必要なワークフローを承認します。

必要に応じて Codespace でブランチを切り替え、次のコマンドで手動テストを実行します。

```bash
git fetch origin
git checkout <branch-name>
```

## アクセシビリティ機能をレビューする

**Add high contrast mode to website** に類似したプルリクエストを開きます。ハイコントラストモードとライトモードの切り替え UI、ローカルストレージ、CSS、アクセシビリティ属性、JavaScript/TypeScript の実装を確認します。

ブラウザーで両モードをテストし、ページ再読み込み後も設定が保持されることを確認します。

## 省略可能: Cloud agent に委任を続ける

- ゲーム詳細ページに支援者向けの関心登録フォームを作成する
- ゲーム一覧ページにページネーションを実装する
- データアクセスヘルパーに入力検証とエラー処理を追加する

## まとめ

Cloud agent コースでは、次の作業を完了しました。

- カスタム指示ファイルを確認した
- Issue を cloud agent に割り当て、非同期で実行させた
- アクセシビリティ用カスタムエージェントを作成して使用した
- agents ページでセッションを監視・操作した
- プルリクエストをレビューし、コメントで変更を依頼した

さらに詳しく学ぶには、[VS Code コース][vscode] または [CLI コース][cli] を参照してください。

[previous-lesson]: ../4-managing-agents/
[vscode]: ../../vscode/
[cli]: ../../cli/
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
