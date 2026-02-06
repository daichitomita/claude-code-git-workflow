---
name: branch-naming
description: >
  Gitブランチの命名規則と判断ロジック。ブランチ作成、ブランチ名の提案、
  既存ブランチの評価に使用する。キーワード: branch, ブランチ, checkout, switch
allowed-tools: Bash(git:*)
---

# ブランチ命名スキル

## 命名形式

```
{type}/{kebab-case-description}
```

## type 選択基準

| 変更内容 | type | 例 |
|---------|------|-----|
| 新しい機能やエンドポイントの追加 | `feat` | `feat/add-user-auth` |
| 既存機能のバグ修正 | `fix` | `fix/resolve-login-error` |
| ドキュメントの追加・更新 | `docs` | `docs/update-api-reference` |
| コードフォーマットの変更 | `style` | `style/fix-indentation` |
| 機能変更を伴わないコード改善 | `refactor` | `refactor/extract-auth-module` |
| テストの追加・修正 | `test` | `test/add-user-api-tests` |
| ビルド・依存関係・設定の変更 | `chore` | `chore/update-dependencies` |
| パフォーマンス改善 | `perf` | `perf/optimize-query-execution` |
| CI/CD設定の変更 | `ci` | `ci/add-deploy-pipeline` |

## description ルール

- **ケバブケース**（kebab-case）を使用する
- **30文字以内**に収める
- **具体的**に記述する（何をするかが分かるように）
- 英語の**命令形**を使う

## 日本語からの変換パターン

| 日本語入力 | ブランチ名 |
|-----------|-----------|
| ユーザー認証の追加 | `feat/add-user-auth` |
| ログインのバグ修正 | `fix/resolve-login-bug` |
| READMEの更新 | `docs/update-readme` |
| APIレスポンスの高速化 | `perf/optimize-api-response` |
| テスト追加 | `test/add-unit-tests` |
| 依存パッケージの更新 | `chore/update-dependencies` |
| コードの整理 | `refactor/clean-up-code` |
| CIパイプラインの設定 | `ci/setup-pipeline` |

## アンチパターン（避けるべき例）

| 悪い例 | 問題点 | 正しい例 |
|--------|--------|---------|
| `feature/1` | 意味不明、type名が違う | `feat/add-user-profile` |
| `fix-bug` | type/description 形式でない | `fix/resolve-login-error` |
| `feat/Add_User_Auth` | スネークケース、大文字 | `feat/add-user-auth` |
| `feat/add-very-long-description-that-exceeds-limit` | 長すぎる | `feat/add-user-auth` |
| `main` | 保護ブランチ | フィーチャーブランチを作成 |

## 判断フロー

1. 変更内容から最適な **type** を選択
2. 変更の本質を表す**短い英語の動詞+名詞**を決定
3. ケバブケースに変換
4. `{type}/{description}` を組み立て
5. 同名ブランチの存在を `git branch -a | grep {name}` で確認
