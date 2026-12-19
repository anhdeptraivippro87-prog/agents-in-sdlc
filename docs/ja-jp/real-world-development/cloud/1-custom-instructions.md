---
title: "演習 1 - カスタム指示（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に共有すべき背景情報がある場合は、そのコンテキストを利用可能にしてください。[指示ファイル][instruction-files] を使うと、このガイドを提供できます。

この演習では、次の作業を行います。

- リポジトリ全体のカスタム指示とパス指定の指示ファイルが、Copilot にプロジェクト固有のコンテキストとコーディング規約をどのように提供するかを確認する
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加する

> [!NOTE]
> VS Code コースや CLI コースと異なり、この演習では *before/after* プロンプトを実行しません。Copilot cloud agent は GitHub Issue で非同期に動作するため、リアルタイムで並べて影響を確認しにくいからです。指示ファイルの効果は、cloud agent が作成したプルリクエストをレビューするときに確認します。

## 指示ファイル

Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば、データ層では常に単体テストを用意し、UI はダークモードとモダンな外観にし、コードのドキュメントには TSDoc コメントを追加し、各ファイルの先頭にファイルの目的を説明するコメントブロックを追加します。

### カスタム指示

リポジトリ全体または特定のファイル種別に対して、コーディング規約、ライブラリ、ドキュメント標準などのコンテキストを提供できます。指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリ内のすべてのリクエストで Copilot に送られる、リポジトリレベルの指示ファイル
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル種別、タスクに適用するパススコープの指示ファイル

## プロジェクトのカスタム指示を確認する

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** の各セクションを確認します。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle、テストなどの指示ファイルを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドが `**/*.test.ts` などのファイルに適用されることを確認します。

## リポジトリ標準を追加する

`.github/copilot-instructions.md` の **Code formatting requirements** セクションを開き、次の Markdown を既存の規約の直下に追加します。

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

ファイルを保存し、ブランチを作成して変更をコミットします。

```bash
git checkout -b custom-instructions-cloud
git add .github/copilot-instructions.md
git commit -m "Add doc comment and file-header standards to copilot instructions"
git push -u origin custom-instructions-cloud
```

GitHub.com でプルリクエストを作成し、`main` にマージします。次の演習で割り当てる Issue を処理する際、cloud agent はこの指示を読み込みます。

## まとめと次のステップ

指示ファイルから Copilot がコンテキストを取得する仕組みを確認し、リポジトリ全体のドキュメント標準を追加しました。次は [Copilot cloud agent に Issue を割り当てます][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
