---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

カスタムエージェントは、アクセシビリティやセキュリティなど特定の領域に特化した指示を Copilot に提供します。

## アクセシビリティ エージェントを確認する

`.github/agents/accessibility.md` を開き、`name` と `description` の frontmatter、責務、ベストプラクティス、よくある問題を確認します。

> [!CAUTION]
> カスタムエージェントの frontmatter に `name` と `description` が必要です。

## Issue を作成する

次の要件で Issue を作成します。

```plaintext
We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
```

Copilot Chat または mission control で、アクセシビリティ カスタムエージェントを選択し、Issue の実装を依頼します。

## 変更をレビューする

- トグル UI
- ローカルストレージ
- ハイコントラストモードの CSS
- ARIA 属性とキーボード操作
- モード切り替えの JavaScript/TypeScript

を確認し、アクセシビリティと既存機能に問題がないことを確認します。

## まとめと次のステップ

アクセシビリティ専門のカスタムエージェントを使って変更を作成し、レビューしました。次は [エージェントセッションの管理][next-lesson]に進みます。

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
