---
title: "演習 3 - エージェントモード: Plan と Autopilot"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

この演習では、フィルター機能に関する Issue を起点に、Plan モードで計画を立て、Autopilot モードで実装し、Interactive モードでレビューします。

## Issue を確認する

GitHub Issue の要件、範囲、受け入れ基準を確認します。Issue に、データレイヤー、UI、テストのどれが関係するかを整理します。

## Plan モードで計画する

Copilot CLI を Plan モードに切り替え、実装の方針を Issue に基づいて説明してもらいます。計画には次を含めます。

- 必要なファイル
- データアクセスの変更
- UI の変更
- テスト
- 検証手順

計画を確認し、要件や制約が欠けていないか修正します。

## Autopilot モードで実装する

計画を承認し、Autopilot モードで変更を適用します。Copilot がファイルを編集し、テストを実行し、エラーを修正する様子を確認します。

> [!NOTE]
> 自動実行中も差分とコマンドを確認してください。

## Interactive モードでレビューする

Interactive モードに切り替え、実装をレビューします。要件を満たしていない箇所や不要な変更があれば指摘し、修正を依頼します。

## 次のステップ

[演習 4 - カスタム指示][next-lesson]で、リポジトリの指示を確認・更新します。

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
