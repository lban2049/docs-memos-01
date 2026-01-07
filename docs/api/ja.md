# API リファレンス

**前提条件**:
- [概要](/overview) - Memos の基本概念を理解する
- [ユーザーと権限](/features/user-management) - 認証メカニズムを理解する

Memos は完全な REST API と gRPC API を提供し、すべてのコア機能へのプログラマティックなアクセスと統合をサポートしています。

## API 概要

Memos はデュアルプロトコル設計を採用し、以下の両方をサポートしています:

- **Connect RPC**: ブラウザクライアント向け、HTTP ベースの RPC プロトコル
- **REST API (gRPC-Gateway)**: 標準的な HTTP/JSON API、高い互換性

両方のプロトコルは同じサービス実装を使用し、API 機能は完全に一致しています。

<!-- afs:image id="api-architecture" key="memos-api-architecture" desc="Memos API アーキテクチャ図、Connect RPC と REST API の関係、およびバックエンドサービスとの連携を示す" -->

## 基本情報

### API エンドポイント

**ベース URL:**
```
https://your-memos-instance.com/api/v1
```

**プロトコル形式:**

REST API:
```
GET /api/v1/memos
POST /api/v1/memos
```

Connect RPC:
```
POST /memos.api.v1.MemoService/CreateMemo
POST /memos.api.v1.MemoService/ListMemos
```

### 認証方式

認証が必要なすべての API リクエストには、HTTP リクエストヘッダーにトークンを含める必要があります:

```
Authorization: Bearer <token>
```

2 種類のトークンタイプをサポート:

1. **JWT Access Token**: 短期トークン (15 分)、ログインで取得
2. **Personal Access Token (PAT)**: 長期トークン、ユーザー設定で作成

詳細は [認証 API](/api/auth) を参照してください。

### リクエスト形式

**Content-Type:**
```
Content-Type: application/json
```

**リクエストボディの例:**
```json
{
  "content": "これはメモです",
  "visibility": "PRIVATE"
}
```

### レスポンス形式

**成功レスポンス:**
```json
{
  "name": "memos/1",
  "uid": "abc123",
  "content": "これはメモです",
  "visibility": "PRIVATE",
  "createTime": "2024-01-15T10:00:00Z",
  "updateTime": "2024-01-15T10:00:00Z"
}
```

**エラーレスポンス:**
```json
{
  "code": 5,
  "message": "memo not found",
  "details": []
}
```

### HTTP ステータスコード

| ステータスコード | 説明 |
|--------|------|
| 200 | リクエスト成功 |
| 201 | 作成成功 |
| 400 | リクエストパラメータエラー |
| 401 | 未認証 |
| 403 | 権限なし |
| 404 | リソースが存在しない |
| 500 | サーバーエラー |

## API 分類

Memos API は機能モジュールごとに分類されています:

### 認証関連

- **認証 API**: ログイン、登録、トークン管理
- 詳細: [認証 API](/api/auth)

### コア機能

- **メモ API**: メモの CRUD 操作、クエリ、添付、関係、コメント
- 詳細: [メモ API](/api/memo)

- **ユーザー API**: ユーザー管理、設定、統計
- 詳細: [ユーザー API](/api/user)

- **添付ファイル API**: ファイルのアップロード、ダウンロード、管理
- 詳細: [添付ファイル API](/api/attachment)

### 補助機能

- **アクティビティ API**: アクティビティ記録とタイムライン
- **ショートカット API**: ショートカット管理
- **ID プロバイダー API**: SSO 設定
- **インスタンス API**: システム設定と構成
- 詳細: [その他の API](/api/other)

## リソース命名

Memos は Google API リソース命名規約に従っています:

**リソース形式:**
```
{collection}/{id}
```

**例:**
```
memos/123          # メモリソース
users/456          # ユーザーリソース
attachments/789    # 添付ファイルリソース
```

**ネストされたリソース:**
```
users/456/settings/general      # ユーザー設定
memos/123/attachments           # メモの添付ファイル
memos/123/comments              # メモのコメント
```

## ページネーション

リスト API はページネーションをサポートしています:

**リクエストパラメータ:**
- `page_size`: 1 ページあたりの数量 (デフォルト 10、最大 100)
- `page_token`: ページネーショントークン (前のページのレスポンスから取得)

**例:**
```bash
GET /api/v1/memos?page_size=20&page_token=abc123
```

**レスポンス:**
```json
{
  "memos": [...],
  "nextPageToken": "def456"
}
```

**すべてのページを取得:**
```bash
# 最初のページ
GET /api/v1/memos?page_size=20

# 2 ページ目 (返された nextPageToken を使用)
GET /api/v1/memos?page_size=20&page_token=def456

# nextPageToken が空になるまで続ける
```

## フィルタリングとソート

### フィルタリング

`filter` パラメータを使用して条件フィルタリング:

```bash
GET /api/v1/memos?filter=tag=="golang"
GET /api/v1/memos?filter=visibility=="PUBLIC"
GET /api/v1/memos?filter=tag=="golang"&&visibility=="PUBLIC"
```

フィルタ構文は CEL (Common Expression Language) を使用します。詳細は [タグとショートカット](/features/tags-shortcuts) を参照してください。

### ソート

一部の API は `order_by` パラメータをサポート:

```bash
GET /api/v1/memos?order_by=create_time desc
GET /api/v1/memos?order_by=update_time asc
```

## フィールドマスク

更新操作では Field Mask を使用して更新するフィールドを指定します:

```bash
PATCH /api/v1/memos/123
Content-Type: application/json

{
  "memo": {
    "name": "memos/123",
    "content": "更新後の内容"
  },
  "update_mask": {
    "paths": ["content"]
  }
}
```

## バッチ操作

Memos は現在バッチ操作を直接サポートしていません。個別に API を呼び出す必要があります。

並行リクエストを使用して効率を向上させることをお勧めします (並行制限に注意)。

## API レート制限

悪用を防ぐため、Memos はレート制限ポリシーを実施する場合があります:

- IP ごとに 1 分間あたり最大 60 リクエスト
- 制限を超えると 429 Too Many Requests が返される
- レスポンスヘッダーにはレート制限情報が含まれます:
  - `X-RateLimit-Limit`: 制限数
  - `X-RateLimit-Remaining`: 残り数
  - `X-RateLimit-Reset`: リセット時間

## CORS クロスオリジン

Memos はデフォルトですべてのオリジンからのクロスオリジンリクエストを許可します (本番環境ではホワイトリストの設定を推奨)。

**プリフライトリクエスト:**
```
OPTIONS /api/v1/memos
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Authorization, Content-Type
```

**レスポンスヘッダー:**
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, PATCH, DELETE
Access-Control-Allow-Headers: Authorization, Content-Type
```

## 使用例

### cURL

```bash
# メモを作成
curl -X POST https://your-memos.com/api/v1/memos \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "これはメモです",
    "visibility": "PRIVATE"
  }'

# メモリストを取得
curl -X GET https://your-memos.com/api/v1/memos \
  -H "Authorization: Bearer YOUR_TOKEN"

# メモを更新
curl -X PATCH https://your-memos.com/api/v1/memos/123 \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "memo": {
      "name": "memos/123",
      "content": "更新後の内容"
    },
    "update_mask": {"paths": ["content"]}
  }'
```

### Python

```python
import requests

API_BASE = "https://your-memos.com/api/v1"
TOKEN = "YOUR_TOKEN"

headers = {
    "Authorization": f"Bearer {TOKEN}",
    "Content-Type": "application/json"
}

# メモを作成
response = requests.post(
    f"{API_BASE}/memos",
    headers=headers,
    json={
        "content": "これはメモです",
        "visibility": "PRIVATE"
    }
)
print(response.json())

# メモリストを取得
response = requests.get(
    f"{API_BASE}/memos",
    headers=headers
)
print(response.json())
```

### JavaScript

```javascript
const API_BASE = 'https://your-memos.com/api/v1';
const TOKEN = 'YOUR_TOKEN';

const headers = {
  'Authorization': `Bearer ${TOKEN}`,
  'Content-Type': 'application/json'
};

// メモを作成
fetch(`${API_BASE}/memos`, {
  method: 'POST',
  headers: headers,
  body: JSON.stringify({
    content: 'これはメモです',
    visibility: 'PRIVATE'
  })
})
  .then(res => res.json())
  .then(data => console.log(data));

// メモリストを取得
fetch(`${API_BASE}/memos`, {
  method: 'GET',
  headers: headers
})
  .then(res => res.json())
  .then(data => console.log(data));
```

## Protocol Buffers 定義

Memos は Protocol Buffers を使用して API を定義しています:

**ソースファイルの場所:**
```
proto/api/v1/*.proto
```

**主要サービス:**
- `memo_service.proto` - メモサービス
- `user_service.proto` - ユーザーサービス
- `auth_service.proto` - 認証サービス
- `attachment_service.proto` - 添付ファイルサービス
- その他...

**生成されたコード:**
- Go: `proto/gen/api/v1/`
- TypeScript: `web/src/types/proto/api/v1/`

## API 変更とバージョン

Memos API はセマンティックバージョニングに従っています:

- **メジャーバージョン (v1)**: 現在の安定版
- **破壊的変更**: 事前に通知し、移行ガイドを提供
- **新機能追加**: 後方互換性を保持

**API バージョンパス:**
```
/api/v1/*  # 現在のバージョン
/api/v2/*  # 将来のバージョン (破壊的変更がある場合)
```

---

**サブドキュメント**:
- [認証 API](/api/auth) - ユーザー認証とトークン管理
- [メモ API](/api/memo) - メモの完全な API
- [ユーザー API](/api/user) - ユーザー管理 API
- [添付ファイル API](/api/attachment) - 添付ファイル管理 API
- [その他の API](/api/other) - その他の機能 API

**関連トピック**:
- [機能使用ガイド](/features) - 各機能の使用方法を理解する