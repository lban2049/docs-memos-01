# 用户 API

**父主题**：[API 参考](/api)

用户 API 提供用户管理、配置、设置和统计功能。

## 用户管理

### 列出用户

获取所有用户列表（需要管理员权限）。

```
GET /api/v1/users
```

**认证**：需要（HOST 角色）

**请求示例：**
```bash
curl -X GET https://your-memos.com/api/v1/users \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**响应示例：**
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

### 获取用户

获取指定用户的信息。

```
GET /api/v1/users/{name}
```

**认证**：需要

**路径参数：**
- `name`：用户资源名称，格式：`users/{id}` 或 `users/{username}`

**请求示例：**
```bash
# 按 ID 获取
curl -X GET https://your-memos.com/api/v1/users/1 \
  -H "Authorization: Bearer YOUR_TOKEN"

# 按用户名获取
curl -X GET https://your-memos.com/api/v1/users/john \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**响应示例：**
```json
{
  "name": "users/1",
  "uid": "abc123",
  "role": "USER",
  "username": "john",
  "email": "john@example.com",
  "nickname": "John Doe",
  "avatarUrl": "https://...",
  "description": "个人简介",
  "createTime": "2024-01-01T00:00:00Z",
  "updateTime": "2024-01-15T10:00:00Z"
}
```

### 创建用户

创建新用户（需要管理员权限）。

```
POST /api/v1/users
```

**认证**：需要（HOST 角色）

**请求体：**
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

**字段说明：**
- `username`（必需）：用户名，唯一
- `email`（可选）：邮箱地址
- `nickname`（可选）：显示名称
- `role`（必需）：用户角色，可选值：`USER`、`HOST`
- `password`（必需）：登录密码

**请求示例：**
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

### 更新用户

更新用户信息。

```
PATCH /api/v1/users/{name}
```

**认证**：需要（自己或管理员）

**请求体：**
```json
{
  "user": {
    "name": "users/2",
    "email": "newemail@example.com",
    "nickname": "Updated Nickname",
    "avatarUrl": "https://...",
    "description": "新的个人简介"
  },
  "updateMask": {
    "paths": ["email", "nickname", "description"]
  }
}
```

**可更新字段：**
- `username`：用户名（仅管理员）
- `email`：邮箱
- `nickname`：昵称
- `avatar_url`：头像 URL
- `description`：个人简介
- `role`：角色（仅管理员）
- `password`：密码

**请求示例：**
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

### 删除用户

删除用户（需要管理员权限）。

```
DELETE /api/v1/users/{name}
```

**认证**：需要（HOST 角色）

**请求示例：**
```bash
curl -X DELETE https://your-memos.com/api/v1/users/2 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**注意**：
- 至少需要保留一个 HOST 用户
- 删除用户不会删除其创建的笔记

## 用户统计

### 获取用户统计

获取指定用户的统计信息。

```
GET /api/v1/users/{name}:getStats
```

**认证**：需要

**响应示例：**
```json
{
  "name": "users/1",
  "memoCount": 42,
  "attachmentCount": 15,
  "storageUsage": "10485760"
}
```

### 获取所有用户统计

获取所有用户的统计信息（需要管理员权限）。

```
GET /api/v1/users:stats
```

**认证**：需要（HOST 角色）

**响应示例：**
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

## 用户设置

### 获取用户设置

获取指定的用户设置。

```
GET /api/v1/users/{parent}/settings/{key}
```

**认证**：需要（自己或管理员）

**路径参数：**
- `parent`：用户资源名称，如 `users/1`
- `key`：设置键，如 `general`、`memo`、`notification`

**请求示例：**
```bash
curl -X GET https://your-memos.com/api/v1/users/1/settings/general \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**响应示例：**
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

### 更新用户设置

更新用户设置。

```
PATCH /api/v1/users/{parent}/settings/{key}
```

**请求体：**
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

**常用设置：**

**General 设置：**
- `locale`：语言（zh、en、ja 等）
- `appearance`：主题（light、dark、system）
- `memo_visibility`：默认笔记可见性

**Memo 设置：**
- `display_with_update_time`：使用更新时间显示
- `content_length_limit`：内容长度限制
- `enable_auto_compact`：启用自动压缩
- `enable_double_click_edit`：启用双击编辑
- `enable_link_preview`：启用链接预览

**Notification 设置：**
- `email_notifications`：邮件通知
- `comment_notifications`：评论通知
- `reaction_notifications`：反应通知

### 列出用户设置

列出用户的所有设置。

```
GET /api/v1/users/{parent}/settings
```

**响应示例：**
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

### 列出 PAT

列出用户的所有 Personal Access Token。

```
GET /api/v1/users/{parent}/personalAccessTokens
```

**认证**：需要（自己或管理员）

**响应示例：**
```json
{
  "personalAccessTokens": [
    {
      "name": "users/1/personalAccessTokens/pat-abc123",
      "description": "用于 CI/CD",
      "expiresAt": "2025-01-01T00:00:00Z",
      "createdAt": "2024-01-01T00:00:00Z"
    }
  ]
}
```

注意：不包含令牌值。

### 创建 PAT

创建新的 Personal Access Token。

```
POST /api/v1/users/{parent}/personalAccessTokens
```

**请求体：**
```json
{
  "description": "用于自动化脚本",
  "expiresAt": "2025-12-31T23:59:59Z"
}
```

**响应示例：**
```json
{
  "personalAccessToken": {
    "name": "users/1/personalAccessTokens/pat-def456",
    "description": "用于自动化脚本",
    "token": "memos_pat_xxxxxxxxxxxxxxxxxxxx",
    "expiresAt": "2025-12-31T23:59:59Z",
    "createdAt": "2024-01-15T10:00:00Z"
  }
}
```

**重要**：令牌值仅在创建时返回一次，请妥善保存。

### 删除 PAT

删除指定的 Personal Access Token。

```
DELETE /api/v1/users/{parent}/personalAccessTokens/{token_name}
```

**请求示例：**
```bash
curl -X DELETE https://your-memos.com/api/v1/users/1/personalAccessTokens/pat-abc123 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

## 使用示例

### Python 用户管理示例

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
        """获取当前用户信息"""
        response = requests.get(
            f"{self.base_url}/api/v1/auth/me",
            headers=self.headers
        )
        return response.json()["user"]
    
    def update_profile(self, user_id, nickname=None, email=None):
        """更新个人资料"""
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
        """获取用户统计"""
        response = requests.get(
            f"{self.base_url}/api/v1/users/{user_id}:getStats",
            headers=self.headers
        )
        return response.json()
    
    def update_settings(self, user_id, locale=None, appearance=None):
        """更新用户设置"""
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
        """创建 Personal Access Token"""
        response = requests.post(
            f"{self.base_url}/api/v1/users/{user_id}/personalAccessTokens",
            headers=self.headers,
            json={
                "description": description,
                "expiresAt": expires_at
            }
        )
        return response.json()

# 使用示例
client = MemosUserClient("https://your-memos.com", "YOUR_TOKEN")

# 获取当前用户
user = client.get_current_user()
print(f"Username: {user['username']}")

# 更新资料
client.update_profile(1, nickname="New Nickname")

# 获取统计
stats = client.get_stats(1)
print(f"Memos: {stats['memoCount']}")

# 更新设置
client.update_settings(1, locale="en", appearance="dark")

# 创建 PAT
pat = client.create_pat(1, "For automation", "2025-12-31T23:59:59Z")
print(f"Token: {pat['personalAccessToken']['token']}")
```

---

**相关主题**：
- [用户和权限](/features/user-management) - 用户功能使用指南
- [认证 API](/api/auth) - 认证和令牌管理
