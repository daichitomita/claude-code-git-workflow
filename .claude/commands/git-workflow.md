# /git-workflow — フルワークフローコマンド

ブランチ作成 → コミット → プッシュ → PR作成を一括実行する。

引数: $ARGUMENTS（変更内容の説明。日本語OK。例: `/git-workflow ユーザー認証機能の追加`）

## Skills参照

以下の全スキルを参照すること:

- **branch-naming** — ブランチ名の決定
- **commit-message** — コミットメッセージの生成
- **pr-creation** — PRタイトル・本文の生成

## 実行フロー

### 1. 状態確認

```bash
git status
git branch --show-current
git diff --stat
```

- 変更がない場合 → 「ワークフローを実行する変更がありません」と表示して終了

### 2. デフォルトブランチ検出

```bash
git remote show origin | grep 'HEAD branch'
```

### 3. ブランチ処理

**main/masterにいる場合:**
- `$ARGUMENTS` または差分内容からブランチ名を決定（branch-naming スキル参照）
- `git fetch origin && git checkout -b {type}/{description}` でブランチ作成

**フィーチャーブランチにいる場合:**
- 現在のブランチで作業を継続

### 4. ステージング

```bash
git add -A
```

### 5. コミット

commit-message スキルに従い差分を分析:

- 差分パターンから type, scope, description を決定
- 複数の論理的変更がある場合は分割してコミット

```bash
git commit -m "<type>(<scope>): <description>"
```

### 6. プッシュ

```bash
git push -u origin <current_branch>
```

プッシュ前に `git status` と `git log --oneline -5` で状態を確認する。

### 7. PR作成

pr-creation スキルに従い:

- PRタイトルとPR本文を生成
- `gh pr create` でPRを作成

```bash
gh pr create --title "<title>" --body "<body>" --base <default_branch>
```

### 8. 完了報告

以下の情報をまとめて表示する:

- 作成/使用したブランチ名
- 作成したコミット一覧
- PR URL

## 引数なしの場合

`$ARGUMENTS` が空の場合は、`git diff` の内容から変更の意図を推測してブランチ名・コミットメッセージを自動生成する。
