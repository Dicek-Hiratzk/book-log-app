# 読書記録アプリ（book-log-app）

ISBN から書籍情報を自動取得して登録できる、個人用の読書記録アプリです（ポートフォリオ用途を兼ねる）。

## ステータス

開発中

## 主な機能（予定）

- ユーザー登録・ログイン（ユーザー名＋パスワード）
- ISBN からの書籍情報自動取得・手入力での登録
- 一覧表示（ステータス絞り込み・キーワード検索・並び替え）
- 詳細表示・編集・削除
- アカウント設定（ユーザー名・パスワード変更）
- 管理者機能（ユーザー一覧・削除）

## 使用技術（予定）

| 区分 | 技術 |
|---|---|
| フロントエンド | Next.js（App Router）、TypeScript、Tailwind CSS |
| バックエンド | FastAPI（Python 3.14、非同期）、SQLAlchemy 2.x、Alembic |
| DB | PostgreSQL 18（Neon） |
| 認証 | JWT（アクセストークン）＋リフレッシュトークン（HttpOnly Cookie） |
| デプロイ | Vercel（Vercel Services） |
| ローカル開発環境 | Docker Compose（nginx・Next.js・FastAPI・PostgreSQL） |
| テスト | pytest、Vitest、React Testing Library |
| 外部 API | Google Books API、openBD |

## ドキュメント

- [要件定義書](docs/requirements.md)
- [画面設計書](docs/screen-design.md)
- [API設計書](docs/api-design.md)
- [DB設計書](docs/db-design.md)
- [構成図](docs/architecture.md)
