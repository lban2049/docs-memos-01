# API Reference

**Prerequisites**:
- [Overview](/overview) - Understand the basic concepts of Memos
- [User and Permissions](/features/user-management) - Understand the authentication mechanism

Memos provides complete REST API and gRPC API, supporting programmatic access and integration of all core features.

## API Overview

Memos adopts a dual-protocol design, supporting:

- **Connect RPC**: For browser clients, an HTTP-based RPC protocol
- **REST API (gRPC-Gateway)**: Standard HTTP/JSON API with good compatibility

Both protocols use the same service implementation, with identical API functionality.

<!-- afs:image id="api-architecture" key="memos-api-architecture" desc="Memos API architecture diagram, showing the relationship between Connect RPC and REST API, and their interaction with backend services" -->

## Basic Information

### API Endpoints

**Base URL:**
```
https://your-memos-instance.com/api/v1
```

**Protocol Formats:**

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

### Authentication

All authenticated API requests must include a token in the HTTP request header:

```
Authorization: Bearer <token>
```

Two token types are supported:

1. **JWT Access Token**: Short-term token (15 minutes), obtained through login
2. **Personal Access Token (PAT)**: Long-term token, created in user settings

See [Authentication API](/api/auth) for details.

### Request Format

**Content-Type:**
```
Content-Type: application/json
```

**Request Body Example:**
```json
{
  "content": "This is a memo",
  "visibility": "PRIVATE"
}
```

### Response Format

**Success Response:**
```json
{
  "name": "memos/1",
  "uid": "abc123",
  "content": "This is a memo",
  "visibility": "PRIVATE",
  "createTime": "2024-01-15T10:00:00Z",
  "updateTime": "2024-01-15T10:00:00Z"
}
```

**Error Response:**
```json
{
  "code": 5,
  "message": "memo not found",
  "details": []
}
```

### HTTP Status Codes

| Status Code | Description |
|-------------|-------------|
| 200 | Request successful |
| 201 | Created successfully |
| 400 | Bad request parameters |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Resource not found |
| 500 | Server error |

## API Categories

Memos APIs are organized by functional modules:

### Authentication

- **Authentication API**: Login, registration, token management
- See: [Authentication API](/api/auth)

### Core Features

- **Memo API**: CRUD operations for memos, queries, attachments, relations, comments
- See: [Memo API](/api/memo)

- **User API**: User management, configuration, settings, statistics
- See: [User API](/api/user)

- **Attachment API**: File upload, download, management
- See: [Attachment API](/api/attachment)

### Auxiliary Features

- **Activity API**: Activity logs and timeline
- **Shortcut API**: Shortcut management
- **Identity Provider API**: SSO configuration
- **Instance API**: System settings and configuration
- See: [Other APIs](/api/other)

## Resource Naming

Memos follows Google API resource naming conventions:

**Resource Format:**
```
{collection}/{id}
```

**Examples:**
```
memos/123          # Memo resource
users/456          # User resource
attachments/789    # Attachment resource
```

**Nested Resources:**
```
users/456/settings/general      # User settings
memos/123/attachments           # Memo attachments
memos/123/comments              # Memo comments
```

## Pagination

List APIs support pagination:

**Request Parameters:**
- `page_size`: Number of items per page (default 10, maximum 100)
- `page_token`: Pagination token (obtained from previous page response)

**Example:**
```bash
GET /api/v1/memos?page_size=20&page_token=abc123
```

**Response:**
```json
{
  "memos": [...],
  "nextPageToken": "def456"
}
```

**Iterating Through All Pages:**
```bash
# First page
GET /api/v1/memos?page_size=20

# Second page (using returned nextPageToken)
GET /api/v1/memos?page_size=20&page_token=def456

# Continue until nextPageToken is empty
```

## Filtering and Sorting

### Filtering

Use the `filter` parameter for conditional filtering:

```bash
GET /api/v1/memos?filter=tag=="golang"
GET /api/v1/memos?filter=visibility=="PUBLIC"
GET /api/v1/memos?filter=tag=="golang"&&visibility=="PUBLIC"
```

Filter syntax uses CEL (Common Expression Language), see [Tags and Shortcuts](/features/tags-shortcuts) for details.

### Sorting

Some APIs support the `order_by` parameter:

```bash
GET /api/v1/memos?order_by=create_time desc
GET /api/v1/memos?order_by=update_time asc
```

## Field Masks

Update operations use Field Mask to specify fields to update:

```bash
PATCH /api/v1/memos/123
Content-Type: application/json

{
  "memo": {
    "name": "memos/123",
    "content": "Updated content"
  },
  "update_mask": {
    "paths": ["content"]
  }
}
```

## Batch Operations

Memos currently does not directly support batch operations; APIs must be called individually.

Consider using concurrent requests to improve efficiency (be mindful of concurrency limits).

## Rate Limiting

To prevent abuse, Memos may implement rate limiting policies:

- Maximum of 60 requests per minute per IP
- Returns 429 Too Many Requests when limit exceeded
- Response headers include rate limit information:
  - `X-RateLimit-Limit`: Limit count
  - `X-RateLimit-Remaining`: Remaining count
  - `X-RateLimit-Reset`: Reset time

## CORS Cross-Origin

Memos allows cross-origin requests from all origins by default (recommended to configure whitelist in production).

**Preflight Request:**
```
OPTIONS /api/v1/memos
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Authorization, Content-Type
```

**Response Headers:**
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, PATCH, DELETE
Access-Control-Allow-Headers: Authorization, Content-Type
```

## Usage Examples

### cURL

```bash
# Create a memo
curl -X POST https://your-memos.com/api/v1/memos \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "This is a memo",
    "visibility": "PRIVATE"
  }'

# Get memo list
curl -X GET https://your-memos.com/api/v1/memos \
  -H "Authorization: Bearer YOUR_TOKEN"

# Update a memo
curl -X PATCH https://your-memos.com/api/v1/memos/123 \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "memo": {
      "name": "memos/123",
      "content": "Updated content"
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

# Create a memo
response = requests.post(
    f"{API_BASE}/memos",
    headers=headers,
    json={
        "content": "This is a memo",
        "visibility": "PRIVATE"
    }
)
print(response.json())

# Get memo list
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

// Create a memo
fetch(`${API_BASE}/memos`, {
  method: 'POST',
  headers: headers,
  body: JSON.stringify({
    content: 'This is a memo',
    visibility: 'PRIVATE'
  })
})
  .then(res => res.json())
  .then(data => console.log(data));

// Get memo list
fetch(`${API_BASE}/memos`, {
  method: 'GET',
  headers: headers
})
  .then(res => res.json())
  .then(data => console.log(data));
```

## Protocol Buffers Definition

Memos uses Protocol Buffers to define APIs:

**Source File Location:**
```
proto/api/v1/*.proto
```

**Main Services:**
- `memo_service.proto` - Memo service
- `user_service.proto` - User service
- `auth_service.proto` - Authentication service
- `attachment_service.proto` - Attachment service
- And more...

**Generated Code:**
- Go: `proto/gen/api/v1/`
- TypeScript: `web/src/types/proto/api/v1/`

## API Changes and Versioning

Memos API follows semantic versioning:

- **Major Version (v1)**: Current stable version
- **Breaking Changes**: Will be announced in advance with migration guides
- **New Features**: Backward compatible

**API Version Paths:**
```
/api/v1/*  # Current version
/api/v2/*  # Future version (if breaking changes occur)
```

---

**Sub-documents**:
- [Authentication API](/api/auth) - User authentication and token management
- [Memo API](/api/memo) - Complete memo API
- [User API](/api/user) - User management API
- [Attachment API](/api/attachment) - Attachment management API
- [Other APIs](/api/other) - Other feature APIs

**Related Topics**:
- [Feature Usage Guide](/features) - Learn how to use various features