# API 参考

**前置条件**：
- [概述](/overview) - 了解 Memos 的基本概念
- [用户和权限](/features/user-management) - 了解认证机制

Memos 提供完整的 REST API 和 gRPC API，支持所有核心功能的编程访问和集成。

## API 概览

Memos 采用双协议设计，同时支持：

- **Connect RPC**：用于浏览器客户端，基于 HTTP 的 RPC 协议
- **REST API（gRPC-Gateway）**：标准的 HTTP/JSON API，兼容性好

两种协议使用相同的服务实现，API 功能完全一致。

<!-- afs:image id="api-architecture" key="memos-api-architecture" desc="Memos API 架构图，展示 Connect RPC 和 REST API 的关系，以及与后端服务的交互" -->

## 基础信息

### API 端点

**基础 URL：**
```
https://your-memos-instance.com/api/v1
```

**协议格式：**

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

### 认证方式

所有需要认证的 API 请求都需要在 HTTP 请求头中携带令牌：

```
Authorization: Bearer <token>
```

支持两种令牌类型：

1. **JWT Access Token**：短期令牌（15 分钟），通过登录获取
2. **Personal Access Token (PAT)**：长期令牌，在用户设置中创建

详见 [认证 API](/api/auth)。

### 请求格式

**Content-Type：**
```
Content-Type: application/json
```

**请求体示例：**
```json
{
  "content": "这是一条笔记",
  "visibility": "PRIVATE"
}
```

### 响应格式

**成功响应：**
```json
{
  "name": "memos/1",
  "uid": "abc123",
  "content": "这是一条笔记",
  "visibility": "PRIVATE",
  "createTime": "2024-01-15T10:00:00Z",
  "updateTime": "2024-01-15T10:00:00Z"
}
```

**错误响应：**
```json
{
  "code": 5,
  "message": "memo not found",
  "details": []
}
```

### HTTP 状态码

| 状态码 | 说明 |
|--------|------|
| 200 | 请求成功 |
| 201 | 创建成功 |
| 400 | 请求参数错误 |
| 401 | 未认证 |
| 403 | 无权限 |
| 404 | 资源不存在 |
| 500 | 服务器错误 |

## API 分类

Memos API 按功能模块分类：

### 认证相关

- **认证 API**：登录、注册、令牌管理
- 详见：[认证 API](/api/auth)

### 核心功能

- **笔记 API**：笔记的 CRUD 操作、查询、附件、关系、评论
- 详见：[笔记 API](/api/memo)

- **用户 API**：用户管理、配置、设置、统计
- 详见：[用户 API](/api/user)

- **附件 API**：文件上传、下载、管理
- 详见：[附件 API](/api/attachment)

### 辅助功能

- **活动 API**：活动记录和时间线
- **快捷方式 API**：快捷方式管理
- **身份提供商 API**：SSO 配置
- **实例 API**：系统设置和配置
- 详见：[其他 API](/api/other)

## 资源命名

Memos 遵循 Google API 资源命名规范：

**资源格式：**
```
{collection}/{id}
```

**示例：**
```
memos/123          # 笔记资源
users/456          # 用户资源
attachments/789    # 附件资源
```

**嵌套资源：**
```
users/456/settings/general      # 用户设置
memos/123/attachments           # 笔记附件
memos/123/comments              # 笔记评论
```

## 分页

列表 API 支持分页：

**请求参数：**
- `page_size`：每页数量（默认 10，最大 100）
- `page_token`：分页令牌（从上一页响应中获取）

**示例：**
```bash
GET /api/v1/memos?page_size=20&page_token=abc123
```

**响应：**
```json
{
  "memos": [...],
  "nextPageToken": "def456"
}
```

**遍历所有页：**
```bash
# 第一页
GET /api/v1/memos?page_size=20

# 第二页（使用返回的 nextPageToken）
GET /api/v1/memos?page_size=20&page_token=def456

# 继续直到 nextPageToken 为空
```

## 过滤和排序

### 过滤

使用 `filter` 参数进行条件过滤：

```bash
GET /api/v1/memos?filter=tag=="golang"
GET /api/v1/memos?filter=visibility=="PUBLIC"
GET /api/v1/memos?filter=tag=="golang"&&visibility=="PUBLIC"
```

过滤语法使用 CEL（Common Expression Language），详见 [标签和快捷方式](/features/tags-shortcuts)。

### 排序

部分 API 支持 `order_by` 参数：

```bash
GET /api/v1/memos?order_by=create_time desc
GET /api/v1/memos?order_by=update_time asc
```

## 字段掩码

更新操作使用 Field Mask 指定要更新的字段：

```bash
PATCH /api/v1/memos/123
Content-Type: application/json

{
  "memo": {
    "name": "memos/123",
    "content": "更新后的内容"
  },
  "update_mask": {
    "paths": ["content"]
  }
}
```

## 批量操作

Memos 当前不直接支持批量操作，需要逐个调用 API。

建议使用并发请求提高效率（注意并发限制）。

## API 限流

为防止滥用，Memos 可能实施限流策略：

- 每个 IP 每分钟最多 60 个请求
- 超过限制返回 429 Too Many Requests
- 响应头包含限流信息：
  - `X-RateLimit-Limit`：限制数量
  - `X-RateLimit-Remaining`：剩余数量
  - `X-RateLimit-Reset`：重置时间

## CORS 跨域

Memos 默认允许所有来源的跨域请求（生产环境建议配置白名单）。

**预检请求：**
```
OPTIONS /api/v1/memos
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Authorization, Content-Type
```

**响应头：**
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, PATCH, DELETE
Access-Control-Allow-Headers: Authorization, Content-Type
```

## 使用示例

### cURL

```bash
# 创建笔记
curl -X POST https://your-memos.com/api/v1/memos \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "这是一条笔记",
    "visibility": "PRIVATE"
  }'

# 获取笔记列表
curl -X GET https://your-memos.com/api/v1/memos \
  -H "Authorization: Bearer YOUR_TOKEN"

# 更新笔记
curl -X PATCH https://your-memos.com/api/v1/memos/123 \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "memo": {
      "name": "memos/123",
      "content": "更新后的内容"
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

# 创建笔记
response = requests.post(
    f"{API_BASE}/memos",
    headers=headers,
    json={
        "content": "这是一条笔记",
        "visibility": "PRIVATE"
    }
)
print(response.json())

# 获取笔记列表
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

// 创建笔记
fetch(`${API_BASE}/memos`, {
  method: 'POST',
  headers: headers,
  body: JSON.stringify({
    content: '这是一条笔记',
    visibility: 'PRIVATE'
  })
})
  .then(res => res.json())
  .then(data => console.log(data));

// 获取笔记列表
fetch(`${API_BASE}/memos`, {
  method: 'GET',
  headers: headers
})
  .then(res => res.json())
  .then(data => console.log(data));
```

## Protocol Buffers 定义

Memos 使用 Protocol Buffers 定义 API：

**源文件位置：**
```
proto/api/v1/*.proto
```

**主要服务：**
- `memo_service.proto` - 笔记服务
- `user_service.proto` - 用户服务
- `auth_service.proto` - 认证服务
- `attachment_service.proto` - 附件服务
- 等等...

**生成代码：**
- Go: `proto/gen/api/v1/`
- TypeScript: `web/src/types/proto/api/v1/`

## API 变更和版本

Memos API 遵循语义化版本：

- **主版本（v1）**：当前稳定版本
- **破坏性变更**：会提前通知并提供迁移指南
- **新增功能**：向后兼容

**API 版本路径：**
```
/api/v1/*  # 当前版本
/api/v2/*  # 未来版本（如有破坏性变更）
```

---

**子文档**：
- [认证 API](/api/auth) - 用户认证和令牌管理
- [笔记 API](/api/memo) - 笔记的完整 API
- [用户 API](/api/user) - 用户管理 API
- [附件 API](/api/attachment) - 附件管理 API
- [其他 API](/api/other) - 其他功能 API

**相关主题**：
- [功能使用指南](/features) - 了解各功能的使用方法
