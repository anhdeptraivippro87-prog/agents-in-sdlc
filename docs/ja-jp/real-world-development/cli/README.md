---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Tailspin Toys の 2 件の変更をビルド、検証、提供しながら、Copilot CLI のモード、カスタマイズ、MCP ツール、プルリクエスト自動化を学びます。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** は、ターミナルで GitHub Copilot をエージェント型のコーディング アシスタントとして利用できるようにします。コードベースを探索し、コードを生成し、コマンドを実行し、外部ツールに接続できます。すべてコマンド ラインから行えるため、グラフィカル エディターに切り替えずに作業の流れを保てます。

このワークショップでは、1 つの連続した Tailspin Toys のワークフローを実行します。

1. GitHub Codespaces でプロジェクトを準備し、Copilot CLI をインストールして操作に慣れる
2. 星評価の変更を行い、ブラウザーで確認して、最初のプルリクエストを手動でマージする
3. フィルター Issue を起点に Plan モードで方法を定義し、Autopilot モードで構築し、Interactive モードでレビューする
4. リポジトリ指示を更新し、フィルターの作業に適用する
5. 既存の `quality-checks` スキルをカスタマイズし、プロジェクトのチェックを実行する
6. Playwright MCP サーバーを追加し、ブラウザーでフィルター動作を確認する
7. 品質保証（QA）カスタムエージェントを作成し、要件、カバレッジ、検証結果をレビューする
8. フィルター変更全体をレビューし、フィルター用プルリクエストを Agent Merge でマージする
9. コンテキスト、モデル、共有、任意の cloud agent 委任に役立つスラッシュコマンドを確認する

ワークショップでは、星評価とフィルターの 2 件のプルリクエストを作成します。フィルターと品質のワークフローは、作業内容を引き継げるように 1 つの会話とブランチで進めます。

## レッスン

| レッスン | トピック | 説明 |
| ------ | ----- | ----------- |
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成する |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証し、操作に慣れる |
| [2. 星評価を追加する][ex2] | 最初の変更 | 既存の評価と null のフォールバックを表示し、最初のプルリクエストをマージする |
| [3. エージェントモード][ex3] | エージェントモード | Issue から機能を計画し、Autopilot で構築し、Interactive でレビューする |
| [4. カスタム指示で Copilot を誘導する][ex4] | コンテキスト | 指示を確認・更新し、フィルター作業に適用する |
| [5. quality-checks スキルをカスタマイズして使う][ex5] | 繰り返しチェック | 既存スキルを確認し、レポート形式を変更してプロジェクトチェックを実行する |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザー観察 | CLI に MCP を設定し、フィルター動作を確認する |
| [7. QA エージェントを作成して使う][ex7] | 要件とカバレッジ | 専門プロファイルを作成・選択し、最終的な検証結果を収集する |
| [8. 機能のプルリクエストを作成してマージする][ex8] | レビューとマージ | 変更全体をレビューし、プルリクエストを作成して Agent Merge を使う |
| [9. Copilot CLI のスラッシュコマンド][ex9] | CLI 機能 | コンテキスト、モデル、共有、任意の cloud agent 委任を確認する |
| [10. まとめと次のステップ][ex10] | 概要 | ワークフロー、再利用可能なカスタマイズ、追加リソースを確認する |
| [省略可能: Foundry を組み込む][foundry] | ホスト型エージェント | モデルを準備し、カタログに基づくエージェントをデプロイして Web サイトに接続する |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] ターミナル / コマンド ライン操作の基本的な知識
- [ ] インストール済みで設定済みの Git

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、code review、Copilot CLI の機能が含まれているため、すべての harness を完了できます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を有効にしていることを確認してください。

## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
