# natural-japanese

Claude Code が書く日本語から、英語の直訳調や LLM 特有の書き癖（中身のない形容詞、絵文字見出し、何でも箇条書きにする構成）を取り除く skill 集です。

## インストール

Claude Code で次を実行します。

```
/plugin marketplace add sson0-er/natural-japanese
/plugin install natural-japanese@natural-japanese
```

## 変わること

| skill なし | skill あり |
| :--- | :--- |
| この機能は設定の自動同期を可能にします | この機能を使うと設定が自動で同期されます |
| `fix: ログイン機能のバグを修正しました` | `fix(auth): トークン期限切れ時にログイン画面へリダイレクトされない問題を修正` |
| PR 説明に `auth.ts`: 〜を追加しました、とファイルごとの変更を並べる | 背景、判断のポイント、確認したことだけを書く |
| Slack 向けの説明が絵文字付きの見出しと10項目の箇条書きになる | 要点を2〜4個に絞った短い文章になる |

## 含まれる skill

| skill | 使われる場面 |
| :--- | :--- |
| `natural-japanese` | 日本語の文章全般（チャットの回答、説明、Slack、レビューコメント） |
| `tech-doc-ja` | README、設計書、API 仕様、社内 Wiki などの技術文書 |
| `git-pr-ja` | 日本語のコミットメッセージ（Conventional Commits）と PR のタイトル・説明文 |

どれも場面に応じて Claude が自動で読み込みます。明示的に呼び出す場合は `/natural-japanese:git-pr-ja` の形です。

`git-pr-ja` は、リポジトリの既存コミットや CLAUDE.md でコミットを英語で書くと決まっていれば、そちらに従います。

## 更新

```
/plugin marketplace update natural-japanese
/plugin update natural-japanese@natural-japanese
```

更新は Claude Code の再起動後に反映されます。
