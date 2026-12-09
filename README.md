# natural-japanese

Claude Code や Kiro が書く日本語から、英語の直訳調や LLM 特有の書き癖（中身のない形容詞、絵文字見出し、何でも箇条書きにする構成）を取り除く skill 集です。

## インストール

### Claude Code

Claude Code で次を実行します。

```
/plugin marketplace add sson0-er/natural-japanese
/plugin install natural-japanese@natural-japanese
```

### Kiro IDE

power として入れます。Powers パネルで **Add Custom Power** → **Import power from a repository URL** を選び、`https://github.com/sson0-er/natural-japanese` を入力して **Install** を押します。`main` ブランチの内容が入ります。

### Kiro CLI

Kiro CLI には GitHub から power を入れるコマンドがないため、clone した skill を `~/.kiro/skills/` にリンクします。clone 先は任意です。

```sh
git clone https://github.com/sson0-er/natural-japanese.git ~/src/natural-japanese
mkdir -p ~/.kiro/skills
ln -s ~/src/natural-japanese/skills/* ~/.kiro/skills/
```

デフォルトのエージェントは `~/.kiro/skills/` を自動で読み込みます。カスタムエージェントは skill を読み込まないので、エージェント設定の `resources` に `"skill://~/.kiro/skills/*/SKILL.md"` を追加してください。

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

どれも場面に応じてエージェントが自動で読み込みます。Claude Code で明示的に呼び出す場合は `/natural-japanese:git-pr-ja` の形です。

`git-pr-ja` は、リポジトリの既存コミットや、CLAUDE.md・AGENTS.md・Kiro の steering ファイルなどの指示でコミットを英語で書くと決まっていれば、そちらに従います。

## 更新

Claude Code では次を実行し、再起動すると反映されます。

```
/plugin marketplace update natural-japanese
/plugin update natural-japanese@natural-japanese
```

Kiro CLI では clone したリポジトリで `git pull` します。skill が増えたときは `ln -s` をもう一度実行してください。既存のリンクについて `File exists` と出ますが、新しい skill のリンクは作られます。
