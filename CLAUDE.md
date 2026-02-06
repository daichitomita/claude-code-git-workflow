# claude-code-git-workflow

Conventional Commits 規約に基づくGitワークフロー自動化プラグイン。

## コマンド

| コマンド | 説明 |
|---------|------|
| `/branch <説明>` | フィーチャーブランチを作成（日本語OK） |
| `/commit` | 差分を分析してConventional Commitsでコミット |
| `/pr` | PRを自動生成してGitHubに作成 |
| `/git-workflow <説明>` | ブランチ→コミット→プッシュ→PR作成を一括実行 |

## ルール（常時適用）

- `.claude/rules/git-safety.md` — main保護、危険操作禁止
- `.claude/rules/commit-conventions.md` — Conventional Commits 規約

## スキル（コマンド実行時に参照）

- `branch-naming` — ブランチ命名規則と変換パターン
- `commit-message` — 差分分析とメッセージ生成ロジック
- `pr-creation` — PRタイトル・本文テンプレート

## 規約の要点

- コミット形式: `<type>(<scope>): <description>`
- ブランチ形式: `{type}/{kebab-case-description}`
- type: feat, fix, docs, style, refactor, test, chore, perf, ci, revert
- 絵文字は使わない
- description は英語、命令形、小文字始まり

詳細は `.claude/rules/` および `.claude/skills/` を参照。
