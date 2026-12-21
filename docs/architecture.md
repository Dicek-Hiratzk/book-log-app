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
- `/api` は付いたまま FastAPI に届く。そのため、FastAPI のルートは `/api/v1/...` のまま定義する。
  - 出典：Vercel の公式ドキュメント（https://vercel.com/docs/services の「Route requests to a frontend and backend」の節）。原文「The rewrite preserves the prefix, so define the route at `/api/users` in your backend.」
  - Vercel Services は Beta のため、最初のデプロイで実際の動きも確認する。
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
- nginx も、`/api` を付けたまま FastAPI に転送する（本番と同じ動きにする）。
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
| アイコン | `lucide-react`（Lucide 公式の React 用ライブラリ） |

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

- フォルダと主なファイルを示す。自動で作られるファイルや、Python の `__init__.py` は省略する。

### 7.1 リポジトリ直下

```text
book-log-app/
├── frontend/            # フロントエンド（Next.js）
├── backend/             # バックエンド（FastAPI）
├── docs/                # 設計資料
├── nginx/
│   └── default.conf     # nginx の設定ファイル（ローカル開発用の振り分け）
├── docker-compose.yml   # ローカル開発環境の定義
├── vercel.json          # 本番環境の振り分け設定
├── .env.example         # 環境変数のひな形
├── .gitignore           # Git の管理対象外にするファイルの指定
├── README.md            # リポジトリの説明
└── CLAUDE.md            # Claude Code で作業する際のルール
```

- `.env` は各自の PC で作成し、Git に含めない。

### 7.2 frontend/ の中

```text
frontend/
├── src/
│   ├── app/                          # 画面（App Router）
│   │   ├── layout.tsx                # 全画面共通の枠
│   │   ├── globals.css               # 全画面共通のスタイル（Tailwind CSS の読み込み）
│   │   ├── page.tsx                  # トップ（/）。ログイン状態に応じて移動する
│   │   ├── (auth)/                   # 未ログイン時に表示する画面
│   │   │   ├── layout.tsx            # ログイン済みの場合の移動
│   │   │   ├── login/page.tsx        # ログイン（/login）
│   │   │   └── signup/page.tsx       # ユーザー登録（/signup）
│   │   └── (main)/                   # ログイン後の画面
│   │       ├── layout.tsx            # 共通のヘッダー、未ログインの場合の移動
│   │       ├── books/
│   │       │   ├── page.tsx          # 本の一覧（/books）
│   │       │   ├── new/page.tsx      # 本の登録（/books/new）
│   │       │   └── [id]/
│   │       │       ├── page.tsx      # 本の詳細（/books/{id}）
│   │       │       └── edit/page.tsx # 本の編集（/books/{id}/edit）
│   │       ├── settings/page.tsx     # アカウント設定（/settings）
│   │       └── admin/
│   │           ├── layout.tsx        # 管理者でない場合に本の一覧へ移動する（画面設計書「3. 共通仕様」）
│   │           └── users/page.tsx    # 管理者：ユーザー一覧（/admin/users）
│   ├── components/                   # 画面の部品
│   │   ├── ui/                       # 複数の画面で使う部品
│   │   │   ├── ConfirmDialog.tsx     # 確認ダイアログ
│   │   │   ├── FormField.tsx         # 入力欄（説明文・エラー文の表示を含む）
│   │   │   ├── Pagination.tsx        # ページ番号
│   │   │   └── Toast.tsx             # 完了メッセージ（トースト）
│   │   ├── layout/
│   │   │   └── Header.tsx            # ログイン後の画面のヘッダー
│   │   ├── providers/                # 画面をまたいで使う状態の管理
│   │   │   ├── AuthProvider.tsx      # ログイン中のユーザー情報
│   │   │   └── ToastProvider.tsx     # 完了メッセージの表示（移動先の画面にも表示するため）
│   │   ├── auth/                     # ログイン・ユーザー登録のフォーム
│   │   ├── books/                    # 本の一覧・詳細・フォームの部品（フォームは登録と編集で共用）
│   │   ├── settings/                 # ユーザー名変更・パスワード変更のフォーム
│   │   └── admin/                    # ユーザー一覧の部品
│   ├── lib/                          # 共通処理
│   │   ├── api/                      # API の呼び出し
│   │   │   ├── client.ts             # 全 API 共通の処理（401 時の自動再発行を含む）
│   │   │   ├── auth.ts               # 認証
│   │   │   ├── users.ts              # アカウント
│   │   │   ├── books.ts              # 本
│   │   │   ├── isbn.ts               # ISBN
│   │   │   ├── genres.ts             # ジャンル
│   │   │   └── admin.ts              # 管理者
│   │   ├── validation.ts             # 入力チェックとエラー文
│   │   ├── constants.ts              # ステータス・評価の表示名
│   │   └── format.ts                 # 日付などの表示形式の変換
│   └── types/                        # 型定義
│       ├── api.ts                    # 共通の形式（エラー、ページ分け）
│       ├── user.ts                   # ユーザー
│       └── book.ts                   # 本
├── tests/                            # テスト（Vitest）
│   ├── setup.ts                      # テスト共通の準備
│   ├── components/                   # 画面の部品のテスト
│   └── lib/                          # 共通処理のテスト
├── public/                           # 画像などの静的ファイル
├── Dockerfile                        # ローカル開発用
├── .dockerignore                     # Docker イメージに含めないファイルの指定
├── package.json                      # 使うライブラリとコマンドの定義
├── package-lock.json                 # ライブラリのバージョンの固定
├── next.config.ts                    # Next.js の設定
├── tsconfig.json                     # TypeScript の設定
├── eslint.config.mjs                 # ESLint の設定
├── .prettierrc                       # Prettier の設定
└── vitest.config.mts                 # Vitest の設定
```

- `src/app/` の中のフォルダ名は画面の URL になる。画面の URL は、画面設計書「2. 画面一覧」を参照。
- `(auth)`・`(main)` のように `( )` で囲んだフォルダは、画面をまとめるためのもので、URL には含まれない。`[id]` は URL の中の本の ID を表す。
- `src/lib/api/` のファイルは、API設計書「5. エンドポイント一覧」の分類に対応させる。
- `page.tsx` には画面の組み立てだけを書き、画面の部品は `src/components/` に置く。

### 7.3 backend/ の中

```text
backend/
├── app/
│   ├── main.py                # FastAPI の起動ファイル
│   ├── api/                   # API の関数（エンドポイント）
│   │   ├── router.py          # 各ファイルの API をまとめて登録する
│   │   ├── deps.py            # API 共通の前処理（DB 接続、ログイン・管理者の確認）
│   │   ├── auth.py            # 認証（/auth）
│   │   ├── users.py           # アカウント（/users/me）
│   │   ├── books.py           # 本（/books）
│   │   ├── isbn.py            # ISBN（/isbn）
│   │   ├── genres.py          # ジャンル（/genres）
│   │   └── admin.py           # 管理者（/admin/users）
│   ├── schemas/               # リクエスト・レスポンスの形式と入力チェック
│   │   ├── common.py          # 共通の形式（エラー、ページ分け）
│   │   ├── auth.py            # 認証
│   │   ├── users.py           # アカウント
│   │   ├── books.py           # 本
│   │   ├── isbn.py            # ISBN
│   │   ├── genres.py          # ジャンル
│   │   └── admin.py           # 管理者
│   ├── models/                # テーブル定義（SQLAlchemy）
│   │   ├── base.py            # 全テーブル共通の土台
│   │   ├── user.py            # users テーブル
│   │   ├── book.py            # books テーブル
│   │   └── refresh_token.py   # refresh_tokens テーブル
│   ├── repositories/          # DB 操作の専用の層
│   │   ├── user.py            # users テーブルの操作
│   │   ├── book.py            # books テーブルの操作（検索・並び替えを含む）
│   │   └── refresh_token.py   # refresh_tokens テーブルの操作
│   ├── services/              # 複数の操作を組み合わせる処理、外部API連携
│   │   ├── auth.py            # 登録・ログイン（試行回数の制限）・トークンの発行と再発行
│   │   ├── users.py           # ユーザー名・パスワードの変更
│   │   ├── books.py           # 本の登録・更新（二重登録チェック）
│   │   ├── isbn.py            # 書籍情報の取得（openBD → Google Books API の順に検索）
│   │   ├── openbd.py          # openBD の呼び出し
│   │   └── google_books.py    # Google Books API の呼び出し
│   └── core/                  # 共通処理
│       ├── config.py          # 環境変数の読み込みと、設計で決めた固定値
│       ├── database.py        # DB 接続
│       ├── security.py        # パスワードのハッシュ化、トークンの作成・検証
│       ├── cookies.py         # トークンの Cookie の設定・削除
│       ├── errors.py          # エラーコードの定義と、共通のエラー形式への変換
│       ├── choices.py         # ジャンル・ステータスの選択肢の定義
│       └── validators.py      # 複数の API で使う入力ルール（ユーザー名、パスワード、ISBN）
├── migrations/                # マイグレーション（Alembic）
│   ├── env.py                 # マイグレーション実行時の設定
│   ├── script.py.mako         # マイグレーションファイルのひな形
│   └── versions/              # マイグレーションファイル
├── scripts/
│   └── reset_password.py      # パスワード再設定用のスクリプト
├── tests/                     # テスト（pytest）
│   ├── conftest.py            # テスト共通の準備
│   ├── api/                   # API のテスト
│   ├── services/              # services/ のテスト
│   └── core/                  # core/ のテスト
├── Dockerfile                 # ローカル開発用
├── .dockerignore              # Docker イメージに含めないファイルの指定
├── alembic.ini                # Alembic の設定
├── pyproject.toml             # 使うライブラリの定義、Ruff・pytest の設定
└── uv.lock                    # ライブラリのバージョンの固定
```

- `app/api/` と `app/schemas/` のファイルは、API設計書「5. エンドポイント一覧」の分類に対応させる。
- `app/models/` と `app/repositories/` のファイルは、DB設計書「2. テーブル一覧」のテーブルに対応させる。
- 処理の呼び出しは `api/` → `services/` → `repositories/` の順とする。1つの DB 操作だけで済む場合は、`api/` から `repositories/` を直接呼んでよい。

### 7.4 docs/ の中

```text
docs/
├── README.md            # 設計資料の一覧
├── requirements.md      # 要件定義書
├── screen-design.md     # 画面設計書
├── api-design.md        # API設計書
├── db-design.md         # DB設計書
├── architecture.md      # 構成図（本書）
├── mock/                # 画面のモック（HTML）
│   ├── login.html       # ログイン
│   ├── signup.html      # ユーザー登録
│   ├── books.html       # 本の一覧
│   ├── book-new.html    # 本の登録
│   ├── book-detail.html # 本の詳細
│   ├── book-edit.html   # 本の編集
│   ├── settings.html    # アカウント設定
│   └── admin-users.html # 管理者：ユーザー一覧
└── ticket/              # 実装作業のチケット（Git の管理対象外）
```

- `ticket/` は、実装作業のチケットを置くフォルダとする。Git の管理対象外とし、`.gitignore` で除外する。

## 8. 未決事項（実装時に確認）
- 本番環境のマイグレーションの実行方法（どこから・いつ実行するか）
- 使用するライブラリの Python 3.14 対応状況
- psycopg 3 で、Neon のプーリング経由の接続でもプリペアドステートメントを使うための条件（PgBouncer・libpq のバージョンなど）を満たしているか

## 9. 改訂履歴

| 版 | 日付 | 内容 |
|---|---|---|
| 初版 | 2026-12-15 | 新規作成 |
| 第2版 | 2026-12-15 | 画面のURLの参照先を画面設計書に変更、psycopg 3 の確認事項を未決事項に追加 |
| 第3版 | 2026-12-15 | psycopg 3 の記述に未決事項への参照を追加 |
| 第4版 | 2026-12-21 | リポジトリの構成を正式な構成に更新（主なファイルと各ファイルの説明、docs/ の中の構成を追加） |
| 第5版 | 2026-12-21 | Vercel Services の `/api` パスの扱いを決定事項として追記し未決事項から削除、アイコンのライブラリと管理者画面の `layout.tsx` を追加 |
