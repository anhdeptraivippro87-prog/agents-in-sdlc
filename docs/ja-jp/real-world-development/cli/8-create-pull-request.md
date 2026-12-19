---
title: "演習 8 - 機能のプルリクエストを作成してマージする"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルター変更全体をレビューし、プルリクエストを作成し、Agent Merge を使ってマージします。

## 完全な変更をレビューする

次を確認します。

- Issue の要件
- データアクセスと UI の実装
- テストカバレッジ
- カスタム指示とスキルの影響
- Playwright MCP と QA エージェントの検証結果

## プルリクエストを作成する

Copilot CLI または GitHub.com を使ってプルリクエストを作成します。タイトルと説明には、変更内容、テスト、関連 Issue を記載します。

## Agent Merge を使う

プルリクエストをレビューし、すべてのチェックが成功していることを確認してから Agent Merge を使用します。

> [!CAUTION]
> チェックが失敗している場合、または要件に対応していない場合は、マージせず修正を依頼してください。

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
