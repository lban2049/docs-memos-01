# 认证 API

**父主题**：[API 参考](/api)

认证 API 提供用户登录、登出、令牌刷新和用户信息获取功能。

## API 端点

### 获取当前用户信息

获取当前已认证用户的信息。

```
GET /api/v1/auth/me
```

**认证**：需要有效的访问令牌

**请求示例：**
```bash
curl -X GET https://your-memos.com/api/v1/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**响应示例：**
```json
{
  "user": {
    "name": "users/1",
    "uid": "abc123",
    "role": "USER",
    "username": "john",
    "email": "john@example.com",
    "nickname": "John Doe",
    "avatarUrl": "https://...",
    "createTime": "2024-01-01T00:00:00Z",
    "updateTime": "2024-01-15T10:00:00Z"
  }
}
```

### 登录

使用用户名密码或 SSO 进行身份认证。

```
POST /api/v1/auth/signin
```

**认证**：无需认证（公开端点）

#### 用户名密码登录

**请求体：**
```json
{
  "passwordCredentials": {
    "username": "john",
    "password": "your-password"
  }
}
```

**请求示例：**
```bash
curl -X POST https://your-memos.com/api/v1/auth/signin \
  -H "Content-Type: application/json" \
  -d '{
    "passwordCredentials": {
      "username": "john",
      "password": "your-password"
    }
  }'
```

**响应示例：**
```json
{
  "user": {
    "name": "users/1",
    "uid": "abc123",
    "role": "USER",
    "username": "john",
    "email": "john@example.com"
  },
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "accessTokenExpiresAt": "2024-01-15T10:15:00Z"
}
```

登录成功后：
- 返回短期访问令牌（15 分钟有效期）
- 服务器设置 HttpOnly Cookie 存储刷新令牌
- 客户端应将访问令牌存储在内存中（不要存到 localStorage）

#### SSO 登录

**请求体：**
```json
{
  "ssoCredentials": {
    "idpId": 1,
    "code": "authorization_code",
    "redirectUri": "https://your-app.com/callback",
    "codeVerifier": "optional-pkce-verifier"
  }
}
```

**字段说明：**
- `idpId`：身份提供商 ID（在系统设置中配置）
- `code`：SSO 授权码
- `redirectUri`：OAuth 重定向 URI
- `codeVerifier`：PKCE 代码验证器（可选，推荐使用以增强安全性）

### 登出

终止用户的认证会话。

```
POST /api/v1/auth/signout
```

**认证**：需要有效的访问令牌

**请求示例：**
```bash
curl -X POST https://your-memos.com/api/v1/auth/signout \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**响应：**
```json
{}
```

登出操作会：
- 撤销刷新令牌
- 清除认证 Cookie
- 使当前访问令牌失效

### 刷新令牌

使用刷新令牌换取新的访问令牌。

```
POST /api/v1/auth/refresh
```

**认证**：需要有效的刷新令牌（从 Cookie 自动读取）

**请求体：**
```json
{}
```

**请求示例：**
```bash
curl -X POST https://your-memos.com/api/v1/auth/refresh \
  -H "Content-Type: application/json" \
  --cookie "refresh-token=..."
  -d '{}'
```

**响应示例：**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "expiresAt": "2024-01-15T10:30:00Z"
}
```

## 认证流程

### 用户名密码认证流程

<!-- afs:image id="password-auth-flow" key="memos-password-auth-flow" desc="用户名密码认证流程图，展示登录、令牌颁发和刷新的完整流程" -->

1. **用户登录**
   - 客户端发送用户名和密码到 `/api/v1/auth/signin`
   - 服务器验证凭据

2. **令牌颁发**
   - 验证成功后返回访问令牌（15 分钟）
   - 设置 HttpOnly Cookie 存储刷新令牌

3. **使用访问令牌**
   - 客户端在后续请求中携带访问令牌
   - 格式：`Authorization: Bearer <access_token>`

4. **令牌刷新**
   - 访问令牌过期前，调用 `/api/v1/auth/refresh`
   - 使用 Cookie 中的刷新令牌获取新访问令牌

5. **登出**
   - 调用 `/api/v1/auth/signout`
   - 清除刷新令牌和 Cookie

### SSO 认证流程

<!-- afs:image id="sso-auth-flow" key="memos-sso-auth-flow" desc="SSO 单点登录流程图，展示 OAuth/OIDC 认证流程" -->

1. **发起 SSO 登录**
   - 客户端跳转到 SSO 提供商授权页面
   - 携带 `redirect_uri` 和可选的 `code_challenge`（PKCE）

2. **用户授权**
   - 用户在 SSO 提供商处登录并授权
   - SSO 提供商重定向回应用，携带授权码

3. **交换令牌**
   - 客户端将授权码发送到 `/api/v1/auth/signin`
   - 服务器与 SSO 提供商交换访问令牌

4. **令牌颁发**
   - 服务器验证用户信息
   - 返回 Memos 访问令牌和设置刷新令牌 Cookie

## Personal Access Token（PAT）

PAT 是长期有效的 API 令牌，适用于脚本和自动化场景。

### 创建 PAT

```
POST /api/v1/users/{user}/personalAccessTokens
```

**请求体：**
```json
{
  "description": "用于 CI/CD 脚本",
  "expiresAt": "2025-01-15T00:00:00Z"
}
```

**响应示例：**
```json
{
  "personalAccessToken": {
    "name": "users/1/personalAccessTokens/pat-abc123",
    "description": "用于 CI/CD 脚本",
    "token": "memos_pat_xxxxxxxxxxxx",
    "expiresAt": "2025-01-15T00:00:00Z",
    "createdAt": "2024-01-15T10:00:00Z"
  }
}
```

**重要**：令牌值仅在创建时返回一次，请妥善保存。

### 列出 PAT

```
GET /api/v1/users/{user}/personalAccessTokens
```

**响应示例：**
```json
{
  "personalAccessTokens": [
    {
      "name": "users/1/personalAccessTokens/pat-abc123",
      "description": "用于 CI/CD 脚本",
      "expiresAt": "2025-01-15T00:00:00Z",
      "createdAt": "2024-01-15T10:00:00Z"
    }
  ]
}
```

注意：列表中不包含令牌值，只显示元信息。

### 删除 PAT

```
DELETE /api/v1/users/{user}/personalAccessTokens/{token_name}
```

立即撤销指定的 PAT。

### 使用 PAT

PAT 的使用方式与访问令牌相同：

```bash
curl -X GET https://your-memos.com/api/v1/memos \
  -H "Authorization: Bearer memos_pat_xxxxxxxxxxxx"
```

## 安全最佳实践

### 访问令牌安全

1. **内存存储**：将访问令牌存储在内存变量中，不要使用 localStorage
2. **短期有效**：利用 15 分钟的短期特性，降低泄露风险
3. **自动刷新**：在令牌过期前主动刷新

### PAT 安全

1. **限制使用场景**：只为自动化脚本创建 PAT
2. **设置过期时间**：不要创建永久有效的 PAT
3. **定期轮换**：定期删除旧 PAT 并创建新 PAT
4. **环境变量**：不要在代码中硬编码 PAT，使用环境变量

### HTTPS

生产环境必须使用 HTTPS，防止令牌在传输过程中被窃取。

### PKCE

SSO 登录时建议使用 PKCE（Proof Key for Code Exchange）增强安全性：

1. 客户端生成 `code_verifier`
2. 计算 `code_challenge = BASE64URL(SHA256(code_verifier))`
3. 授权请求携带 `code_challenge`
4. 令牌交换时携带 `code_verifier`

## 错误处理

### 常见错误

**401 Unauthorized**
```json
{
  "code": 16,
  "message": "unauthenticated: access token is invalid or expired"
}
```

**原因**：
- 访问令牌无效或已过期
- 未提供访问令牌
- PAT 已被撤销

**解决方法**：
- 检查令牌格式
- 刷新访问令牌
- 重新登录

**403 Forbidden**
```json
{
  "code": 7,
  "message": "permission denied"
}
```

**原因**：
- 用户权限不足
- 尝试访问其他用户的资源

**解决方法**：
- 确认用户角色
- 确认资源所有权

## 使用示例

### JavaScript 完整认证流程

```javascript
class MemosAuthClient {
  constructor(baseUrl) {
    this.baseUrl = baseUrl;
    this.accessToken = null;
  }

  async signIn(username, password) {
    const response = await fetch(`${this.baseUrl}/api/v1/auth/signin`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      credentials: 'include', // 包含 Cookie
      body: JSON.stringify({
        passwordCredentials: { username, password }
      })
    });

    const data = await response.json();
    this.accessToken = data.accessToken;

    // 设置自动刷新
    const expiresIn = new Date(data.accessTokenExpiresAt) - new Date();
    setTimeout(() => this.refreshToken(), expiresIn - 60000); // 提前 1 分钟刷新

    return data.user;
  }

  async refreshToken() {
    const response = await fetch(`${this.baseUrl}/api/v1/auth/refresh`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      credentials: 'include'
    });

    const data = await response.json();
    this.accessToken = data.accessToken;

    const expiresIn = new Date(data.expiresAt) - new Date();
    setTimeout(() => this.refreshToken(), expiresIn - 60000);
  }

  async signOut() {
    await fetch(`${this.baseUrl}/api/v1/auth/signout`, {
      method: 'POST',
      headers: { 'Authorization': `Bearer ${this.accessToken}` },
      credentials: 'include'
    });
    this.accessToken = null;
  }

  getAuthHeaders() {
    return {
      'Authorization': `Bearer ${this.accessToken}`,
      'Content-Type': 'application/json'
    };
  }
}

// 使用示例
const client = new MemosAuthClient('https://your-memos.com');
await client.signIn('john', 'password');

// 后续 API 调用
fetch(`${client.baseUrl}/api/v1/memos`, {
  headers: client.getAuthHeaders()
});
```

---

**相关主题**：
- [用户 API](/api/user) - 用户管理和 PAT 管理
- [用户和权限](/features/user-management) - 用户和权限功能说明
