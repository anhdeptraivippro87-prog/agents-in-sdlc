---
title: "演習 4 - カスタム指示で Copilot を誘導する"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[指示ファイル][instruction-files]は、プロジェクトの規約とコンテキストを Copilot に提供します。

## 指示を確認する

次のファイルを確認します。

- `.github/copilot-instructions.md`
- `.github/instructions/*.instructions.md`
- `applyTo` フィールドで、指示が適用されるファイル種別を確認する

## 指示を更新する

`.github/copilot-instructions.md` を開き、**Code formatting requirements** セクションに次を追加します。

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

変更をコミットし、フィルター作業にカスタム指示を適用します。

## 効果を確認する

同じフィルタータスクを再実行し、生成コードに TSDoc コメントやファイルヘッダーが追加されるか確認します。変更が要件を満たすか、コード規約に沿っているかをレビューします。

> [!CAUTION]
> Copilot の生成結果は確定的ではありません。指示に従う傾向を確認し、出力ごとに差分をレビューしてください。

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
