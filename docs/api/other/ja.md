# その他の API

**親トピック**：[API リファレンス](/api)

このドキュメントでは、アクティビティ記録、ショートカット、アイデンティティプロバイダー、インスタンス設定などのその他の API について説明します。

## アクティビティ API

アクティビティ API は、ユーザーアクティビティ記録とタイムライン機能を提供します。

### アクティビティの一覧表示

アクティビティ記録のリストを取得します。

```
GET /api/v1/activities
```

**認証**：必要

**クエリパラメータ：**
- `page_size`：ページあたりの件数
- `page_token`：ページネーショントークン

**レスポンス例：**
```json
{
  "activities": [
    {
      "id": 1,
      "creatorId": 1,
      "type": "MEMO_CREATE",
      "level": "INFO",
      "payload": {
        "memoId": 123
      },
      "createTime": "2024-01-15T10:00:00Z"
    },
    {
      "id": 2,
      "creatorId": 1,
      "type": "MEMO_UPDATE",
      "level": "INFO",
      "payload": {
        "memoId": 123
      }
    }
  ]
}
```

**アクティビティタイプ：**
- `MEMO_CREATE`：メモの作成
- `MEMO_UPDATE`：メモの更新
- `MEMO_DELETE`：メモの削除
- `MEMO_COMMENT`：メモへのコメント
- `USER_CREATE`：ユーザーの作成
- `USER_UPDATE`：ユーザーの更新

## ショートカット API

ショートカット API は、保存されたフィルター条件を管理するために使用します。

### ショートカットの作成

新しいショートカットを作成します。

```
POST /api/v1/shortcuts
```

**認証**：必要

**リクエストボディ：**
```json
{
  "title": "仕事のメモ",
  "filter": "tag==\"仕事\"",
  "rowStatus": "NORMAL"
}
```

**リクエスト例：**
```bash
curl -X POST https://your-memos.com/api/v1/shortcuts \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "今週のメモ",
    "filter": "display_time > \"2024-01-08\""
  }'
```

**レスポンス例：**
```json
{
  "id": 1,
  "creatorId": 1,
  "title": "今週のメモ",
  "filter": "display_time > \"2024-01-08\"",
  "rowStatus": "NORMAL",
  "createTime": "2024-01-15T10:00:00Z",
  "updateTime": "2024-01-15T10:00:00Z"
}
```

### ショートカットの一覧表示

現在のユーザーのすべてのショートカットを取得します。

```
GET /api/v1/shortcuts
```

**認証**：必要

**レスポンス例：**
```json
{
  "shortcuts": [
    {
      "id": 1,
      "title": "仕事のメモ",
      "filter": "tag==\"仕事\"",
      "rowStatus": "NORMAL"
    },
    {
      "id": 2,
      "title": "学習メモ",
      "filter": "tag==\"学習\""
    }
  ]
}
```

### ショートカットの取得

指定したショートカットの詳細情報を取得します。

```
GET /api/v1/shortcuts/{id}
```

**認証**：必要

### ショートカットの更新

ショートカットのタイトルまたはフィルター条件を更新します。

```
PATCH /api/v1/shortcuts/{id}
```

**リクエストボディ：**
```json
{
  "title": "更新後のタイトル",
  "filter": "tag==\"新しいタグ\""
}
```

### ショートカットの削除

ショートカットを削除します。

```
DELETE /api/v1/shortcuts/{id}
```

**認証**：必要（作成者のみ）

**リクエスト例：**
```bash
curl -X DELETE https://your-memos.com/api/v1/shortcuts/1 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

## アイデンティティプロバイダー API

アイデンティティプロバイダー（IdP）API は、SSO シングルサインオンを設定するために使用します。

### アイデンティティプロバイダーの一覧表示

設定されたすべてのアイデンティティプロバイダーを取得します。

```
GET /api/v1/idps
```

**認証**：必要（HOST ロール）

**レスポンス例：**
```json
{
  "identityProviders": [
    {
      "id": 1,
      "name": "Google OAuth",
      "type": "OAUTH2",
      "identifierFilter": "",
      "config": {
        "oauth2Config": {
          "clientId": "your-client-id",
          "clientSecret": "***",
          "authUrl": "https://accounts.google.com/o/oauth2/v2/auth",
          "tokenUrl": "https://oauth2.googleapis.com/token",
          "userInfoUrl": "https://www.googleapis.com/oauth2/v2/userinfo",
          "scopes": ["openid", "email", "profile"]
        }
      }
    }
  ]
}
```

### アイデンティティプロバイダーの作成

新しい SSO プロバイダーを設定します。

```
POST /api/v1/idps
```

**認証**：必要（HOST ロール）

**リクエストボディ：**
```json
{
  "identityProvider": {
    "name": "GitHub OAuth",
    "type": "OAUTH2",
    "config": {
      "oauth2Config": {
        "clientId": "your-github-client-id",
        "clientSecret": "your-github-client-secret",
        "authUrl": "https://github.com/login/oauth/authorize",
        "tokenUrl": "https://github.com/login/oauth/access_token",
        "userInfoUrl": "https://api.github.com/user",
        "scopes": ["read:user", "user:email"]
      }
    }
  }
}
```

**サポートされている IdP タイプ：**
- `OAUTH2`：汎用 OAuth 2.0 プロバイダー
- `OIDC`：OpenID Connect プロバイダー

### アイデンティティプロバイダーの更新

SSO プロバイダーの設定を更新します。

```
PATCH /api/v1/idps/{id}
```

**認証**：必要（HOST ロール）

### アイデンティティプロバイダーの削除

SSO プロバイダーの設定を削除します。

```
DELETE /api/v1/idps/{id}
```

**認証**：必要（HOST ロール）

## インスタンス設定 API

インスタンス設定 API は、システムレベルの設定を管理するために使用します。

### インスタンス設定の取得

指定したインスタンス設定を取得します。

```
GET /api/v1/instance/settings/{key}
```

**認証**：必要（HOST ロール）

**設定キー：**
- `general`：一般設定
- `storage`：ストレージ設定
- `memo`：メモのデフォルト設定

**レスポンス例：**
```json
{
  "name": "instance/settings/general",
  "general": {
    "instanceUrl": "https://your-memos.com",
    "disallowSignup": false,
    "disallowPasswordLogin": false,
    "additionalStyle": "",
    "additionalScript": "",
    "customizedProfile": {
      "name": "My Memos",
      "logoUrl": "https://...",
      "description": "個人メモサービス",
      "locale": "zh",
      "appearance": "system"
    }
  }
}
```

### インスタンス設定の更新

システム設定を更新します。

```
PATCH /api/v1/instance/settings/{key}
```

**認証**：必要（HOST ロール）

**リクエストボディ例：**
```json
{
  "setting": {
    "name": "instance/settings/general",
    "general": {
      "disallowSignup": true,
      "customizedProfile": {
        "name": "チームメモ"
      }
    }
  },
  "updateMask": {
    "paths": ["general.disallow_signup", "general.customized_profile.name"]
  }
}
```

**よく使用される設定：**

**一般設定（general）：**
- `instance_url`：インスタンス URL
- `disallow_signup`：登録の無効化
- `disallow_password_login`：パスワードログインの無効化（SSO を強制）
- `additional_style`：カスタム CSS
- `additional_script`：カスタム JavaScript

**ストレージ設定（storage）：**
- `storage_type`：ストレージタイプ（LOCAL/S3）
- `s3_config`：S3 設定
- `max_upload_size_mib`：最大アップロードサイズ（MiB）

**メモ設定（memo）：**
- `default_visibility`：デフォルトの公開設定
- `enable_auto_compact`：自動圧縮の有効化
- `content_length_limit_bytes`：コンテンツ長の制限

## 使用例

### Python 総合例

```python
import requests

class MemosOtherAPIs:
    def __init__(self, base_url, token):
        self.base_url = base_url
        self.headers = {
            "Authorization": f"Bearer {token}",
            "Content-Type": "application/json"
        }
    
    # アクティビティ API
    def list_activities(self, page_size=20):
        """アクティビティの一覧表示"""
        response = requests.get(
            f"{self.base_url}/api/v1/activities",
            headers=self.headers,
            params={"page_size": page_size}
        )
        return response.json()
    
    # ショートカット API
    def create_shortcut(self, title, filter_expr):
        """ショートカットの作成"""
        response = requests.post(
            f"{self.base_url}/api/v1/shortcuts",
            headers=self.headers,
            json={
                "title": title,
                "filter": filter_expr
            }
        )
        return response.json()
    
    def list_shortcuts(self):
        """ショートカットの一覧表示"""
        response = requests.get(
            f"{self.base_url}/api/v1/shortcuts",
            headers=self.headers
        )
        return response.json()
    
    def delete_shortcut(self, shortcut_id):
        """ショートカットの削除"""
        response = requests.delete(
            f"{self.base_url}/api/v1/shortcuts/{shortcut_id}",
            headers=self.headers
        )
        return response.status_code == 200
    
    # アイデンティティプロバイダー API
    def list_idps(self):
        """アイデンティティプロバイダーの一覧表示"""
        response = requests.get(
            f"{self.base_url}/api/v1/idps",
            headers=self.headers
        )
        return response.json()
    
    # インスタンス設定 API
    def get_instance_setting(self, key):
        """インスタンス設定の取得"""
        response = requests.get(
            f"{self.base_url}/api/v1/instance/settings/{key}",
            headers=self.headers
        )
        return response.json()
    
    def update_instance_setting(self, key, settings, paths):
        """インスタンス設定の更新"""
        response = requests.patch(
            f"{self.base_url}/api/v1/instance/settings/{key}",
            headers=self.headers,
            json={
                "setting": {
                    "name": f"instance/settings/{key}",
                    **settings
                },
                "updateMask": {"paths": paths}
            }
        )
        return response.json()

# 使用例
client = MemosOtherAPIs("https://your-memos.com", "YOUR_TOKEN")

# アクティビティの確認
activities = client.list_activities()
print(f"Recent activities: {len(activities['activities'])}")

# ショートカットの作成
shortcut = client.create_shortcut(
    "仕事のメモ",
    'tag=="仕事"'
)
print(f"Created shortcut: {shortcut['title']}")

# ショートカットの一覧表示
shortcuts = client.list_shortcuts()
for s in shortcuts['shortcuts']:
    print(f"- {s['title']}: {s['filter']}")

# インスタンス設定の取得
general_settings = client.get_instance_setting("general")
print(f"Instance URL: {general_settings['general']['instanceUrl']}")
```

---

**関連トピック**：
- [タグとショートカット](/features/tags-shortcuts) - ショートカット機能の使用ガイド
- [ユーザーと権限](/features/user-management) - SSO ログインの説明