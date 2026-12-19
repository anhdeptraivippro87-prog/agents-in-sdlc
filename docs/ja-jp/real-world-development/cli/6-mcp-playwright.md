---
title: "演習 6 - Playwright MCP で機能を検証する"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

この演習では、Playwright Model Context Protocol（MCP）サーバーを CLI に設定し、ブラウザーでフィルター機能を確認します。

## Playwright MCP を追加する

Copilot CLI の MCP 設定で Playwright サーバーを有効にします。サーバーがブラウザー操作、ページナビゲーション、スクリーンショットなどのツールを提供することを確認します。

## ブラウザーでフィルターを確認する

Copilot に次の点をブラウザーで確認するよう依頼します。

- フィルター選択が結果を絞り込む
- 結果がない場合の表示が適切
- ページにエラーがない
- キーボード操作とアクセシビリティに重大な問題がない

実際のブラウザー観察を差分修正の根拠として使用します。

> [!NOTE]
> MCP サーバーへのアクセスには権限の確認が必要です。設定とツールの利用範囲を確認してください。

## 次のステップ

[演習 7 - QA エージェント][next-lesson]で、要件と検証結果をレビューします。

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
