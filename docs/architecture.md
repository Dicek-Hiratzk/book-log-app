# 読書記録アプリ（book-log-app）構成図

## 1. 概要
- 本書は、本番環境とローカル開発環境のシステム構成、使用技術、実装方針、環境変数、リポジトリの構成を定義する。
- 機能・画面・API・DB の詳細は、以下の設計資料を参照する。
  - 要件定義書（[requirements.md](requirements.md)）
  - 画面設計書（[screen-design.md](screen-design.md)）
  - API設計書（[api-design.md](api-design.md)）
  - DB設計書（[db-design.md](db-design.md)）
- 「（案）」と記載した箇所は、一般的な慣習に沿って作成した案であり、実装時に見直す可能性がある。

## 2. 本番環境の構成図

```mermaid
flowchart TD
    browser["ブラウザ"]
    migration["マイグレーション（Alembic）<br>※実行方法は未決"]

    subgraph vercel["Vercel（Hobby プラン）"]
        routing{"Vercel Services<br>vercel.json で振り分け"}
        next["フロントエンド<br>Next.js"]
        fastapi["バックエンド<br>FastAPI（Vercel Functions）"]
    end

    subgraph neon["Neon（無料プラン）"]
        pooler["コネクションプーリング"]
        pg[("PostgreSQL 18")]
    end

    subgraph external["外部API"]
        openbd["openBD"]
        google["Google Books API"]
    end

    browser -->|"HTTPS"| routing
    routing -->|"/api/ で始まるリクエスト"| fastapi
    routing -->|"それ以外"| next
    fastapi -->|"DATABASE_URL"| pooler
    pooler --> pg
    migration -.->|"直接接続（DATABASE_URL_DIRECT）"| pg
    fastapi -->|"先に検索"| openbd
    fastapi -->|"見つからない場合・エラーの場合"| google
```

- Vercel の1つのプロジェクトに、Vercel Services でフロントエンドとバックエンドを配置する（同一ドメイン）。
- リポジトリ直下の `vercel.json` で、`/api/` で始まるリクエストを FastAPI、それ以外を Next.js に振り分ける。
- FastAPI は Vercel の Python ランタイム上で Vercel Functions（サーバーレス）として動作する。本番では Docker は使わない。
- DB への接続は、用途によって使い分ける。
  - アプリ：コネクションプーリング（DB への接続を使い回す仕組み）経由で接続する。
  - マイグレーション（DB のテーブル構成の変更）：直接接続で実行する。
- 外部API の検索順・タイムアウトは、API設計書「8. 外部API連携」を参照。

## 3. ローカル開発環境の構成図

```mermaid
flowchart TD
    browser["ブラウザ"]

    subgraph compose["Docker Compose"]
        nginx{"nginx<br>リクエストの振り分け"}
        frontend["frontend<br>Next.js（開発サーバー）"]
        backend["backend<br>FastAPI"]
        db[("db<br>PostgreSQL 18")]
    end

    subgraph external["外部API"]
        openbd["openBD"]
        google["Google Books API"]
    end

    browser -->|"localhost:8080（案）"| nginx
    nginx -->|"/api/ で始まるリクエスト"| backend
    nginx -->|"それ以外（ホットリロード用の WebSocket を含む）"| frontend
    backend --> db
    backend -->|"先に検索"| openbd
    backend -->|"見つからない場合・エラーの場合"| google
```

### 3.1 コンテナ

| コンテナ | 役割 | イメージのタグ | コンテナ内のポート（案） | PC に公開するポート（案） |
|---|---|---|---|---|
| nginx | ブラウザからの入口。本番の `vercel.json` の役割をローカルで担う | `nginx:1.30`（案） | 80 | 8080 |
| frontend | Next.js（開発サーバー） | `node:26-slim` | 3000 | なし |
| backend | FastAPI | `python:3.14-slim` | 8000 | なし |
| db | PostgreSQL | `postgres:18` | 5432 | なし |

- nginx は、`/api/` で始まるリクエストを FastAPI、それ以外を Next.js に振り分ける。Next.js のホットリロード（コードの変更を画面に自動で反映する機能）用の通信（WebSocket）も中継する。
- ブラウザは nginx のみにアクセスする（`http://localhost:8080`（案））。フロントエンドと API が同一ドメインになり、Cookie の扱いを本番と揃えられる。
- nginx のバージョン（案）：安定版の系列である 1.30 を使う。

### 3.2 Docker イメージのタグの指定方法
- 各コンテナのバージョンは本番と揃える。
- Docker イメージのタグは、本番と同じ系列（Python 3.14、Node.js 26、PostgreSQL 18）を指定し、その系列の中で最新の修正が入るものにする（例：`python:3.14-slim`、`node:26-slim`、`postgres:18`）。イメージを作り直すたびに最新の修正が入る。

## 4. 使用技術・バージョン

### 4.1 実行環境・DB

| 技術 | バージョン |
|---|---|
| Python | 3.14 |
| Node.js | 26.x |
| PostgreSQL | 18 |

### 4.2 フロントエンド

| 用途 | 技術 |
|---|---|
| フレームワーク | Next.js（App Router）。実装開始時点の最新安定版で固定する |
| 言語 | TypeScript |
| パッケージ管理 | npm |
| スタイル | Tailwind CSS（shadcn/ui は必要になった場合に追加） |

### 4.3 バックエンド

| 用途 | 技術 |
|---|---|
| フレームワーク | FastAPI |
| ORM（DB操作用ライブラリ） | SQLAlchemy 2.x（非同期） |
| マイグレーション | Alembic（非同期用のひな形） |
| DB ドライバ（DB との通信を担うライブラリ） | psycopg 3 |
| 外部API の呼び出し | httpx（非同期クライアント） |
| パッケージ管理 | uv |

### 4.4 認証

| 項目 | 内容 |
|---|---|
| アクセストークン | JWT |
| リフレッシュトークン | ランダムな文字列 |
| トークンの保存先 | HttpOnly Cookie |
| パスワードのハッシュ化 | Argon2 |

- 詳細は、API設計書「4. 認証」を参照。

### 4.5 テスト

| 対象 | 技術 |
|---|---|
| バックエンド | pytest（非同期用の設定を含む） |
| フロントエンド | Vitest＋React Testing Library（重要な部分のみ） |
| E2E テスト（ブラウザを動かして全体を通すテスト） | Playwright（時間があれば追加） |

### 4.6 コードチェック・整形

| 対象 | 技術 |
|---|---|
| Python | Ruff（mypy は必要に応じて追加） |
| フロントエンド | ESLint、Prettier |

### 4.7 インフラ・外部サービス

| 区分 | 技術 |
|---|---|
| 本番環境 | Vercel（Hobby プラン）、Neon（無料プラン） |
| ローカル開発環境 | Docker Compose、nginx |
| 外部API | openBD、Google Books API |
| バージョン管理 | Git / GitHub |

## 5. 実装方針

### 5.1 バックエンド
- 非同期で統一する（`async def`、SQLAlchemy の `AsyncSession`、httpx の非同期クライアント）。非同期関数の中で、同期の DB 処理・外部API呼び出しを行わない。
- DB 操作は専用の層（ファイル）にまとめ、API の関数の中に直接書かない。
- DB ドライバは psycopg 3 を使う。Neon のプーリング経由の接続では、SQL レベルの `PREPARE` が使えないため。psycopg 3 の通信レベルのプリペアドステートメント（SQL を事前に準備して使い回す仕組み）は使える（使うための条件は「8. 未決事項」を参照）。

### 5.2 フロントエンド
- ログインが必要なデータは、ブラウザ側（クライアントコンポーネント）から API を呼ぶ方式に統一する。
- 401 時の自動再発行の処理は、フロントエンドの1か所にまとめる。流れは、API設計書「4.5 アクセストークンの自動再発行」を参照。

## 6. 環境変数

### 6.1 一覧

| 変数名 | 内容 | 使う場所 | 本番での種類 |
|---|---|---|---|
| `DATABASE_URL` | DB 接続先（本番は Neon のプーリング経由） | バックエンド | Secret |
| `DATABASE_URL_DIRECT` | マイグレーション用の直接接続先 | バックエンド | Secret |
| `JWT_SECRET_KEY` | アクセストークン（JWT）の署名用の秘密鍵 | バックエンド | Secret |
| `GOOGLE_BOOKS_API_KEY` | Google Books API のキー | バックエンド | Secret |
| `COOKIE_SECURE` | Cookie の Secure 属性の有無（ローカルでは `false`） | バックエンド | 秘密情報ではない |
| `POSTGRES_USER` など | ローカルの PostgreSQL コンテナの初期設定 | Docker Compose | 本番では使わない |

### 6.2 方針
- 環境変数にするのは、秘密情報と環境ごとに変わる値のみとする。トークンの有効期限などの設計で決めた値は、コード内の固定値とする。
- フロントエンドは同一ドメインの `/api` で API を呼ぶため、専用の環境変数は使わない。
- 秘密情報の変数名に `NEXT_PUBLIC_` を付けない（ブラウザ向けのコードに埋め込まれるため）。

### 6.3 管理方法

| 環境 | 管理方法 |
|---|---|
| ローカル | `.env`（Git に含めない）に書く。ひな形として `.env.example` を用意する |
| 本番 | Vercel のプロジェクト設定に登録する。秘密情報は種類を「Secret」にする |

- Vercel の環境変数の変更は、再デプロイ後に反映される。

## 7. リポジトリの構成

### 7.1 リポジトリ直下

```text
book-log-app/
├── frontend/            # フロントエンド（Next.js）
├── backend/             # バックエンド（FastAPI）
├── docs/                # 設計資料
├── nginx/               # nginx の設定ファイル（ローカル開発用）
├── docker-compose.yml   # ローカル開発環境の定義
├── vercel.json          # 本番環境の振り分け設定
├── .env.example         # 環境変数のひな形
├── .gitignore
├── README.md
└── CLAUDE.md
```

- `.env` は各自の PC で作成し、Git に含めない。

### 7.2 frontend/ の中（案）

```text
frontend/
├── src/
│   ├── app/             # 画面（App Router）
│   ├── components/      # 画面の部品
│   ├── lib/             # API 呼び出し（401 時の自動再発行を含む）などの共通処理
│   └── types/           # 型定義
├── tests/               # テスト（Vitest）
├── public/              # 画像などの静的ファイル
├── Dockerfile           # ローカル開発用
├── package.json
└── package-lock.json
```

- `src/app/` の中のフォルダ名は画面の URL になる。画面の URL は、画面設計書「2. 画面一覧」を参照。

### 7.3 backend/ の中（案）

```text
backend/
├── app/
│   ├── main.py          # FastAPI の起動ファイル
│   ├── api/             # API の関数（エンドポイント）
│   ├── schemas/         # リクエスト・レスポンスの形式と入力チェック
│   ├── models/          # テーブル定義（SQLAlchemy）
│   ├── repositories/    # DB 操作の専用の層
│   ├── services/        # 外部API連携などの処理
│   └── core/            # 設定・認証・DB 接続・ジャンルの定義などの共通処理
├── migrations/          # マイグレーション（Alembic）
├── scripts/             # パスワード再設定用のスクリプト
├── tests/               # テスト（pytest）
├── Dockerfile           # ローカル開発用
├── alembic.ini
├── pyproject.toml
└── uv.lock
```

## 8. 未決事項（実装時に確認）
- Vercel Services の振り分け時に、FastAPI 側へ届く URL パスに `/api` が含まれるか（ローカルの nginx の設定も、本番の挙動に合わせる）
- 本番環境のマイグレーションの実行方法（どこから・いつ実行するか）
- 使用するライブラリの Python 3.14 対応状況
- psycopg 3 で、Neon のプーリング経由の接続でもプリペアドステートメントを使うための条件（PgBouncer・libpq のバージョンなど）を満たしているか

## 9. 改訂履歴

| 版 | 日付 | 内容 |
|---|---|---|
| 初版 | 2026-12-15 | 新規作成 |
| 第2版 | 2026-12-15 | 画面のURLの参照先を画面設計書に変更、psycopg 3 の確認事項を未決事項に追加 |
| 第3版 | 2026-12-15 | psycopg 3 の記述に未決事項への参照を追加 |
