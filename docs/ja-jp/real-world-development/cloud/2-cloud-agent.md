---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債や未解決のセキュリティ問題、古いコード、実装に時間が必要な機能リクエストは、どの組織でも発生します。GitHub Copilot cloud agent は、コード更新や機能追加などのタスクを自律的に実行し、完了後にレビュー可能なドラフトプルリクエストを作成できます。

この演習では、次の内容を確認します。

- コード生成用の環境をカスタマイズする
- 操作を安全に実行する
- Issue のスコープを明確にすることが重要な理由
- Copilot に Issue を割り当てる方法

## シナリオ

Tailspin Toys の最初の実装では、ドキュメントが不足しています。すべてのエクスポートされた関数に TSDoc コメントを追加することを目標にします。

また、デザインチームはゲームの詳細ページに関連ゲームを表示し、ユーザーがブラウズを続けられるようにしたいと考えています。まずは UX の受け入れテストに使える実装を依頼します。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent][copilot-agents] はバックグラウンドでタスクを実行し、ドラフトプルリクエストを作成します。[GitHub Issue を Copilot に割り当てる][assign-issue]と、Copilot は作業を開始し、セッションの進行状況を確認できるようになります。

## タスクのスコープを明確にする

タスクを明確に定義することが重要です。[Copilot cloud agent のベストプラクティス][cloud-agent-best-practices]を確認し、開発者がペアプログラマーに依頼するのと同じくらい具体的に要件を説明してください。

## カスタム指示の影響を確認する

リポジトリの `.github/copilot-instructions.md` と `.github/instructions/unit-tests.instructions.md` を確認します。Issue に Copilot を割り当てた後、生成されたプルリクエストに TSDoc コメント、TypeScript の規約、ファイルヘッダーが反映されているか確認します。

## 開発環境を確認する

cloud agent は [GitHub Actions][github-actions] を使って作業環境を構築します。`.github/workflows/copilot-setup-steps.yml` は、作業前に Node.js、依存関係、Playwright、データベースを準備します。

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
```

## ドキュメントの Issue を作成する

1. GitHub.com のリポジトリで **Issues** を開きます。
2. **New issue** を選択します。
3. タイトルを `Code lacks documentation` にします。
4. 説明欄に次の内容を設定します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

5. Issue を作成し、**Assign to Copilot** を選択して Copilot に割り当てます。

> [!CAUTION]
> セッションの開始と環境準備には数分かかる場合があります。

## 関連ゲームのセクションを追加する

ゲーム詳細ページに関連ゲームを表示する Issue を作成します。

1. タイトルを `Show related games on the game details page` にします。
2. 説明欄には、同じカテゴリの他のゲームを返す `src/lib/` のデータアクセスヘルパーを追加し、ページに「Related games」セクションを表示し、関連ゲームがない場合を処理し、単体テストを作成し、PR 作成前にすべてのテストを通すことを記述します。
3. Issue を作成し、**Assign to Copilot** を選択します。

cloud agent は作業をバックグラウンドで進めます。完了後はプルリクエストを確認できます。

## まとめと次のステップ

Copilot cloud agent を使って、技術的負債や新機能を非同期に処理する方法を確認しました。次は [カスタムエージェント][next-lesson] を作成して、作業を専門化します。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
