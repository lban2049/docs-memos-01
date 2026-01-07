# User API

**Parent Topic**: [API Reference](/api)

The User API provides user management, configuration, settings, and statistics functionality.

## User Management

### List Users

Get a list of all users (requires administrator privileges).

```
GET /api/v1/users
```

**Authentication**: Required (HOST role)

**Request Example:**
```bash
curl -X GET https://your-memos.com/api/v1/users \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Response Example:**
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

### Get User

Get information for a specific user.

```
GET /api/v1/users/{name}
```

**Authentication**: Required

**Path Parameters:**
- `name`: User resource name, format: `users/{id}` or `users/{username}`

**Request Example:**
```bash
# Get by ID
curl -X GET https://your-memos.com/api/v1/users/1 \
  -H "Authorization: Bearer YOUR_TOKEN"

# Get by username
curl -X GET https://your-memos.com/api/v1/users/john \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Response Example:**
```json
{
  "name": "users/1",
  "uid": "abc123",
  "role": "USER",
  "username": "john",
  "email": "john@example.com",
  "nickname": "John Doe",
  "avatarUrl": "https://...",
  "description": "Personal bio",
  "createTime": "2024-01-01T00:00:00Z",
  "updateTime": "2024-01-15T10:00:00Z"
}
```

### Create User

Create a new user (requires administrator privileges).

```
POST /api/v1/users
```

**Authentication**: Required (HOST role)

**Request Body:**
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

**Field Descriptions:**
- `username` (required): Username, must be unique
- `email` (optional): Email address
- `nickname` (optional): Display name
- `role` (required): User role, valid values: `USER`, `HOST`
- `password` (required): Login password

**Request Example:**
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

### Update User

Update user information.

```
PATCH /api/v1/users/{name}
```

**Authentication**: Required (self or administrator)

**Request Body:**
```json
{
  "user": {
    "name": "users/2",
    "email": "newemail@example.com",
    "nickname": "Updated Nickname",
    "avatarUrl": "https://...",
    "description": "New personal bio"
  },
  "updateMask": {
    "paths": ["email", "nickname", "description"]
  }
}
```

**Updatable Fields:**
- `username`: Username (administrator only)
- `email`: Email
- `nickname`: Nickname
- `avatar_url`: Avatar URL
- `description`: Personal bio
- `role`: Role (administrator only)
- `password`: Password

**Request Example:**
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

### Delete User

Delete a user (requires administrator privileges).

```
DELETE /api/v1/users/{name}
```

**Authentication**: Required (HOST role)

**Request Example:**
```bash
curl -X DELETE https://your-memos.com/api/v1/users/2 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Note:**
- At least one HOST user must be retained
- Deleting a user does not delete their created memos

## User Statistics

### Get User Stats

Get statistics for a specific user.

```
GET /api/v1/users/{name}:getStats
```

**Authentication**: Required

**Response Example:**
```json
{
  "name": "users/1",
  "memoCount": 42,
  "attachmentCount": 15,
  "storageUsage": "10485760"
}
```

### Get All Users Stats

Get statistics for all users (requires administrator privileges).

```
GET /api/v1/users:stats
```

**Authentication**: Required (HOST role)

**Response Example:**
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

## User Settings

### Get User Setting

Get a specific user setting.

```
GET /api/v1/users/{parent}/settings/{key}
```

**Authentication**: Required (self or administrator)

**Path Parameters:**
- `parent`: User resource name, e.g., `users/1`
- `key`: Setting key, e.g., `general`, `memo`, `notification`

**Request Example:**
```bash
curl -X GET https://your-memos.com/api/v1/users/1/settings/general \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Response Example:**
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

### Update User Setting

Update user settings.

```
PATCH /api/v1/users/{parent}/settings/{key}
```

**Request Body:**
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

**Common Settings:**

**General Settings:**
- `locale`: Language (zh, en, ja, etc.)
- `appearance`: Theme (light, dark, system)
- `memo_visibility`: Default memo visibility

**Memo Settings:**
- `display_with_update_time`: Display with update time
- `content_length_limit`: Content length limit
- `enable_auto_compact`: Enable auto compact
- `enable_double_click_edit`: Enable double-click edit
- `enable_link_preview`: Enable link preview

**Notification Settings:**
- `email_notifications`: Email notifications
- `comment_notifications`: Comment notifications
- `reaction_notifications`: Reaction notifications

### List User Settings

List all settings for a user.

```
GET /api/v1/users/{parent}/settings
```

**Response Example:**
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

### List PATs

List all Personal Access Tokens for a user.

```
GET /api/v1/users/{parent}/personalAccessTokens
```

**Authentication**: Required (self or administrator)

**Response Example:**
```json
{
  "personalAccessTokens": [
    {
      "name": "users/1/personalAccessTokens/pat-abc123",
      "description": "For CI/CD",
      "expiresAt": "2025-01-01T00:00:00Z",
      "createdAt": "2024-01-01T00:00:00Z"
    }
  ]
}
```

Note: Token values are not included.

### Create PAT

Create a new Personal Access Token.

```
POST /api/v1/users/{parent}/personalAccessTokens
```

**Request Body:**
```json
{
  "description": "For automation scripts",
  "expiresAt": "2025-12-31T23:59:59Z"
}
```

**Response Example:**
```json
{
  "personalAccessToken": {
    "name": "users/1/personalAccessTokens/pat-def456",
    "description": "For automation scripts",
    "token": "memos_pat_xxxxxxxxxxxxxxxxxxxx",
    "expiresAt": "2025-12-31T23:59:59Z",
    "createdAt": "2024-01-15T10:00:00Z"
  }
}
```

**Important**: The token value is only returned once during creation. Please save it securely.

### Delete PAT

Delete a specific Personal Access Token.

```
DELETE /api/v1/users/{parent}/personalAccessTokens/{token_name}
```

**Request Example:**
```bash
curl -X DELETE https://your-memos.com/api/v1/users/1/personalAccessTokens/pat-abc123 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

## Usage Examples

### Python User Management Example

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
        """Get current user information"""
        response = requests.get(
            f"{self.base_url}/api/v1/auth/me",
            headers=self.headers
        )
        return response.json()["user"]
    
    def update_profile(self, user_id, nickname=None, email=None):
        """Update profile"""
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
        """Get user statistics"""
        response = requests.get(
            f"{self.base_url}/api/v1/users/{user_id}:getStats",
            headers=self.headers
        )
        return response.json()
    
    def update_settings(self, user_id, locale=None, appearance=None):
        """Update user settings"""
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
        """Create Personal Access Token"""
        response = requests.post(
            f"{self.base_url}/api/v1/users/{user_id}/personalAccessTokens",
            headers=self.headers,
            json={
                "description": description,
                "expiresAt": expires_at
            }
        )
        return response.json()

# Usage example
client = MemosUserClient("https://your-memos.com", "YOUR_TOKEN")

# Get current user
user = client.get_current_user()
print(f"Username: {user['username']}")

# Update profile
client.update_profile(1, nickname="New Nickname")

# Get statistics
stats = client.get_stats(1)
print(f"Memos: {stats['memoCount']}")

# Update settings
client.update_settings(1, locale="en", appearance="dark")

# Create PAT
pat = client.create_pat(1, "For automation", "2025-12-31T23:59:59Z")
print(f"Token: {pat['personalAccessToken']['token']}")
```

---

**Related Topics**:
- [Users and Permissions](/features/user-management) - User features guide
- [Authentication API](/api/auth) - Authentication and token management