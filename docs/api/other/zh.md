# 其他 API

**父主题**：[API 参考](/api)

本文档涵盖活动记录、快捷方式、身份提供商和实例配置等其他 API。

## 活动 API

活动 API 提供用户活动记录和时间线功能。

### 列出活动

获取活动记录列表。

```
GET /api/v1/activities
```

**认证**：需要

**查询参数：**
- `page_size`：每页数量
- `page_token`：分页令牌

**响应示例：**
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

**活动类型：**
- `MEMO_CREATE`：创建笔记
- `MEMO_UPDATE`：更新笔记
- `MEMO_DELETE`：删除笔记
- `MEMO_COMMENT`：评论笔记
- `USER_CREATE`：创建用户
- `USER_UPDATE`：更新用户

## 快捷方式 API

快捷方式 API 用于管理保存的过滤条件。

### 创建快捷方式

创建新的快捷方式。

```
POST /api/v1/shortcuts
```

**认证**：需要

**请求体：**
```json
{
  "title": "工作笔记",
  "filter": "tag==\"工作\"",
  "rowStatus": "NORMAL"
}
```

**请求示例：**
```bash
curl -X POST https://your-memos.com/api/v1/shortcuts \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "本周笔记",
    "filter": "display_time > \"2024-01-08\""
  }'
```

**响应示例：**
```json
{
  "id": 1,
  "creatorId": 1,
  "title": "本周笔记",
  "filter": "display_time > \"2024-01-08\"",
  "rowStatus": "NORMAL",
  "createTime": "2024-01-15T10:00:00Z",
  "updateTime": "2024-01-15T10:00:00Z"
}
```

### 列出快捷方式

获取当前用户的所有快捷方式。

```
GET /api/v1/shortcuts
```

**认证**：需要

**响应示例：**
```json
{
  "shortcuts": [
    {
      "id": 1,
      "title": "工作笔记",
      "filter": "tag==\"工作\"",
      "rowStatus": "NORMAL"
    },
    {
      "id": 2,
      "title": "学习笔记",
      "filter": "tag==\"学习\""
    }
  ]
}
```

### 获取快捷方式

获取指定快捷方式的详细信息。

```
GET /api/v1/shortcuts/{id}
```

**认证**：需要

### 更新快捷方式

更新快捷方式的标题或过滤条件。

```
PATCH /api/v1/shortcuts/{id}
```

**请求体：**
```json
{
  "title": "更新后的标题",
  "filter": "tag==\"新标签\""
}
```

### 删除快捷方式

删除快捷方式。

```
DELETE /api/v1/shortcuts/{id}
```

**认证**：需要（仅创建者）

**请求示例：**
```bash
curl -X DELETE https://your-memos.com/api/v1/shortcuts/1 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

## 身份提供商 API

身份提供商（IdP）API 用于配置 SSO 单点登录。

### 列出身份提供商

获取所有配置的身份提供商。

```
GET /api/v1/idps
```

**认证**：需要（HOST 角色）

**响应示例：**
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

### 创建身份提供商

配置新的 SSO 提供商。

```
POST /api/v1/idps
```

**认证**：需要（HOST 角色）

**请求体：**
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

**支持的 IdP 类型：**
- `OAUTH2`：通用 OAuth 2.0 提供商
- `OIDC`：OpenID Connect 提供商

### 更新身份提供商

更新 SSO 提供商配置。

```
PATCH /api/v1/idps/{id}
```

**认证**：需要（HOST 角色）

### 删除身份提供商

删除 SSO 提供商配置。

```
DELETE /api/v1/idps/{id}
```

**认证**：需要（HOST 角色）

## 实例配置 API

实例配置 API 用于管理系统级设置。

### 获取实例设置

获取指定的实例设置。

```
GET /api/v1/instance/settings/{key}
```

**认证**：需要（HOST 角色）

**设置键：**
- `general`：通用设置
- `storage`：存储配置
- `memo`：笔记默认设置

**响应示例：**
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
      "description": "个人笔记服务",
      "locale": "zh",
      "appearance": "system"
    }
  }
}
```

### 更新实例设置

更新系统设置。

```
PATCH /api/v1/instance/settings/{key}
```

**认证**：需要（HOST 角色）

**请求体示例：**
```json
{
  "setting": {
    "name": "instance/settings/general",
    "general": {
      "disallowSignup": true,
      "customizedProfile": {
        "name": "团队笔记"
      }
    }
  },
  "updateMask": {
    "paths": ["general.disallow_signup", "general.customized_profile.name"]
  }
}
```

**常用设置：**

**通用设置（general）：**
- `instance_url`：实例 URL
- `disallow_signup`：禁止注册
- `disallow_password_login`：禁止密码登录（强制 SSO）
- `additional_style`：自定义 CSS
- `additional_script`：自定义 JavaScript

**存储设置（storage）：**
- `storage_type`：存储类型（LOCAL/S3）
- `s3_config`：S3 配置
- `max_upload_size_mib`：最大上传大小（MiB）

**笔记设置（memo）：**
- `default_visibility`：默认可见性
- `enable_auto_compact`：启用自动压缩
- `content_length_limit_bytes`：内容长度限制

## 使用示例

### Python 综合示例

```python
import requests

class MemosOtherAPIs:
    def __init__(self, base_url, token):
        self.base_url = base_url
        self.headers = {
            "Authorization": f"Bearer {token}",
            "Content-Type": "application/json"
        }
    
    # 活动 API
    def list_activities(self, page_size=20):
        """列出活动"""
        response = requests.get(
            f"{self.base_url}/api/v1/activities",
            headers=self.headers,
            params={"page_size": page_size}
        )
        return response.json()
    
    # 快捷方式 API
    def create_shortcut(self, title, filter_expr):
        """创建快捷方式"""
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
        """列出快捷方式"""
        response = requests.get(
            f"{self.base_url}/api/v1/shortcuts",
            headers=self.headers
        )
        return response.json()
    
    def delete_shortcut(self, shortcut_id):
        """删除快捷方式"""
        response = requests.delete(
            f"{self.base_url}/api/v1/shortcuts/{shortcut_id}",
            headers=self.headers
        )
        return response.status_code == 200
    
    # 身份提供商 API
    def list_idps(self):
        """列出身份提供商"""
        response = requests.get(
            f"{self.base_url}/api/v1/idps",
            headers=self.headers
        )
        return response.json()
    
    # 实例配置 API
    def get_instance_setting(self, key):
        """获取实例设置"""
        response = requests.get(
            f"{self.base_url}/api/v1/instance/settings/{key}",
            headers=self.headers
        )
        return response.json()
    
    def update_instance_setting(self, key, settings, paths):
        """更新实例设置"""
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

# 使用示例
client = MemosOtherAPIs("https://your-memos.com", "YOUR_TOKEN")

# 查看活动
activities = client.list_activities()
print(f"Recent activities: {len(activities['activities'])}")

# 创建快捷方式
shortcut = client.create_shortcut(
    "工作笔记",
    'tag=="工作"'
)
print(f"Created shortcut: {shortcut['title']}")

# 列出快捷方式
shortcuts = client.list_shortcuts()
for s in shortcuts['shortcuts']:
    print(f"- {s['title']}: {s['filter']}")

# 获取实例设置
general_settings = client.get_instance_setting("general")
print(f"Instance URL: {general_settings['general']['instanceUrl']}")
```

---

**相关主题**：
- [标签和快捷方式](/features/tags-shortcuts) - 快捷方式功能使用指南
- [用户和权限](/features/user-management) - SSO 登录说明
