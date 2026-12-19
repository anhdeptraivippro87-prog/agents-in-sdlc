---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

[カスタムエージェント][custom-agents-concept] は、開発ワークフロー内の特定のタスクや領域に特化した AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを配置すると、アクセシビリティ、セキュリティ、テストなどの専門知識を Copilot に提供できます。

カスタムエージェントは、プロジェクトの `.github/agents` またはグローバルな `~/.copilot/agents` に定義します。各ファイルには、少なくとも `name` と `description` を含む YAML フrontmatter と、動作を定義する Markdown プロンプトを記述します。

カスタムエージェントと[エージェントスキル][agent-skills-concept]の関係は、カスタムエージェントが作業者、スキルがツールに相当します。カスタムエージェントはスキルや他のエージェントを使って作業を進めます。

> [!NOTE]
> カスタムエージェントに唯一の正解はありません。環境やシナリオに合う形になるまでテストと反復を行ってください。

この演習では、次の内容を確認します。

- カスタムエージェントの定義方法
- カスタムエージェントにタスクを割り当てる方法

## シナリオ

Tailspin Toys は、視覚的な能力や設定に関係なく、すべてのユーザーがサイトを利用できるようにします。現在のダークテーマはコントラスト不足のため読みづらいというフィードバックがあります。デザインチームは、ユーザーが切り替えられるハイコントラストモードを求めています。アクセシビリティは重要な要件なので、カスタムエージェントを使って実装します。

## アクセシビリティ カスタムエージェントを確認する

リポジトリには、アクセシビリティ用のカスタムエージェントが用意されています。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。
3. ファイルの内容を確認し、アクセシブルな Web サイトを実装する際の責務、ベストプラクティス、HTML/CSS/JavaScript の例、よくある問題を確認します。

> [!CAUTION]
> カスタムエージェントの frontmatter に `name` と `description` が必要です。

## Issue を作成して割り当てる

1. リポジトリの **Issues** を開きます。
2. **New issue** を選択し、タイトルを `Add high contrast mode to website` にします。
3. 説明欄に次の内容を設定します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

4. Issue を作成し、**Assign to Copilot** を選択します。
5. カスタムエージェントの一覧から **Accessibility agent** を選択します。
6. **Assign** を選択します。

Copilot がバックグラウンドでタスクを実行します。

## まとめと次のステップ

カスタムエージェントは、チームの専門知識と標準を再利用可能な形で Copilot に提供できます。次は [エージェントセッションの監視と操作][next-lesson] に進みます。

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
