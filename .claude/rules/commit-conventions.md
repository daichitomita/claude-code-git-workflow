# Conventional Commits 規約

コードを変更する全ての場面で適用されるルール。

## 形式

```
<type>(<scope>): <description>
```

## type 一覧

| type | 用途 |
|------|------|
| `feat` | 新機能の追加 |
| `fix` | バグ修正 |
| `docs` | ドキュメントのみの変更 |
| `style` | コードの意味に影響しない変更（空白、フォーマット、セミコロン等） |
| `refactor` | バグ修正でも機能追加でもないコード変更 |
| `test` | テストの追加・修正 |
| `chore` | ビルドプロセスやツールの変更 |
| `perf` | パフォーマンス改善 |
| `ci` | CI設定ファイルやスクリプトの変更 |
| `revert` | 過去のコミットの取り消し |

## description ルール

- **英語**で記述する
- **命令形**を使う（add, fix, update, remove, change...）
- **小文字**で始める
- 末尾に**ピリオドを付けない**
- **絵文字は使わない**（例外なし）

## scope

- 任意（省略可）
- 特定モジュールに集中する変更の場合、モジュール名を使う
- 例: `feat(auth): add login endpoint`

## 原子的コミット

- 1コミット = 1つの論理的変更
- 異なるtypeの変更が混在する場合は分割する
- 例: バグ修正とリファクタリングが混在 → `fix` と `refactor` で分割

## ブランチ命名

- `{type}/{kebab-case-description}` 形式
- 例: `feat/add-user-auth`, `fix/resolve-login-bug`
