---
title: "演習 1 - カスタム指示（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。[指示ファイル][instruction-files] を使うと、プロジェクト固有の規約やコード生成のガイドを Copilot に提供できます。

この演習では、次の作業を行います。

- リポジトリカスタム指示とパススコープの指示ファイルを確認する
- 現在の指示を使って、フィルター用の publishers ヘルパーを生成する
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加する
- 同じプロンプトを再実行し、生成コードへの影響を確認する
- 指示の更新と helper を `main` にコミットする

> [!CAUTION]
> 生成コードは設定した規約と完全には一致しない場合があります。Copilot は確定的ではありません。この演習の目的は、指示更新後に動作がどう変わる傾向を示すことです。

## 指示ファイル

Tailspin Toys には、データ層では単体テストを必須とする、UI はダークモードにする、TSDoc コメントを追加する、ファイル先頭に目的を説明するコメントブロックを追加するなどの規約があります。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリ全体のプロジェクトレベル情報
- `.github/instructions/*.instructions.md`: 特定の言語やファイル種別に適用するパススコープの指示

## カスタム指示ファイルを確認する

1. `.github/copilot-instructions.md` を開きます。
2. **Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。
3. `.github/instructions` フォルダーを開きます。
4. `.github/instructions/unit-tests.instructions.md` の `applyTo` フィールドを確認します。
5. `.github/instructions/drizzle.instructions.md` を確認します。

## 指示を更新する前に Copilot Chat を使う

1. VS Code の Copilot Chat を開き、新しいチャットを作成します。
2. `src/lib/publishers.ts` を開きます。
3. エージェントピッカーから **Agent** を選択します。
4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

## リポジトリ標準を追加する

`.github/copilot-instructions.md` の **Code formatting requirements** セクションを開き、次を追加します。

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

ファイルを保存します。

## 同じプロンプトを再実行する

新しいチャットを開始し、同じプロンプトを再度送信します。生成されたファイルにファイルヘッダーと TSDoc コメントが追加されることを確認します。

## コミットしてプルリクエストを作成する

```bash
git add .github/copilot-instructions.md src/lib/publishers.ts
git commit -m "Add doc comment standards and publishers helper foundation"
git push -u origin custom-instructions
```

GitHub tools を使って、指示更新に関連する Issue を検索し、現在のブランチからプルリクエストを作成してマージします。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
