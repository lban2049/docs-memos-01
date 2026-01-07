# Memos API

**Parent Topic**: [API Reference](/api)

The Memos API provides complete CRUD operations for memos, as well as management of advanced features such as attachments, relations, comments, and reactions.

## Core Operations

### Create Memo

Create a new memo.

```
POST /api/v1/memos
```

**Authentication**: Required

**Request Body:**
```json
{
  "content": "This is memo content #tag",
  "visibility": "PRIVATE"
}
```

**Parameter Description:**
- `content` (required): Memo content, supports Markdown
- `visibility` (optional): Visibility, available values:
  - `PRIVATE` (default): Private
  - `PROTECTED`: Protected
  - `PUBLIC`: Public

**Request Example:**
```bash
curl -X POST https://your-memos.com/api/v1/memos \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "Today I learned about concurrent programming in #golang",
    "visibility": "PRIVATE"
  }'
```

**Response Example:**
```json
{
  "name": "memos/123",
  "uid": "abc123def456",
  "rowStatus": "ACTIVE",
  "creator": "users/1",
  "createTime": "2024-01-15T10:00:00Z",
  "updateTime": "2024-01-15T10:00:00Z",
  "displayTime": "2024-01-15T10:00:00Z",
  "content": "Today I learned about concurrent programming in #golang",
  "visibility": "PRIVATE",
  "pinned": false,
  "tags": ["golang"],
  "attachments": [],
  "relations": []
}
```

### List Memos

Query memos list with support for filtering, pagination, and sorting.

```
GET /api/v1/memos
```

**Authentication**: Required

**Query Parameters:**
- `page_size` (optional): Number of items per page, default 10, maximum 100
- `page_token` (optional): Pagination token
- `filter` (optional): Filter condition (CEL syntax)

**Filter Examples:**
```bash
# Filter by tag
GET /api/v1/memos?filter=tag=="golang"

# Filter by visibility
GET /api/v1/memos?filter=visibility=="PUBLIC"

# Combined filters
GET /api/v1/memos?filter=tag=="golang"&&visibility=="PUBLIC"

# Search by content
GET /api/v1/memos?filter=content contains "docker"

# Filter by creator
GET /api/v1/memos?filter=creator=="users/1"
```

**Request Example:**
```bash
curl -X GET "https://your-memos.com/api/v1/memos?page_size=20&filter=tag==%22golang%22" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Response Example:**
```json
{
  "memos": [
    {
      "name": "memos/123",
      "uid": "abc123",
      "content": "Today I learned about concurrent programming in #golang",
      "visibility": "PRIVATE",
      "createTime": "2024-01-15T10:00:00Z",
      "tags": ["golang"]
    },
    {
      "name": "memos/124",
      "content": "#golang study notes",
      "visibility": "PUBLIC"
    }
  ],
  "nextPageToken": "def456"
}
```

### Get Memo

Get detailed information of a specific memo.

```
GET /api/v1/memos/{name}
```

**Authentication**: Required (depends on memo visibility)

**Path Parameters:**
- `name`: Memo resource name, format: `memos/{id}`

**Request Example:**
```bash
curl -X GET https://your-memos.com/api/v1/memos/123 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Response Example:**
```json
{
  "name": "memos/123",
  "uid": "abc123def456",
  "content": "Today I learned about concurrent programming in #golang",
  "visibility": "PRIVATE",
  "createTime": "2024-01-15T10:00:00Z",
  "updateTime": "2024-01-15T10:00:00Z",
  "creator": "users/1",
  "tags": ["golang"],
  "attachments": [],
  "relations": []
}
```

### Update Memo

Update memo content or properties.

```
PATCH /api/v1/memos/{name}
```

**Authentication**: Required (creator or admin only)

**Path Parameters:**
- `name`: Memo resource name

**Request Body:**
```json
{
  "memo": {
    "name": "memos/123",
    "content": "Updated content",
    "visibility": "PUBLIC",
    "pinned": true
  },
  "updateMask": {
    "paths": ["content", "visibility", "pinned"]
  }
}
```

**Updatable Fields:**
- `content`: Memo content
- `visibility`: Visibility
- `pinned`: Whether pinned
- `row_status`: Row status (ACTIVE/ARCHIVED)
- `display_time`: Display time

**Request Example:**
```bash
curl -X PATCH https://your-memos.com/api/v1/memos/123 \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "memo": {
      "name": "memos/123",
      "content": "Updated content #golang #update"
    },
    "updateMask": {
      "paths": ["content"]
    }
  }'
```

### Delete Memo

Permanently delete a memo.

```
DELETE /api/v1/memos/{name}
```

**Authentication**: Required (creator or admin only)

**Request Example:**
```bash
curl -X DELETE https://your-memos.com/api/v1/memos/123 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Response:**
```json
{}
```

**Note**: Delete operation is not recoverable.

## Attachment Management

### Set Memo Attachments

Set attachment list for a memo (overwriting existing attachments).

```
PATCH /api/v1/memos/{name}/attachments
```

**Request Body:**
```json
{
  "attachments": [
    "attachments/456",
    "attachments/789"
  ]
}
```

### List Memo Attachments

Get all attachments of a memo.

```
GET /api/v1/memos/{name}/attachments
```

**Response Example:**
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

## Memo Relations

### Set Memo Relations

Establish relations between memos.

```
PATCH /api/v1/memos/{name}/relations
```

**Request Body:**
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

**Relation Types:**
- `REFERENCE`: Reference relation
- `COMMENT`: Comment relation

### List Memo Relations

Get all relations of a memo.

```
GET /api/v1/memos/{name}/relations
```

**Response Example:**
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

## Comment Feature

### Create Comment

Add a comment to a memo.

```
POST /api/v1/memos/{name}/comments
```

**Request Body:**
```json
{
  "comment": {
    "content": "This is a comment"
  }
}
```

**Response**: Returns comment memo object (the comment itself is also a memo)

### List Comments

Get all comments of a memo.

```
GET /api/v1/memos/{name}/comments
```

**Response Example:**
```json
{
  "memos": [
    {
      "name": "memos/789",
      "content": "This is a comment",
      "creator": "users/2",
      "createTime": "2024-01-15T11:00:00Z"
    }
  ]
}
```

## Reaction Feature

### Add Reaction

Add an emoji reaction to a memo.

```
POST /api/v1/memos/{name}/reactions
```

**Request Body:**
```json
{
  "reaction": {
    "reactionType": "THUMBS_UP"
  }
}
```

**Reaction Types:**
- `THUMBS_UP`: 👍
- `THUMBS_DOWN`: 👎
- `HEART`: ❤️
- `FIRE`: 🔥
- `CLAPPING_HANDS`: 👏
- `LAUGH`: 😄
- `OK_HAND`: 👌
- `ROCKET`: 🚀
- `EYES`: 👀
- `THINKING_FACE`: 🤔
- `CLOWN_FACE`: 🤡
- `QUESTION_MARK`: ❓

### List Reactions

Get all reactions of a memo.

```
GET /api/v1/memos/{name}/reactions
```

**Response Example:**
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

### Delete Reaction

Delete your own reaction.

```
DELETE /api/v1/memos/{name}/reactions/{reaction_id}
```

## Usage Examples

### Complete Python Example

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
        """Create memo"""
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
        """List memos"""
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
        """Update memo"""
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
        """Delete memo"""
        response = requests.delete(
            f"{self.base_url}/api/v1/memos/{memo_id}",
            headers=self.headers
        )
        return response.status_code == 200

# Usage example
client = MemosClient("https://your-memos.com", "YOUR_TOKEN")

# Create memo
memo = client.create_memo("Learning #python API calls", "PUBLIC")
print(f"Created memo: {memo['name']}")

# Query memos
memos = client.list_memos(filter_expr='tag=="python"')
print(f"Found {len(memos['memos'])} memos")

# Update memo
memo_id = memo['name'].split('/')[-1]
client.update_memo(memo_id, "Updated content #python #api")

# Delete memo
# client.delete_memo(memo_id)
```

---

**Related Topics**:
- [Memo Management](/features/memo-management) - Memo feature usage guide
- [Attachment API](/api/attachment) - Attachment upload and management