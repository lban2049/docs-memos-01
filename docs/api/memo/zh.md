# 笔记 API

**父主题**：[API 参考](/api)

笔记 API 提供笔记的完整 CRUD 操作，以及附件、关系、评论和反应等高级功能的管理。

## 核心操作

### 创建笔记

创建一条新笔记。

```
POST /api/v1/memos
```

**认证**：需要

**请求体：**
```json
{
  "content": "这是笔记内容 #标签",
  "visibility": "PRIVATE"
}
```

**参数说明：**
- `content`（必需）：笔记内容，支持 Markdown
- `visibility`（可选）：可见性，可选值：
  - `PRIVATE`（默认）：私有
  - `PROTECTED`：受保护
  - `PUBLIC`：公开

**请求示例：**
```bash
curl -X POST https://your-memos.com/api/v1/memos \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "今天学习了 #golang 的并发编程",
    "visibility": "PRIVATE"
  }'
```

**响应示例：**
```json
{
  "name": "memos/123",
  "uid": "abc123def456",
  "rowStatus": "ACTIVE",
  "creator": "users/1",
  "createTime": "2024-01-15T10:00:00Z",
  "updateTime": "2024-01-15T10:00:00Z",
  "displayTime": "2024-01-15T10:00:00Z",
  "content": "今天学习了 #golang 的并发编程",
  "visibility": "PRIVATE",
  "pinned": false,
  "tags": ["golang"],
  "attachments": [],
  "relations": []
}
```

### 获取笔记列表

查询笔记列表，支持过滤、分页和排序。

```
GET /api/v1/memos
```

**认证**：需要

**查询参数：**
- `page_size`（可选）：每页数量，默认 10，最大 100
- `page_token`（可选）：分页令牌
- `filter`（可选）：过滤条件（CEL 语法）

**过滤示例：**
```bash
# 按标签过滤
GET /api/v1/memos?filter=tag=="golang"

# 按可见性过滤
GET /api/v1/memos?filter=visibility=="PUBLIC"

# 组合过滤
GET /api/v1/memos?filter=tag=="golang"&&visibility=="PUBLIC"

# 按内容搜索
GET /api/v1/memos?filter=content contains "docker"

# 按创建者过滤
GET /api/v1/memos?filter=creator=="users/1"
```

**请求示例：**
```bash
curl -X GET "https://your-memos.com/api/v1/memos?page_size=20&filter=tag==%22golang%22" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**响应示例：**
```json
{
  "memos": [
    {
      "name": "memos/123",
      "uid": "abc123",
      "content": "今天学习了 #golang 的并发编程",
      "visibility": "PRIVATE",
      "createTime": "2024-01-15T10:00:00Z",
      "tags": ["golang"]
    },
    {
      "name": "memos/124",
      "content": "#golang 学习笔记",
      "visibility": "PUBLIC"
    }
  ],
  "nextPageToken": "def456"
}
```

### 获取单条笔记

获取指定笔记的详细信息。

```
GET /api/v1/memos/{name}
```

**认证**：需要（取决于笔记可见性）

**路径参数：**
- `name`：笔记资源名称，格式：`memos/{id}`

**请求示例：**
```bash
curl -X GET https://your-memos.com/api/v1/memos/123 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**响应示例：**
```json
{
  "name": "memos/123",
  "uid": "abc123def456",
  "content": "今天学习了 #golang 的并发编程",
  "visibility": "PRIVATE",
  "createTime": "2024-01-15T10:00:00Z",
  "updateTime": "2024-01-15T10:00:00Z",
  "creator": "users/1",
  "tags": ["golang"],
  "attachments": [],
  "relations": []
}
```

### 更新笔记

更新笔记的内容或属性。

```
PATCH /api/v1/memos/{name}
```

**认证**：需要（仅创建者或管理员）

**路径参数：**
- `name`：笔记资源名称

**请求体：**
```json
{
  "memo": {
    "name": "memos/123",
    "content": "更新后的内容",
    "visibility": "PUBLIC",
    "pinned": true
  },
  "updateMask": {
    "paths": ["content", "visibility", "pinned"]
  }
}
```

**可更新字段：**
- `content`：笔记内容
- `visibility`：可见性
- `pinned`：是否置顶
- `row_status`：行状态（ACTIVE/ARCHIVED）
- `display_time`：显示时间

**请求示例：**
```bash
curl -X PATCH https://your-memos.com/api/v1/memos/123 \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "memo": {
      "name": "memos/123",
      "content": "更新后的内容 #golang #更新"
    },
    "updateMask": {
      "paths": ["content"]
    }
  }'
```

### 删除笔记

永久删除笔记。

```
DELETE /api/v1/memos/{name}
```

**认证**：需要（仅创建者或管理员）

**请求示例：**
```bash
curl -X DELETE https://your-memos.com/api/v1/memos/123 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**响应：**
```json
{}
```

**注意**：删除操作不可恢复。

## 附件管理

### 设置笔记附件

为笔记设置附件列表（覆盖现有附件）。

```
PATCH /api/v1/memos/{name}/attachments
```

**请求体：**
```json
{
  "attachments": [
    "attachments/456",
    "attachments/789"
  ]
}
```

### 列出笔记附件

获取笔记的所有附件。

```
GET /api/v1/memos/{name}/attachments
```

**响应示例：**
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

## 笔记关系

### 设置笔记关系

建立笔记之间的关系。

```
PATCH /api/v1/memos/{name}/relations
```

**请求体：**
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

**关系类型：**
- `REFERENCE`：引用关系
- `COMMENT`：评论关系

### 列出笔记关系

获取笔记的所有关系。

```
GET /api/v1/memos/{name}/relations
```

**响应示例：**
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

## 评论功能

### 创建评论

为笔记添加评论。

```
POST /api/v1/memos/{name}/comments
```

**请求体：**
```json
{
  "comment": {
    "content": "这是一条评论"
  }
}
```

**响应**：返回评论笔记对象（评论本身也是一个 memo）

### 列出评论

获取笔记的所有评论。

```
GET /api/v1/memos/{name}/comments
```

**响应示例：**
```json
{
  "memos": [
    {
      "name": "memos/789",
      "content": "这是一条评论",
      "creator": "users/2",
      "createTime": "2024-01-15T11:00:00Z"
    }
  ]
}
```

## 反应功能

### 添加反应

为笔记添加表情反应。

```
POST /api/v1/memos/{name}/reactions
```

**请求体：**
```json
{
  "reaction": {
    "reactionType": "THUMBS_UP"
  }
}
```

**反应类型：**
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

### 列出反应

获取笔记的所有反应。

```
GET /api/v1/memos/{name}/reactions
```

**响应示例：**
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

### 删除反应

删除自己的反应。

```
DELETE /api/v1/memos/{name}/reactions/{reaction_id}
```

## 使用示例

### Python 完整示例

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
        """创建笔记"""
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
        """列出笔记"""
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
        """更新笔记"""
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
        """删除笔记"""
        response = requests.delete(
            f"{self.base_url}/api/v1/memos/{memo_id}",
            headers=self.headers
        )
        return response.status_code == 200

# 使用示例
client = MemosClient("https://your-memos.com", "YOUR_TOKEN")

# 创建笔记
memo = client.create_memo("学习 #python API 调用", "PUBLIC")
print(f"Created memo: {memo['name']}")

# 查询笔记
memos = client.list_memos(filter_expr='tag=="python"')
print(f"Found {len(memos['memos'])} memos")

# 更新笔记
memo_id = memo['name'].split('/')[-1]
client.update_memo(memo_id, "更新内容 #python #api")

# 删除笔记
# client.delete_memo(memo_id)
```

---

**相关主题**：
- [笔记管理](/features/memo-management) - 笔记功能使用指南
- [附件 API](/api/attachment) - 附件上传和管理
