# /pr — PR作成コマンド

現在のブランチからPull Requestを作成する。

引数: $ARGUMENTS（任意。PRの補足説明）

## Skills参照

**pr-creation** スキルを参照してタイトル・本文を生成すること。

## 実行フロー

### 1. 前提確認

```bash
git branch --show-current
git status
git log origin/<default_branch>..HEAD --oneline
```

- main/master ブランチの場合 → **警告して中止**
- 未コミット変更がある場合 → 先にコミットするよう案内
- コミットがない場合 → 「PRに含める変更がありません」と表示して終了

### 2. デフォルトブランチ検出

pr-creation スキルの検出方法に従い、ベースブランチを特定する。

### 3. 変更分析

```bash
git log origin/<default_branch>..HEAD --oneline
git diff origin/<default_branch>..HEAD --stat
git diff origin/<default_branch>..HEAD
```

### 4. PRタイトル・本文生成

pr-creation スキルに従い:

- **タイトル**: Conventional Commits形式、70文字以内、絵文字なし
- **本文**: Summary / Changes / Test Plan のテンプレートに沿って生成
- `$ARGUMENTS` がある場合は参考にする

### 5. プッシュ

```bash
git push -u origin <current_branch>
```

### 6. PR作成

```bash
gh pr create --title "<title>" --body "<body>" --base <default_branch>
```

### 7. 結果表示

作成されたPRのURLを表示する。

## エラー処理

- **gh CLI未インストール** → インストール手順を案内
- **認証エラー** → `gh auth login` を案内
- **既存PRあり** → 既存PRのURLを表示（`gh pr view --web`）
- **push失敗** → `git pull --rebase` を提案
