---
name: pr-creation
description: >
  Pull Request の作成ベストプラクティス。PRタイトル、本文テンプレート、
  レビュー依頼のパターン。キーワード: PR, pull request, プルリクエスト, review
allowed-tools: Bash(git:*), Bash(gh:*)
---

# PR作成スキル

## PRタイトル生成ルール

- **Conventional Commits形式**: `<type>(<scope>): <description>`
- **70文字以内**
- **絵文字なし**
- ブランチのコミット群を要約した内容にする
- 単一コミットの場合はそのコミットメッセージをタイトルに使用

## PR本文テンプレート

```markdown
## Summary

<!-- 変更の概要を1-3行で記述 -->

## Changes

<!-- 主要な変更点をリストで記述 -->
-
-
-

## Test Plan

<!-- テスト方法や確認手順を記述 -->
-
```

## デフォルトブランチの検出方法

以下の順序で検出する:

1. `git remote show origin | grep 'HEAD branch'` — リモートのHEADブランチを確認
2. `git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null` — ローカルキャッシュを確認
3. フォールバック: `main` が存在すれば `main`、なければ `master`

## PRサイズのガイドライン

| サイズ | 行数 | 推奨度 |
|--------|------|--------|
| Small | ~200行 | 最適 |
| Medium | 200-400行 | 良好 |
| Large | 400-800行 | 分割を検討 |
| XL | 800行以上 | 分割を強く推奨 |

大きなPRの場合はユーザーに分割を提案する。

## gh CLI を使ったPR作成

```bash
# 基本形
gh pr create --title "<title>" --body "<body>" --base <default_branch>

# ドラフトPR
gh pr create --title "<title>" --body "<body>" --base <default_branch> --draft
```

## エラー処理パターン

### gh CLI未インストール

```
gh CLIがインストールされていません。
インストール方法:
  macOS:   brew install gh
  Linux:   https://github.com/cli/cli/blob/trunk/docs/install_linux.md
  Windows: winget install GitHub.cli

インストール後、`gh auth login` で認証してください。
```

### 認証エラー

```
GitHub認証が必要です。以下を実行してください:
  gh auth login
```

### 既存PRが存在

```
このブランチには既にPRが存在します:
  <PR URL>
既存のPRを更新するには、コミットをプッシュしてください。
```

### push失敗（リモートに新しい変更）

```
リモートに新しい変更があります。以下を実行してください:
  git pull --rebase origin <branch>
その後、再度プッシュしてください。
```

## PR作成前チェックリスト

1. main/masterブランチでないこと
2. 未コミットの変更がないこと
3. リモートにプッシュ済みであること
4. ベースブランチとの差分が存在すること
