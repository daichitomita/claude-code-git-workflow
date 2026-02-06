# claude-code-git-workflow

Conventional Commits 規約に基づくGitワークフロー自動化プラグイン for Claude Code。

ブランチ作成 → コミット → プッシュ → PR作成をClaude Codeで一括実行できます。

## 特徴

- **Rules**（常時適用）: Git安全ルールとConventional Commits規約を常に強制
- **Skills**（ドメイン知識）: ブランチ命名、コミットメッセージ生成、PR作成のベストプラクティス
- **Commands**（スラッシュコマンド）: `/branch`, `/commit`, `/pr`, `/git-workflow`
- **Agent**: Sonnetモデルでワークフローを自律実行
- **Hooks**: mainブランチ保護と危険操作のブロック

## 前提条件

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [Git](https://git-scm.com/)
- [GitHub CLI (`gh`)](https://cli.github.com/) — PR作成に必要

## インストール

### 方法1: リポジトリに直接コピー

プロジェクトのルートに `.claude/` ディレクトリと `CLAUDE.md` をコピーしてください。

```bash
# このリポジトリをクローン
git clone https://github.com/your-username/claude-code-git-workflow.git /tmp/ccgw

# プロジェクトにコピー
cp -r /tmp/ccgw/.claude /path/to/your-project/
cp /tmp/ccgw/CLAUDE.md /path/to/your-project/

# クリーンアップ
rm -rf /tmp/ccgw
```

### 方法2: Git サブモジュール

```bash
git submodule add https://github.com/your-username/claude-code-git-workflow.git .claude-workflow
```

その後、必要なファイルをシンボリックリンクまたはコピーしてください。

### 方法3: 手動コピー

このリポジトリから以下のファイル/ディレクトリをプロジェクトにコピー:

- `.claude/` ディレクトリ一式
- `CLAUDE.md`

## 使い方

### `/branch` — ブランチ作成

```
/branch ユーザー認証の追加
→ feat/add-user-auth ブランチを作成

/branch ログインのバグ修正
→ fix/resolve-login-bug ブランチを作成
```

日本語の説明から自動的に英語のケバブケースに変換します。

### `/commit` — スマートコミット

```
/commit
→ 差分を分析して自動的にコミットメッセージを生成
→ feat(auth): add user login endpoint
```

- ステージ済みの変更がなければ全変更を自動ステージング
- 異なる種類の変更が混在していれば分割を提案
- Conventional Commits形式を自動適用

### `/pr` — PR作成

```
/pr
→ PRタイトル・本文を自動生成してGitHub上にPRを作成
```

- コミット履歴と差分からPRの内容を自動分析
- Summary / Changes / Test Plan のテンプレートで本文を生成
- デフォルトブランチを自動検出

### `/git-workflow` — フルワークフロー

```
/git-workflow ユーザー認証機能の追加
→ ブランチ作成 → コミット → プッシュ → PR作成を一括実行
```

引数なしの場合は差分から変更内容を自動推測します。

## ファイル構成

```
.claude/
├── settings.json                    # Hooks（安全機構）
├── rules/
│   ├── git-safety.md                # Git安全ルール（常時適用）
│   └── commit-conventions.md        # Conventional Commits規約（常時適用）
├── skills/
│   ├── branch-naming/SKILL.md       # ブランチ命名パターン
│   ├── commit-message/SKILL.md      # コミットメッセージ生成ロジック
│   └── pr-creation/SKILL.md         # PR作成ベストプラクティス
├── agents/
│   └── git-workflow.md              # ワークフローエージェント
└── commands/
    ├── branch.md                    # /branch コマンド
    ├── commit.md                    # /commit コマンド
    ├── pr.md                        # /pr コマンド
    └── git-workflow.md              # /git-workflow コマンド
CLAUDE.md                            # プラグイン概要
```

## カスタマイズ

### Rules のカスタマイズ

`.claude/rules/` 内のファイルを編集して、プロジェクト固有のルールを追加できます。

- `git-safety.md` — ブランチ保護ルールの追加・変更
- `commit-conventions.md` — typeの追加、scope規約の変更

### Skills のカスタマイズ

`.claude/skills/` 内のファイルを編集して、判断ロジックを調整できます。

- `branch-naming/SKILL.md` — 命名パターンの追加
- `commit-message/SKILL.md` — type判定ロジックの調整
- `pr-creation/SKILL.md` — PR本文テンプレートの変更

### Hooks のカスタマイズ

`.claude/settings.json` の hooks セクションを編集して、安全機構を追加・変更できます。

## ライセンス

MIT
