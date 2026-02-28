# hono-project

Hono + Cloudflare Workers の学習用プロジェクトです。  
`pnpm` 前提で、プロジェクト作成から現在の実装内容までを記録します。

## 1. プロジェクト作成

```bash
pnpm create hono@latest hono-project
cd hono-project
pnpm install
```

`create` 時は対話で `cloudflare-workers` テンプレートを選択します。

## 2. 開発サーバー起動

```bash
pnpm run dev
```

起動後は Wrangler のローカル URL（通常 `http://localhost:8787`）で確認できます。

## 3. 現在の実装

### API (`src/index.ts`)

- `GET /message` を定義
- レスポンスは `Hello Hono!`（text）

```ts
app.get("/message", (c) => {
  return c.text("Hello Hono!");
});
```

### フロント (`public/index.html`)

- `/message` を `fetch`
- 受け取った文字列を `<h1 id="heading">` に表示

```html
<script>
  fetch('/message')
    .then((resp) => resp.text())
    .then((text) => {
      const h1 = document.getElementById('heading');
      h1.textContent = text;
    });
</script>
```

### Worker 設定 (`wrangler.jsonc`)

- `main`: `src/index.ts`
- `assets.directory`: `./public`
- 静的ファイルを `ASSETS` バインディングで配信

## 4. Cloudflare Workers 設定まとめ

このプロジェクトの Worker 設定は `wrangler.jsonc` で管理します。

現在の主要設定は次のとおりです。

```jsonc
{
  "name": "hono-project",
  "main": "src/index.ts",
  "compatibility_date": "2025-12-21",
  "assets": {
    "binding": "ASSETS",
    "directory": "./public"
  },
  "observability": {
    "enabled": true
  }
}
```

各項目の意味:

- `name`
  - Worker 名。`wrangler deploy` でこの名前の Worker としてデプロイされます。
- `main`
  - Worker のエントリポイント。ここでは Hono アプリ本体 `src/index.ts`。
- `compatibility_date`
  - Workers Runtime の互換性日付。挙動の基準バージョンを固定します。
- `assets.directory`
  - 静的ファイル配信ディレクトリ。`./public` の中身を配信します。
- `assets.binding`
  - 静的アセット用バインディング名。コード側で使うときは `CloudflareBindings["ASSETS"]`。
- `observability.enabled`
  - Workers の observability（ログ/可観測性）機能を有効化。

よく使う追加設定（必要になったら `wrangler.jsonc` に追記）:

- 環境変数（公開してよい値）  
  `vars` を使う
- シークレット（APIキーなど機密値）  
  `pnpm wrangler secret put <KEY>` で登録
- Service Bindings（Worker 間通信）  
  `services` を使う
- Smart Placement  
  `placement.mode = "smart"` を有効化

## 5. 使うコマンド

```bash
# 開発
pnpm run dev

# デプロイ
pnpm run deploy

# Worker 設定から型を再生成
pnpm run cf-typegen
```

`cf-typegen` を実行すると `CloudflareBindings` 型が更新されます。  
`src/index.ts` では以下のように `Hono` の generics で利用しています。

```ts
const app = new Hono<{ Bindings: CloudflareBindings }>();
```

## 6. 公開時の Cloudflare 側セットアップ

ローカル開発（`pnpm run dev`）だけなら、Cloudflare 管理画面の設定は不要です。  
Worker を公開する場合は、初回のみ次の準備が必要です。

### 初回デプロイ前（1回だけ）

```bash
# Cloudflare へログイン（ブラウザ認証が開く）
pnpm wrangler login

# 初回デプロイ
pnpm run deploy
```

- `pnpm wrangler login` ではブラウザで OAuth 認証します。
- `workers.dev` サブドメインが未設定の場合は、初回時に設定が求められることがあります。

### 2回目以降

```bash
pnpm run deploy
```

同じ Worker 名（`wrangler.jsonc` の `name`）に再デプロイされます。

## 7. npm から pnpm に切り替えるとき

もし `npm` で作成した状態から移行する場合は次の手順です。

```bash
corepack enable
pnpm import
rm package-lock.json
pnpm install
```
