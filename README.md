# natural-japanese

Claude Code に自然で簡潔な日本語を書かせるための skill 集です。英語からの直訳調、中身のない形容詞、絵文字見出し、何でも箇条書きにする癖など、LLM にありがちな書き方を抑えます。

## インストール

Claude Code で次を実行します。

```
/plugin marketplace add ssonoda-er/natural-japanese
/plugin install natural-japanese@natural-japanese
```

インストール後は Claude Code を再起動してください。

## 含まれる skill

| skill | 使われる場面 |
| :--- | :--- |
| `natural-japanese` | 日本語の文章全般（チャットの回答、説明、Slack、レビューコメント） |
| `tech-doc-ja` | README、設計書、API仕様、社内Wiki などの技術文書 |
| `git-pr-ja` | 日本語のコミットメッセージ（Conventional Commits）と PR のタイトル・説明文 |

どれも場面に応じて Claude が自動で読み込みます。明示的に使うときは `/natural-japanese:git-pr-ja` のように呼び出します。

`tech-doc-ja` と `git-pr-ja` は、`natural-japanese` の言い回しのルールを前提にしています。

`git-pr-ja` は、リポジトリの既存コミットや CLAUDE.md でコミットの言語が英語と決まっている場合、そちらに従います。

## 更新

```
/plugin marketplace update natural-japanese
```
