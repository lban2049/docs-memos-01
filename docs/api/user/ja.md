# ユーザー API

**親トピック**：[API リファレンス](/api)

ユーザー API は、ユーザー管理、構成、設定、統計機能を提供します。

## ユーザー管理

### ユーザー一覧の取得

すべてのユーザーリストを取得します(管理者権限が必要)。

```
GET /api/v1/users
```

**認証**：必要(HOST ロール)

**リクエスト例:**
```bash
curl -X GET https://your-memos.com/api/v1/users \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**レスポンス例:**
```json
{
  "users": [
    {
      "name": "users/1",
      "uid": "abc123",
      "role": "HOST",
      "username": "admin",
      "email": "admin@example.com",
      "nickname": "Administrator",
      "createTime": "2024-01-01T00:00:00Z"
    },
    {
      "name": "users/2",
      "uid": "def456",
      "role": "USER",
      "username": "john",
      "email": "john@example.com"
    }
  ]
}
```

### ユーザーの取得

指定されたユーザーの情報を取得します。

```
GET /api/v1/users/{name}
```

**認証**：必要

**パスパラメータ:**
- `name`：ユーザーリソース名、形式：`users/{id}` または `users/{username}`

**リクエスト例:**
```bash
# ID で取得
curl -X GET https://your-memos.com/api/v1/users/1 \
  -H "Authorization: Bearer YOUR_TOKEN"

# ユーザー名で取得
curl -X GET https://your-memos.com/api/v1/users/john \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**レスポンス例:**
```json
{
  "name": "users/1",
  "uid": "abc123",
  "role": "USER",
  "username": "john",
  "email": "john@example.com",
  "nickname": "John Doe",
  "avatarUrl": "https://...",
  "description": "個人プロフィール",
  "createTime": "2024-01-01T00:00:00Z",
  "updateTime": "2024-01-15T10:00:00Z"
}
```

### ユーザーの作成

新しいユーザーを作成します(管理者権限が必要)。

```
POST /api/v1/users
```

**認証**：必要(HOST ロール)

**リクエストボディ:**
```json
{
  "user": {
    "username": "newuser",
    "email": "newuser@example.com",
    "nickname": "New User",
    "role": "USER",
    "password": "secure-password"
  }
}
```

**フィールド説明:**
- `username`(必須)：ユーザー名、一意
- `email`(オプション)：メールアドレス
- `nickname`(オプション)：表示名
- `role`(必須)：ユーザーロール、選択肢：`USER`、`HOST`
- `password`(必須)：ログインパスワード

**リクエスト例:**
```bash
curl -X POST https://your-memos.com/api/v1/users \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "user": {
      "username": "alice",
      "email": "alice@example.com",
      "role": "USER",
      "password": "password123"
    }
  }'
```

### ユーザーの更新

ユーザー情報を更新します。

```
PATCH /api/v1/users/{name}
```

**認証**：必要(本人または管理者)

**リクエストボディ:**
```json
{
  "user": {
    "name": "users/2",
    "email": "newemail@example.com",
    "nickname": "Updated Nickname",
    "avatarUrl": "https://...",
    "description": "新しい個人プロフィール"
  },
  "updateMask": {
    "paths": ["email", "nickname", "description"]
  }
}
```

**更新可能なフィールド:**
- `username`：ユーザー名(管理者のみ)
- `email`：メール
- `nickname`：ニックネーム
- `avatar_url`：アバター URL
- `description`：個人プロフィール
- `role`：ロール(管理者のみ)
- `password`：パスワード

**リクエスト例:**
```bash
curl -X PATCH https://your-memos.com/api/v1/users/2 \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "user": {
      "name": "users/2",
      "nickname": "John Updated"
    },
    "updateMask": {
      "paths": ["nickname"]
    }
  }'
```

### ユーザーの削除

ユーザーを削除します(管理者権限が必要)。

```
DELETE /api/v1/users/{name}
```

**認証**：必要(HOST ロール)

**リクエスト例:**
```bash
curl -X DELETE https://your-memos.com/api/v1/users/2 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**注意**：
- 最低でも 1 人の HOST ユーザーを保持する必要があります
- ユーザーを削除しても、作成されたメモは削除されません

## ユーザー統計

### ユーザー統計の取得

指定されたユーザーの統計情報を取得します。

```
GET /api/v1/users/{name}:getStats
```

**認証**：必要

**レスポンス例:**
```json
{
  "name": "users/1",
  "memoCount": 42,
  "attachmentCount": 15,
  "storageUsage": "10485760"
}
```

### 全ユーザー統計の取得

すべてのユーザーの統計情報を取得します(管理者権限が必要)。

```
GET /api/v1/users:stats
```

**認証**：必要(HOST ロール)

**レスポンス例:**
```json
{
  "stats": [
    {
      "name": "users/1",
      "memoCount": 42,
      "attachmentCount": 15
    },
    {
      "name": "users/2",
      "memoCount": 10,
      "attachmentCount": 3
    }
  ]
}
```

## ユーザー設定

### ユーザー設定の取得

指定されたユーザー設定を取得します。

```
GET /api/v1/users/{parent}/settings/{key}
```

**認証**：必要(本人または管理者)

**パスパラメータ:**
- `parent`：ユーザーリソース名、例：`users/1`
- `key`：設定キー、例：`general`、`memo`、`notification`

**リクエスト例:**
```bash
curl -X GET https://your-memos.com/api/v1/users/1/settings/general \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**レスポンス例:**
```json
{
  "name": "users/1/settings/general",
  "general": {
    "locale": "zh",
    "appearance": "dark",
    "memoVisibility": "PRIVATE"
  }
}
```

### ユーザー設定の更新

ユーザー設定を更新します。

```
PATCH /api/v1/users/{parent}/settings/{key}
```

**リクエストボディ:**
```json
{
  "setting": {
    "name": "users/1/settings/general",
    "general": {
      "locale": "en",
      "appearance": "light"
    }
  },
  "updateMask": {
    "paths": ["general.locale", "general.appearance"]
  }
}
```

**よく使用される設定:**

**General 設定:**
- `locale`：言語(zh、en、ja など)
- `appearance`：テーマ(light、dark、system)
- `memo_visibility`：デフォルトのメモ可視性

**Memo 設定:**
- `display_with_update_time`：更新時刻で表示
- `content_length_limit`：コンテンツ長制限
- `enable_auto_compact`：自動圧縮を有効化
- `enable_double_click_edit`：ダブルクリック編集を有効化
- `enable_link_preview`：リンクプレビューを有効化

**Notification 設定:**
- `email_notifications`：メール通知
- `comment_notifications`：コメント通知
- `reaction_notifications`：リアクション通知

### ユーザー設定の一覧取得

ユーザーのすべての設定を一覧表示します。

```
GET /api/v1/users/{parent}/settings
```

**レスポンス例:**
```json
{
  "settings": [
    {
      "name": "users/1/settings/general",
      "general": {
        "locale": "zh",
        "appearance": "dark"
      }
    },
    {
      "name": "users/1/settings/memo",
      "memo": {
        "displayWithUpdateTime": true
      }
    }
  ]
}
```

## Personal Access Token

### PAT の一覧取得

ユーザーのすべての Personal Access Token を一覧表示します。

```
GET /api/v1/users/{parent}/personalAccessTokens
```

**認証**：必要(本人または管理者)

**レスポンス例:**
```json
{
  "personalAccessTokens": [
    {
      "name": "users/1/personalAccessTokens/pat-abc123",
      "description": "CI/CD 用",
      "expiresAt": "2025-01-01T00:00:00Z",
      "createdAt": "2024-01-01T00:00:00Z"
    }
  ]
}
```

注意：トークン値は含まれません。

### PAT の作成

新しい Personal Access Token を作成します。

```
POST /api/v1/users/{parent}/personalAccessTokens
```

**リクエストボディ:**
```json
{
  "description": "自動化スクリプト用",
  "expiresAt": "2025-12-31T23:59:59Z"
}
```

**レスポンス例:**
```json
{
  "personalAccessToken": {
    "name": "users/1/personalAccessTokens/pat-def456",
    "description": "自動化スクリプト用",
    "token": "memos_pat_xxxxxxxxxxxxxxxxxxxx",
    "expiresAt": "2025-12-31T23:59:59Z",
    "createdAt": "2024-01-15T10:00:00Z"
  }
}
```

**重要**：トークン値は作成時に一度だけ返されますので、大切に保管してください。

### PAT の削除

指定された Personal Access Token を削除します。

```
DELETE /api/v1/users/{parent}/personalAccessTokens/{token_name}
```

**リクエスト例:**
```bash
curl -X DELETE https://your-memos.com/api/v1/users/1/personalAccessTokens/pat-abc123 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

## 使用例

### Python ユーザー管理の例

```python
import requests

class MemosUserClient:
    def __init__(self, base_url, token):
        self.base_url = base_url
        self.headers = {
            "Authorization": f"Bearer {token}",
            "Content-Type": "application/json"
        }
    
    def get_current_user(self):
        """現在のユーザー情報を取得"""
        response = requests.get(
            f"{self.base_url}/api/v1/auth/me",
            headers=self.headers
        )
        return response.json()["user"]
    
    def update_profile(self, user_id, nickname=None, email=None):
        """プロフィールを更新"""
        data = {
            "user": {"name": f"users/{user_id}"},
            "updateMask": {"paths": []}
        }
        
        if nickname:
            data["user"]["nickname"] = nickname
            data["updateMask"]["paths"].append("nickname")
        
        if email:
            data["user"]["email"] = email
            data["updateMask"]["paths"].append("email")
        
        response = requests.patch(
            f"{self.base_url}/api/v1/users/{user_id}",
            headers=self.headers,
            json=data
        )
        return response.json()
    
    def get_stats(self, user_id):
        """ユーザー統計を取得"""
        response = requests.get(
            f"{self.base_url}/api/v1/users/{user_id}:getStats",
            headers=self.headers
        )
        return response.json()
    
    def update_settings(self, user_id, locale=None, appearance=None):
        """ユーザー設定を更新"""
        data = {
            "setting": {
                "name": f"users/{user_id}/settings/general",
                "general": {}
            },
            "updateMask": {"paths": []}
        }
        
        if locale:
            data["setting"]["general"]["locale"] = locale
            data["updateMask"]["paths"].append("general.locale")
        
        if appearance:
            data["setting"]["general"]["appearance"] = appearance
            data["updateMask"]["paths"].append("general.appearance")
        
        response = requests.patch(
            f"{self.base_url}/api/v1/users/{user_id}/settings/general",
            headers=self.headers,
            json=data
        )
        return response.json()
    
    def create_pat(self, user_id, description, expires_at):
        """Personal Access Token を作成"""
        response = requests.post(
            f"{self.base_url}/api/v1/users/{user_id}/personalAccessTokens",
            headers=self.headers,
            json={
                "description": description,
                "expiresAt": expires_at
            }
        )
        return response.json()

# 使用例
client = MemosUserClient("https://your-memos.com", "YOUR_TOKEN")

# 現在のユーザーを取得
user = client.get_current_user()
print(f"Username: {user['username']}")

# プロフィールを更新
client.update_profile(1, nickname="New Nickname")

# 統計を取得
stats = client.get_stats(1)
print(f"Memos: {stats['memoCount']}")

# 設定を更新
client.update_settings(1, locale="en", appearance="dark")

# PAT を作成
pat = client.create_pat(1, "For automation", "2025-12-31T23:59:59Z")
print(f"Token: {pat['personalAccessToken']['token']}")
```

---

**関連トピック**：
- [ユーザーと権限](/features/user-management) - ユーザー機能使用ガイド
- [認証 API](/api/auth) - 認証とトークン管理