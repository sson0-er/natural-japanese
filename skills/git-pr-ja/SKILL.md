---
name: git-pr-ja
description: Use when writing commit messages or pull request titles and descriptions in Japanese, or when a Japanese commit/PR reads like an AI template - polite past-tense subjects (〜しました), vague subjects (バグを修正), empty template headings, or a file-by-file list of the diff.
---

# Japanese Commit Messages and Pull Requests

A commit or PR is read by a reviewer today and by someone running `git blame` a year from now. Both can already see the diff; what they need from the text is *why* the change was made and what to check.

Apply the natural-japanese skill's phrasing rules as well.

## Language

- If the repository's recent commits (`git log --oneline -20`) or a commitlint / CONTRIBUTING rule use English, write in English and follow that convention instead of this skill's Japanese format.
- If the user's instructions (CLAUDE.md, AGENTS.md, Kiro steering files, etc.) set a commit language, follow them.
- Otherwise write in Japanese as below.

## Commit message

```
<type>[(scope)][!]: <subject>

[body: why the change was needed, constraints, rejected alternatives]

[footer: Closes #123 / BREAKING CHANGE: ...]
```

- **type**: `feat` `fix` `docs` `style` `refactor` `perf` `test` `build` `ci` `chore`
- **scope**: only when it clarifies the affected area (`feat(auth): ...`).
- **subject**: about 50 characters or fewer, ending in a noun (体言止め) or plain form (〜を追加 / 〜を修正 / 〜にする). Never 「〜しました」「〜を行いました」. Say what changed, not just that something changed.
- **`!` and `BREAKING CHANGE:`**: for breaking changes; put migration steps in the footer.
- **body**: the cause and the reason for this approach. Skip it when the subject is enough.

| Avoid | Write |
| :--- | :--- |
| `fix: ログイン機能のバグを修正しました` | `fix(auth): トークン期限切れ時にログイン画面へリダイレクトされない問題を修正` |
| `refactor: コードを改善し可読性を向上` | `refactor: ユーザー取得処理の重複を共通関数に抽出` |
| `feat: 新しい検索機能を追加しました` | `feat(search): 記事一覧にタグでの絞り込みを追加` |
| `chore: パッケージを更新しました` | `build(deps): Next.jsを15.2に更新` |

## PR title

Same as a commit subject. For a single-commit PR, reuse it.

## PR description

The description has these parts, in this order, and only the parts that have content:

1. **Why** (1–3 sentences): the problem and its cause, with the issue link (`Closes #482`).
2. **What changed, at the level of decisions**: the approach and anything non-obvious (a new index, a migration, a changed default). Not one line per file; the Files Changed tab already shows that.
3. **Verification**: what was actually run and its result. Do not list tests that were not reported as run.
4. **Review notes** (optional): risky spots, deployment steps, open questions.

A small PR is 2–5 lines without headings. Use headings (`## 背景` `## 変更内容` `## 確認したこと`) only when there are 3 or more parts with several lines each.

### Example

Avoid:

> ## 概要
> このPRでは、検索機能のパフォーマンスを大幅に向上させるための最適化を実施しました。
> ## 変更点
> - `SearchInput.tsx`: デバウンス処理を追加しました。
> - `useSearch.ts`: キャッシュ機構を導入しました。
> ## 影響範囲
> 検索画面全体に影響がありますが、既存の機能はシームレスに動作します。

Write:

> ## 背景
> 検索ボックスに入力するたびにAPIを呼んでおり、サーバー負荷と表示のちらつきが起きていた（#123）。
>
> ## 変更内容
> - 入力に300msのデバウンスを入れた
> - 同じクエリの結果をメモリにキャッシュし、再検索時はAPIを呼ばない
>
> ## 確認したこと
> - 連続入力しても、最後の入力から300ms後に1回だけリクエストが飛ぶ
> - 既存の単体テストがすべて通る
