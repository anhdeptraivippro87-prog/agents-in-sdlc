---
title: "GitHub Copilot cloud agent"
slug: ja-jp/real-world-development/cloud
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot cloud agent][cloud-agent]** を使うと、GitHub Copilot がクラウドで非同期に作業できます。GitHub で作業を割り当てると、cloud agent がバックグラウンドでリポジトリを調査し、変更を行い、プルリクエストを作成します。あなたは他の作業を続けられます。

演習では、cloud agent が従うカスタム指示を追加し、GitHub Issue を割り当てて実装させます。カスタムエージェントで作業方法を整え、agents ダッシュボードでセッションを監視・調整し、プルリクエストをレビューして結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成する |
| [1. カスタム指示][ex1] | コンテキスト | cloud agent が従うカスタム指示を追加する |
| [2. Cloud Agent][ex2] | 非同期エージェント | Copilot cloud agent に Issue を割り当てる |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントを確認して使用する |
| [4. エージェントの管理][ex4] | 監視 | エージェントセッションを監視し、操作する |
| [5. 反復改善][ex5] | レビュー | プルリクエストをレビューし、Copilot の作業を反復改善して次のステップを選ぶ |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかのプランがある GitHub アカウント
- [ ] アカウントまたは Organization で Copilot cloud agent が有効になっていること

> [!TIP]
> 有料プランをお持ちでない場合、認証済みの学生は [GitHub Education][student-plan] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれます。

> [!NOTE]
> Cloud agent は **Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Free を除くすべてのプランで利用可能です。Copilot Business または Enterprise の場合、管理者が Organization に対して有効化する必要があります。

> [!NOTE]
> このコースでは MCP は扱いません。Copilot と MCP サーバーを使用するには、[CLI コース][cli] または [VS Code コース][vscode] を参照してください。

## 始める

**[演習 0: 前提条件から始める →][ex0]**

[cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[student-plan]: https://github.com/education/students
[cli]: ../cli/
[vscode]: ../vscode/
[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
