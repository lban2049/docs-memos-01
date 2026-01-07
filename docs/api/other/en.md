# Other APIs

**Parent Topic**: [API Reference](/api)

This document covers other APIs including activity logs, shortcuts, identity providers, and instance configuration.

## Activity API

The Activity API provides user activity logging and timeline functionality.

### List Activities

Retrieve a list of activity records.

```
GET /api/v1/activities
```

**Authentication**: Required

**Query Parameters:**
- `page_size`: Number of items per page
- `page_token`: Pagination token

**Response Example:**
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

**Activity Types:**
- `MEMO_CREATE`: Create memo
- `MEMO_UPDATE`: Update memo
- `MEMO_DELETE`: Delete memo
- `MEMO_COMMENT`: Comment on memo
- `USER_CREATE`: Create user
- `USER_UPDATE`: Update user

## Shortcut API

The Shortcut API is used to manage saved filter criteria.

### Create Shortcut

Create a new shortcut.

```
POST /api/v1/shortcuts
```

**Authentication**: Required

**Request Body:**
```json
{
  "title": "Work Notes",
  "filter": "tag==\"Work\"",
  "rowStatus": "NORMAL"
}
```

**Request Example:**
```bash
curl -X POST https://your-memos.com/api/v1/shortcuts \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "This Week Notes",
    "filter": "display_time > \"2024-01-08\""
  }'
```

**Response Example:**
```json
{
  "id": 1,
  "creatorId": 1,
  "title": "This Week Notes",
  "filter": "display_time > \"2024-01-08\"",
  "rowStatus": "NORMAL",
  "createTime": "2024-01-15T10:00:00Z",
  "updateTime": "2024-01-15T10:00:00Z"
}
```

### List Shortcuts

Retrieve all shortcuts for the current user.

```
GET /api/v1/shortcuts
```

**Authentication**: Required

**Response Example:**
```json
{
  "shortcuts": [
    {
      "id": 1,
      "title": "Work Notes",
      "filter": "tag==\"Work\"",
      "rowStatus": "NORMAL"
    },
    {
      "id": 2,
      "title": "Study Notes",
      "filter": "tag==\"Study\""
    }
  ]
}
```

### Get Shortcut

Retrieve detailed information about a specific shortcut.

```
GET /api/v1/shortcuts/{id}
```

**Authentication**: Required

### Update Shortcut

Update the title or filter criteria of a shortcut.

```
PATCH /api/v1/shortcuts/{id}
```

**Request Body:**
```json
{
  "title": "Updated Title",
  "filter": "tag==\"New Tag\""
}
```

### Delete Shortcut

Delete a shortcut.

```
DELETE /api/v1/shortcuts/{id}
```

**Authentication**: Required (creator only)

**Request Example:**
```bash
curl -X DELETE https://your-memos.com/api/v1/shortcuts/1 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

## Identity Provider API

The Identity Provider (IdP) API is used to configure SSO single sign-on.

### List Identity Providers

Retrieve all configured identity providers.

```
GET /api/v1/idps
```

**Authentication**: Required (HOST role)

**Response Example:**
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

### Create Identity Provider

Configure a new SSO provider.

```
POST /api/v1/idps
```

**Authentication**: Required (HOST role)

**Request Body:**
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

**Supported IdP Types:**
- `OAUTH2`: Generic OAuth 2.0 provider
- `OIDC`: OpenID Connect provider

### Update Identity Provider

Update SSO provider configuration.

```
PATCH /api/v1/idps/{id}
```

**Authentication**: Required (HOST role)

### Delete Identity Provider

Delete SSO provider configuration.

```
DELETE /api/v1/idps/{id}
```

**Authentication**: Required (HOST role)

## Instance Configuration API

The Instance Configuration API is used to manage system-level settings.

### Get Instance Setting

Retrieve the specified instance setting.

```
GET /api/v1/instance/settings/{key}
```

**Authentication**: Required (HOST role)

**Setting Keys:**
- `general`: General settings
- `storage`: Storage configuration
- `memo`: Default memo settings

**Response Example:**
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
      "description": "Personal note-taking service",
      "locale": "zh",
      "appearance": "system"
    }
  }
}
```

### Update Instance Setting

Update system settings.

```
PATCH /api/v1/instance/settings/{key}
```

**Authentication**: Required (HOST role)

**Request Body Example:**
```json
{
  "setting": {
    "name": "instance/settings/general",
    "general": {
      "disallowSignup": true,
      "customizedProfile": {
        "name": "Team Notes"
      }
    }
  },
  "updateMask": {
    "paths": ["general.disallow_signup", "general.customized_profile.name"]
  }
}
```

**Common Settings:**

**General Settings (general):**
- `instance_url`: Instance URL
- `disallow_signup`: Disallow signup
- `disallow_password_login`: Disallow password login (enforce SSO)
- `additional_style`: Custom CSS
- `additional_script`: Custom JavaScript

**Storage Settings (storage):**
- `storage_type`: Storage type (LOCAL/S3)
- `s3_config`: S3 configuration
- `max_upload_size_mib`: Maximum upload size (MiB)

**Memo Settings (memo):**
- `default_visibility`: Default visibility
- `enable_auto_compact`: Enable auto-compact
- `content_length_limit_bytes`: Content length limit

## Usage Examples

### Comprehensive Python Example

```python
import requests

class MemosOtherAPIs:
    def __init__(self, base_url, token):
        self.base_url = base_url
        self.headers = {
            "Authorization": f"Bearer {token}",
            "Content-Type": "application/json"
        }
    
    # Activity API
    def list_activities(self, page_size=20):
        """List activities"""
        response = requests.get(
            f"{self.base_url}/api/v1/activities",
            headers=self.headers,
            params={"page_size": page_size}
        )
        return response.json()
    
    # Shortcut API
    def create_shortcut(self, title, filter_expr):
        """Create shortcut"""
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
        """List shortcuts"""
        response = requests.get(
            f"{self.base_url}/api/v1/shortcuts",
            headers=self.headers
        )
        return response.json()
    
    def delete_shortcut(self, shortcut_id):
        """Delete shortcut"""
        response = requests.delete(
            f"{self.base_url}/api/v1/shortcuts/{shortcut_id}",
            headers=self.headers
        )
        return response.status_code == 200
    
    # Identity Provider API
    def list_idps(self):
        """List identity providers"""
        response = requests.get(
            f"{self.base_url}/api/v1/idps",
            headers=self.headers
        )
        return response.json()
    
    # Instance Configuration API
    def get_instance_setting(self, key):
        """Get instance setting"""
        response = requests.get(
            f"{self.base_url}/api/v1/instance/settings/{key}",
            headers=self.headers
        )
        return response.json()
    
    def update_instance_setting(self, key, settings, paths):
        """Update instance setting"""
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

# Usage example
client = MemosOtherAPIs("https://your-memos.com", "YOUR_TOKEN")

# View activities
activities = client.list_activities()
print(f"Recent activities: {len(activities['activities'])}")

# Create shortcut
shortcut = client.create_shortcut(
    "Work Notes",
    'tag=="Work"'
)
print(f"Created shortcut: {shortcut['title']}")

# List shortcuts
shortcuts = client.list_shortcuts()
for s in shortcuts['shortcuts']:
    print(f"- {s['title']}: {s['filter']}")

# Get instance settings
general_settings = client.get_instance_setting("general")
print(f"Instance URL: {general_settings['general']['instanceUrl']}")
```

---

**Related Topics**:
- [Tags and Shortcuts](/features/tags-shortcuts) - Shortcut feature usage guide
- [Users and Permissions](/features/user-management) - SSO login instructions