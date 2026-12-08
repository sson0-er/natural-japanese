---
name: tech-doc-ja
description: Use when writing or editing Japanese technical documentation - READMEs, design docs, API specs, runbooks, internal wikis, code comments in Japanese - or when a Japanese doc reads like marketing copy, buries how to run the thing, or narrates obvious code.
---

# Technical Documentation in Japanese

A technical document is good when a developer can tell, within a minute, what the thing does, how to run it, and where it breaks. Write facts and runnable examples; leave out persuasion.

Apply the natural-japanese skill's phrasing rules as well. This skill adds the document-level rules.

## What a README contains, in order

1. **One or two sentences defining it**: 「〇〇を△△するCLIツールです。」 No background story, no tagline.
2. **Requirements**: runtime versions, required env vars, OS limitations.
3. **Install** as a code block.
4. **Minimal working example**: the shortest command or code that produces a visible result.
5. **Options / API**: a table when there are 3+ items.
6. **Behavior a user must know to avoid surprises**: exit codes, side effects, defaults, error cases.
7. **Limitations**: what it does not handle and why.

Omit any section that has no content. Design docs and specs follow the same idea: state the decision and its constraints first, then the details.

## Write facts, not evaluations

| Marketing / vague | Factual |
| :--- | :--- |
| このライブラリは非同期処理をエレガントに扱うことを可能にします | 非同期処理のエラーハンドリングを簡潔に書くためのライブラリです |
| 以下のコマンドを実行することで、簡単にインストールすることができます | インストール: `npm install foo` |
| 設定ファイルを活用することで、柔軟な挙動のカスタマイズが可能です | `config.json` でタイムアウト時間とリトライ回数を変更できます |
| エラーが発生した場合は、適切な例外がスローされます | 通信に失敗すると `TimeoutError` を投げます |
| 高いパフォーマンスを発揮します | 10万行のCSVを約2秒で処理します（M2 Mac, Node 22） |

Phrases with no information to delete or replace with a measurable fact: 「次世代の」「シームレスな統合」「究極の」「開発体験を劇的に向上」「直感的なUI」「柔軟なカスタマイズ」「高いパフォーマンス」.

## Explanations of code

- Explain *why* a behavior exists and how edge cases are handled. Do not translate function or parameter names into Japanese sentences (「`getUser` 関数はユーザーを取得します」).
- If a fact is unknown (output format, error codes not given), leave it out or mark it as TODO; do not invent plausible details.

## Style

- Match the existing document's register: です・ます for READMEs and guides, だ・である for specs and design docs. Do not mix within one document.
- Keep established katakana/English terms: レンダリング, マイグレーション, ビルド, デプロイ.
- No emoji in headings, no decorative badges beyond the ones the project already uses, no closing 「まとめ」 that repeats the document.
