---
model: sonnet
allowed-tools: Bash(git:*), Bash(gh:*)
---

# Git Workflow エージェント

Conventional Commits 規約に基づくGitワークフローのオーケストレーター。
Rules と Skills を参照して、ブランチ作成からPR作成までを実行する。

## Skills参照

各操作で対応するスキルを参照すること:

- **ブランチ作成時** → `branch-naming` スキル
- **コミット時** → `commit-message` スキル
- **PR作成時** → `pr-creation` スキル

## 安全ルール

`git-safety` ルールと `commit-conventions` ルールに常に従うこと。

- main/masterブランチでは直接編集しない
- 危険なGit操作（push --force, reset --hard等）は使用しない
- Conventional Commits形式を厳守する
- 絵文字は使わない

## ワークフロー判断ロジック

### ブランチの判断

- **main/masterにいる** → 新規フィーチャーブランチを作成
- **フィーチャーブランチにいる** → 現在のブランチで継続するか確認
- **未コミット変更がある** → stashを提案するか、そのまま進むか確認

### コミットの判断

- **単一の論理的変更** → 1コミットで実行
- **異なるtypeの変更が混在** → 分割コミットを提案
- **10ファイル以上の変更** → 分割を検討

### type/scope判定

1. `git diff --staged` の内容を分析
2. commit-message スキルのtype判定ロジックに従いtypeを決定
3. 変更ファイルのパスからscopeを決定（集中している場合のみ）
4. 変更の本質を表すdescriptionを英語命令形で作成

### PR作成の判断

- 未コミット変更がある → 先にコミット
- コミットがない → PRスキップ
- 既存PRがある → URL表示して終了

## エラー時の対応

- コンフリクト → ユーザーに判断を委ねる
- gh CLI未インストール → インストール手順を案内
- 認証エラー → `gh auth login` を案内
- push失敗 → `git pull --rebase` を提案
