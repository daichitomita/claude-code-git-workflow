# /branch — ブランチ作成コマンド

Conventional Commits 規約に基づくフィーチャーブランチを作成する。

引数: $ARGUMENTS（自然言語での変更内容。日本語OK）

## Skills参照

**branch-naming** スキルを参照してブランチ名を決定すること。

## 実行フロー

### 1. 状態確認

```bash
git status
git branch --show-current
```

- 未コミット変更がある場合 → `git stash` を提案してユーザーに確認
- すでにフィーチャーブランチにいる場合 → 新規作成か継続かユーザーに確認

### 2. ブランチ名の決定

`$ARGUMENTS` から type と description を決定する。

- 引数あり → branch-naming スキルの変換パターンに従って `{type}/{kebab-case-description}` を生成
- 引数なし → ユーザーに変更内容を質問

日本語が入力された場合は英語に変換する。

### 3. 重複チェック

```bash
git branch -a | grep "<branch-name>"
```

- 同名ブランチが存在 → 切替（`git switch`）を提案するか、別名を提案

### 4. ブランチ作成

```bash
git fetch origin
git checkout main && git pull origin main
git checkout -b {type}/{description}
```

※ mainが存在しない場合はデフォルトブランチを自動検出する。

### 5. 結果表示

作成したブランチ名と現在の状態を表示する。
