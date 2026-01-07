# メモ API

**親トピック**：[API リファレンス](/api)

メモ API は、メモの完全な CRUD 操作、および添付ファイル、関係、コメント、リアクションなどの高度な機能の管理を提供します。

## コア操作

### メモの作成

新しいメモを作成します。

```
POST /api/v1/memos
```

**認証**：必要

**リクエストボディ：**
```json
{
  "content": "これはメモの内容 #タグ",
  "visibility": "PRIVATE"
}
```

**パラメータ説明：**
- `content`（必須）：メモの内容、Markdown 対応
- `visibility`（オプション）：可視性、選択可能な値：
  - `PRIVATE`（デフォルト）：プライベート
  - `PROTECTED`：保護
  - `PUBLIC`：パブリック

**リクエスト例：**
```bash
curl -X POST https://your-memos.com/api/v1/memos \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "今日は #golang の並行プログラミングを学習した",
    "visibility": "PRIVATE"
  }'
```

**レスポンス例：**
```json
{
  "name": "memos/123",
  "uid": "abc123def456",
  "rowStatus": "ACTIVE",
  "creator": "users/1",
  "createTime": "2024-01-15T10:00:00Z",
  "updateTime": "2024-01-15T10:00:00Z",
  "displayTime": "2024-01-15T10:00:00Z",
  "content": "今日は #golang の並行プログラミングを学習した",
  "visibility": "PRIVATE",
  "pinned": false,
  "tags": ["golang"],
  "attachments": [],
  "relations": []
}
```

### メモリストの取得

メモリストをクエリします。フィルタリング、ページング、ソートに対応しています。

```
GET /api/v1/memos
```

**認証**：必要

**クエリパラメータ：**
- `page_size`（オプション）：ページごとの件数、デフォルト 10、最大 100
- `page_token`（オプション）：ページングトークン
- `filter`（オプション）：フィルタ条件（CEL 構文）

**フィルタ例：**
```bash
# タグでフィルタ
GET /api/v1/memos?filter=tag=="golang"

# 可視性でフィルタ
GET /api/v1/memos?filter=visibility=="PUBLIC"

# 組み合わせフィルタ
GET /api/v1/memos?filter=tag=="golang"&&visibility=="PUBLIC"

# 内容で検索
GET /api/v1/memos?filter=content contains "docker"

# 作成者でフィルタ
GET /api/v1/memos?filter=creator=="users/1"
```

**リクエスト例：**
```bash
curl -X GET "https://your-memos.com/api/v1/memos?page_size=20&filter=tag==%22golang%22" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**レスポンス例：**
```json
{
  "memos": [
    {
      "name": "memos/123",
      "uid": "abc123",
      "content": "今日は #golang の並行プログラミングを学習した",
      "visibility": "PRIVATE",
      "createTime": "2024-01-15T10:00:00Z",
      "tags": ["golang"]
    },
    {
      "name": "memos/124",
      "content": "#golang 学習ノート",
      "visibility": "PUBLIC"
    }
  ],
  "nextPageToken": "def456"
}
```

### 単一メモの取得

指定されたメモの詳細情報を取得します。

```
GET /api/v1/memos/{name}
```

**認証**：必要（メモの可視性による）

**パスパラメータ：**
- `name`：メモリソース名、形式：`memos/{id}`

**リクエスト例：**
```bash
curl -X GET https://your-memos.com/api/v1/memos/123 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**レスポンス例：**
```json
{
  "name": "memos/123",
  "uid": "abc123def456",
  "content": "今日は #golang の並行プログラミングを学習した",
  "visibility": "PRIVATE",
  "createTime": "2024-01-15T10:00:00Z",
  "updateTime": "2024-01-15T10:00:00Z",
  "creator": "users/1",
  "tags": ["golang"],
  "attachments": [],
  "relations": []
}
```

### メモの更新

メモの内容または属性を更新します。

```
PATCH /api/v1/memos/{name}
```

**認証**：必要（作成者または管理者のみ）

**パスパラメータ：**
- `name`：メモリソース名

**リクエストボディ：**
```json
{
  "memo": {
    "name": "memos/123",
    "content": "更新後の内容",
    "visibility": "PUBLIC",
    "pinned": true
  },
  "updateMask": {
    "paths": ["content", "visibility", "pinned"]
  }
}
```

**更新可能フィールド：**
- `content`：メモの内容
- `visibility`：可視性
- `pinned`：ピン留めの有無
- `row_status`：行ステータス（ACTIVE/ARCHIVED）
- `display_time`：表示時刻

**リクエスト例：**
```bash
curl -X PATCH https://your-memos.com/api/v1/memos/123 \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "memo": {
      "name": "memos/123",
      "content": "更新後の内容 #golang #更新"
    },
    "updateMask": {
      "paths": ["content"]
    }
  }'
```

### メモの削除

メモを完全に削除します。

```
DELETE /api/v1/memos/{name}
```

**認証**：必要（作成者または管理者のみ）

**リクエスト例：**
```bash
curl -X DELETE https://your-memos.com/api/v1/memos/123 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**レスポンス：**
```json
{}
```

**注意**：削除操作は復元できません。

## 添付ファイル管理

### メモ添付ファイルの設定

メモに添付ファイルリストを設定します（既存の添付ファイルを上書き）。

```
PATCH /api/v1/memos/{name}/attachments
```

**リクエストボディ：**
```json
{
  "attachments": [
    "attachments/456",
    "attachments/789"
  ]
}
```

### メモ添付ファイルのリスト

メモのすべての添付ファイルを取得します。

```
GET /api/v1/memos/{name}/attachments
```

**レスポンス例：**
```json
{
  "attachments": [
    {
      "name": "attachments/456",
      "uid": "file123",
      "type": "image/png",
      "size": "102400",
      "filename": "screenshot.png",
      "memo": "memos/123",
      "createTime": "2024-01-15T10:00:00Z"
    }
  ]
}
```

## メモの関係

### メモ関係の設定

メモ間の関係を確立します。

```
PATCH /api/v1/memos/{name}/relations
```

**リクエストボディ：**
```json
{
  "relations": [
    {
      "memo": "memos/123",
      "relatedMemo": "memos/456",
      "type": "REFERENCE"
    }
  ]
}
```

**関係タイプ：**
- `REFERENCE`：参照関係
- `COMMENT`：コメント関係

### メモ関係のリスト

メモのすべての関係を取得します。

```
GET /api/v1/memos/{name}/relations
```

**レスポンス例：**
```json
{
  "relations": [
    {
      "memo": "memos/123",
      "relatedMemo": "memos/456",
      "type": "REFERENCE"
    }
  ]
}
```

## コメント機能

### コメントの作成

メモにコメントを追加します。

```
POST /api/v1/memos/{name}/comments
```

**リクエストボディ：**
```json
{
  "comment": {
    "content": "これはコメントです"
  }
}
```

**レスポンス**：コメントメモオブジェクトを返します（コメント自体も memo です）

### コメントのリスト

メモのすべてのコメントを取得します。

```
GET /api/v1/memos/{name}/comments
```

**レスポンス例：**
```json
{
  "memos": [
    {
      "name": "memos/789",
      "content": "これはコメントです",
      "creator": "users/2",
      "createTime": "2024-01-15T11:00:00Z"
    }
  ]
}
```

## リアクション機能

### リアクションの追加

メモに絵文字リアクションを追加します。

```
POST /api/v1/memos/{name}/reactions
```

**リクエストボディ：**
```json
{
  "reaction": {
    "reactionType": "THUMBS_UP"
  }
}
```

**リアクションタイプ：**
- `THUMBS_UP`：👍
- `THUMBS_DOWN`：👎
- `HEART`：❤️
- `FIRE`：🔥
- `CLAPPING_HANDS`：👏
- `LAUGH`：😄
- `OK_HAND`：👌
- `ROCKET`：🚀
- `EYES`：👀
- `THINKING_FACE`：🤔
- `CLOWN_FACE`：🤡
- `QUESTION_MARK`：❓

### リアクションのリスト

メモのすべてのリアクションを取得します。

```
GET /api/v1/memos/{name}/reactions
```

**レスポンス例：**
```json
{
  "reactions": [
    {
      "id": 1,
      "creator": "users/1",
      "contentId": "memos/123",
      "reactionType": "THUMBS_UP",
      "createdTime": "2024-01-15T12:00:00Z"
    },
    {
      "id": 2,
      "creator": "users/2",
      "contentId": "memos/123",
      "reactionType": "HEART"
    }
  ]
}
```

### リアクションの削除

自分のリアクションを削除します。

```
DELETE /api/v1/memos/{name}/reactions/{reaction_id}
```

## 使用例

### Python 完全な例

```python
import requests

class MemosClient:
    def __init__(self, base_url, token):
        self.base_url = base_url
        self.headers = {
            "Authorization": f"Bearer {token}",
            "Content-Type": "application/json"
        }
    
    def create_memo(self, content, visibility="PRIVATE"):
        """メモを作成"""
        response = requests.post(
            f"{self.base_url}/api/v1/memos",
            headers=self.headers,
            json={
                "content": content,
                "visibility": visibility
            }
        )
        return response.json()
    
    def list_memos(self, filter_expr=None, page_size=10):
        """メモをリスト"""
        params = {"page_size": page_size}
        if filter_expr:
            params["filter"] = filter_expr
        
        response = requests.get(
            f"{self.base_url}/api/v1/memos",
            headers=self.headers,
            params=params
        )
        return response.json()
    
    def update_memo(self, memo_id, content):
        """メモを更新"""
        response = requests.patch(
            f"{self.base_url}/api/v1/memos/{memo_id}",
            headers=self.headers,
            json={
                "memo": {
                    "name": f"memos/{memo_id}",
                    "content": content
                },
                "updateMask": {"paths": ["content"]}
            }
        )
        return response.json()
    
    def delete_memo(self, memo_id):
        """メモを削除"""
        response = requests.delete(
            f"{self.base_url}/api/v1/memos/{memo_id}",
            headers=self.headers
        )
        return response.status_code == 200

# 使用例
client = MemosClient("https://your-memos.com", "YOUR_TOKEN")

# メモを作成
memo = client.create_memo("#python API 呼び出しを学習", "PUBLIC")
print(f"Created memo: {memo['name']}")

# メモをクエリ
memos = client.list_memos(filter_expr='tag=="python"')
print(f"Found {len(memos['memos'])} memos")

# メモを更新
memo_id = memo['name'].split('/')[-1]
client.update_memo(memo_id, "更新内容 #python #api")

# メモを削除
# client.delete_memo(memo_id)
```

---

**関連トピック**：
- [メモ管理](/features/memo-management) - メモ機能使用ガイド
- [添付ファイル API](/api/attachment) - 添付ファイルのアップロードと管理