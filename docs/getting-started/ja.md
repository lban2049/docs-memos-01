# クイックスタート

**前提条件**：[概要](/overview) - Memos の基本概念を理解する

## Docker クイック デプロイ（推奨）

Docker を使用することが最も簡単なデプロイ方法で、1 行のコマンドだけで完了します：

```bash
docker run -d \
  --name memos \
  -p 5230:5230 \
  -v ~/.memos:/var/opt/memos \
  neosmemo/memos:stable
```

起動後、`http://localhost:5230` にアクセスして使用を開始できます！

### パラメータ説明

- `--name memos`：コンテナ名
- `-p 5230:5230`：ポートマッピング、形式は `ホストポート:コンテナポート`
- `-v ~/.memos:/var/opt/memos`：データボリュームマウント、データをホストに永続化
- `neosmemo/memos:stable`：安定版イメージを使用

## その他のデプロイ方法

### Docker Compose

本番環境に推奨、より優れた設定管理を提供します：

```yaml
version: '3'
services:
  memos:
    image: neosmemo/memos:stable
    container_name: memos
    ports:
      - "5230:5230"
    volumes:
      - ~/.memos:/var/opt/memos
    environment:
      - MEMOS_MODE=prod
      - MEMOS_PORT=5230
    restart: unless-stopped
```

`docker-compose.yml` として保存し、次のコマンドを実行します：

```bash
docker-compose up -d
```

### プリコンパイル済みバイナリファイル

[GitHub Releases](https://github.com/usememos/memos/releases) からお使いのオペレーティングシステムに適したバイナリファイルをダウンロードします：

```bash
# Linux/macOS
chmod +x memos
./memos

# Windows
memos.exe
```

### ソースコードからビルド

Go 1.25+ と Node.js 18+ が必要です：

```bash
# リポジトリをクローン
git clone https://github.com/usememos/memos.git
cd memos

# フロントエンドをビルド
cd web && pnpm install && pnpm build && cd ..

# バックエンドをビルド
go build -o memos ./cmd/memos

# 実行
./memos
```

## 環境変数設定

Memos は環境変数による設定をサポートしています：

| 変数 | デフォルト値 | 説明 |
|------|--------|------|
| `MEMOS_MODE` | `dev` | 実行モード：`dev`、`prod`、`demo` |
| `MEMOS_PORT` | `8081` | HTTP ポート |
| `MEMOS_ADDR` | `` | バインドアドレス（空の場合はすべてのアドレス） |
| `MEMOS_DATA` | `~/.memos` | データディレクトリ |
| `MEMOS_DRIVER` | `sqlite` | データベース：`sqlite`、`mysql`、`postgres` |
| `MEMOS_DSN` | `` | データベース接続文字列 |
| `MEMOS_INSTANCE_URL` | `` | インスタンスベース URL |

### MySQL を使用

```bash
docker run -d \
  --name memos \
  -p 5230:5230 \
  -e MEMOS_DRIVER=mysql \
  -e MEMOS_DSN="user:password@tcp(mysql-host:3306)/memos" \
  neosmemo/memos:stable
```

### PostgreSQL を使用

```bash
docker run -d \
  --name memos \
  -p 5230:5230 \
  -e MEMOS_DRIVER=postgres \
  -e MEMOS_DSN="postgres://user:password@postgres-host:5432/memos" \
  neosmemo/memos:stable
```

## 初回使用

1. **アプリケーションにアクセス**：ブラウザで `http://localhost:5230` を開きます

2. **管理者アカウントの作成**：初回アクセス時に管理者アカウントの作成が案内されます。ユーザー名とパスワードを入力してください

3. **メモの作成を開始**：ログイン後、すぐにメモの作成と管理を開始できます

## インストールの検証

Memos が正常に動作しているか確認します：

```bash
# ヘルスステータスを確認
curl http://localhost:5230/healthz

# 以下のように返されるはずです
{"status":"ok"}
```

## オンラインデモ

インストール前に試用したい場合は、[オンラインデモ](https://demo.usememos.com/) にアクセスできます。

## トラブルシューティング

### ポートが使用中

5230 ポートがすでに使用されている場合は、ポートマッピングを変更できます：

```bash
docker run -d \
  --name memos \
  -p 8080:5230 \
  -v ~/.memos:/var/opt/memos \
  neosmemo/memos:stable
```

その後、`http://localhost:8080` にアクセスします。

### データ永続化の問題

マウントされたデータディレクトリに正しい権限があることを確認してください：

```bash
# Linux/macOS
chmod 755 ~/.memos
```

### ログの確認

```bash
docker logs memos
```

---

**次のステップ**：
- [機能使用ガイド](/features) - Memos の各種機能の使い方を学ぶ
- [API リファレンス](/api) - API を使用した統合を開始する