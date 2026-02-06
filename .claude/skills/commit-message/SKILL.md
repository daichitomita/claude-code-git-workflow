---
name: commit-message
description: >
  Conventional Commits 形式のコミットメッセージ生成。差分分析からのtype判定、
  scope決定、description作成のパターン。キーワード: commit, コミット, message, diff
allowed-tools: Bash(git:*)
---

# コミットメッセージスキル

## メッセージ形式

```
<type>(<scope>): <description>
```

## type判定ロジック

差分パターンから適切なtypeを判定する。

| 差分パターン | type | 根拠 |
|-------------|------|------|
| 新規ファイルの追加（機能コード） | `feat` | 新機能の追加 |
| 既存ファイルに新しい関数/クラス/エンドポイント追加 | `feat` | 新機能の追加 |
| 条件分岐の修正、エラーハンドリングの修正 | `fix` | バグ修正 |
| `.md` ファイルのみの変更 | `docs` | ドキュメント変更 |
| インデント、空白、フォーマットのみの変更 | `style` | スタイル変更 |
| 関数の分割、変数名変更、構造改善（動作変更なし） | `refactor` | リファクタリング |
| テストファイルの追加・変更 | `test` | テスト |
| `package.json`, `Makefile`, 設定ファイルの変更 | `chore` | ビルド・設定 |
| アルゴリズム最適化、キャッシュ導入 | `perf` | パフォーマンス改善 |
| `.github/workflows/`, CI設定の変更 | `ci` | CI/CD |
| `git revert` による変更 | `revert` | 取り消し |

## scope判定ロジック

1. 変更が**1つのディレクトリ/モジュール**に集中 → そのディレクトリ名をscopeに
2. 変更が**広範囲**に渡る → scopeを省略
3. 特定の**機能領域**に関連 → 機能名をscopeに（例: `auth`, `api`, `ui`）

### scope例

```
feat(auth): add jwt token validation
fix(api): handle null response from external service
docs(readme): add installation instructions
refactor(utils): extract date formatting helpers
```

## description作成ルール

- **英語の命令形**: add, fix, update, remove, change, implement, refactor
- **小文字**で始める
- 末尾**ピリオドなし**
- **絵文字なし**
- **50文字以内**（理想は30-40文字）
- 「何をしたか」ではなく「何をするか」（命令形）

### 良い例

```
feat(auth): add user login endpoint
fix(api): handle timeout errors in fetch requests
refactor(utils): extract validation logic into separate module
test(auth): add integration tests for login flow
chore: update eslint configuration
```

### 悪い例（アンチパターン）

```
feat: Added new feature          # 過去形
fix: 🐛 fix bug                  # 絵文字
Update files                     # type なし
feat: add.                       # 末尾ピリオド
feat: Add User Authentication    # 大文字始まり
fix: fix                         # 具体性がない
```

## コミット分割の判断基準

以下の場合はコミットを分割する:

1. **異なるtypeの変更が混在**: `feat` と `fix` が同時にある → 分割
2. **無関係な変更が混在**: 認証とUI修正が同時にある → 分割
3. **大量の変更**: 10ファイル以上を変更 → 論理単位で分割を検討

### 分割手順

1. `git diff --staged --stat` で変更ファイル一覧を確認
2. 論理的なグループに分類
3. `git reset HEAD` で一旦ステージング解除
4. グループごとに `git add` → `git commit` を繰り返す

## 差分分析手順

1. `git diff --staged` でステージ済み差分を確認
2. `git diff` で未ステージの差分を確認
3. `git diff --staged --stat` で変更ファイル一覧を確認
4. 差分の内容からtype, scope, descriptionを決定
