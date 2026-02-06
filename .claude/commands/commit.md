# /commit — スマートコミットコマンド

差分を分析し、Conventional Commits 形式でコミットを作成する。

引数: $ARGUMENTS（任意。コミットの補足説明）

## Skills参照

**commit-message** スキルを参照してコミットメッセージを生成すること。

## 実行フロー

### 1. ブランチ確認

```bash
git branch --show-current
```

- main/master の場合 → **警告して中止**。先にフィーチャーブランチを作成するよう案内

### 2. 差分確認

```bash
git diff --staged --stat
git diff --staged
git diff --stat
git diff
```

- 差分がない場合 → 「コミットする変更がありません」と表示して終了

### 3. ステージング

- ステージ済みの変更がある場合 → それを使用
- ステージ済みの変更がない場合 → `git add -A` で全変更をステージング（実行前にユーザーに確認）

### 4. コミットメッセージ生成

commit-message スキルの判定ロジックに従い:

1. 差分パターンから **type** を判定
2. 変更ファイルのパスから **scope** を判定
3. 変更内容の本質から **description** を作成
4. `$ARGUMENTS` がある場合は参考にする

### 5. コミット分割の判断

以下の場合はユーザーに分割を提案する:

- 異なるtypeの変更が混在している
- 無関係な機能の変更が混在している
- 10ファイル以上の変更がある

### 6. コミット実行

```bash
git commit -m "<type>(<scope>): <description>"
```

### 注意事項

- 絵文字は使わない
- Co-Authored-By ヘッダーは付与しない（Claude Code本体が自動処理する）
- scopeが不要な場合は `<type>: <description>` 形式にする
