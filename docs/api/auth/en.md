# Authentication API

**Parent Topic**: [API Reference](/api)

The Authentication API provides user login, logout, token refresh, and user information retrieval functionality.

## API Endpoints

### Get Current User Information

Retrieve information about the currently authenticated user.

```
GET /api/v1/auth/me
```

**Authentication**: Valid access token required

**Request Example:**
```bash
curl -X GET https://your-memos.com/api/v1/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Response Example:**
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

### Sign In

Authenticate using username/password or SSO.

```
POST /api/v1/auth/signin
```

**Authentication**: No authentication required (public endpoint)

#### Username/Password Sign In

**Request Body:**
```json
{
  "passwordCredentials": {
    "username": "john",
    "password": "your-password"
  }
}
```

**Request Example:**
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

**Response Example:**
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

After successful sign-in:
- Returns a short-lived access token (15-minute validity)
- Server sets an HttpOnly Cookie to store the refresh token
- Client should store the access token in memory (do not store in localStorage)

#### SSO Sign In

**Request Body:**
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

**Field Descriptions:**
- `idpId`: Identity provider ID (configured in system settings)
- `code`: SSO authorization code
- `redirectUri`: OAuth redirect URI
- `codeVerifier`: PKCE code verifier (optional, recommended for enhanced security)

### Sign Out

Terminate the user's authentication session.

```
POST /api/v1/auth/signout
```

**Authentication**: Valid access token required

**Request Example:**
```bash
curl -X POST https://your-memos.com/api/v1/auth/signout \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Response:**
```json
{}
```

Sign-out operation:
- Revokes the refresh token
- Clears authentication cookies
- Invalidates the current access token

### Refresh Token

Exchange a refresh token for a new access token.

```
POST /api/v1/auth/refresh
```

**Authentication**: Valid refresh token required (automatically read from Cookie)

**Request Body:**
```json
{}
```

**Request Example:**
```bash
curl -X POST https://your-memos.com/api/v1/auth/refresh \
  -H "Content-Type: application/json" \
  --cookie "refresh-token=..."
  -d '{}'
```

**Response Example:**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "expiresAt": "2024-01-15T10:30:00Z"
}
```

## Authentication Flows

### Username/Password Authentication Flow

<!-- afs:image id="password-auth-flow" key="memos-password-auth-flow" desc="Username/password authentication flow diagram showing the complete flow of login, token issuance, and refresh" -->

1. **User Sign-In**
   - Client sends username and password to `/api/v1/auth/signin`
   - Server validates credentials

2. **Token Issuance**
   - Returns access token upon successful validation (15 minutes)
   - Sets HttpOnly Cookie to store refresh token

3. **Using Access Token**
   - Client includes access token in subsequent requests
   - Format: `Authorization: Bearer <access_token>`

4. **Token Refresh**
   - Before access token expires, call `/api/v1/auth/refresh`
   - Use refresh token from Cookie to obtain new access token

5. **Sign Out**
   - Call `/api/v1/auth/signout`
   - Clear refresh token and cookies

### SSO Authentication Flow

<!-- afs:image id="sso-auth-flow" key="memos-sso-auth-flow" desc="SSO single sign-on flow diagram showing OAuth/OIDC authentication flow" -->

1. **Initiate SSO Sign-In**
   - Client redirects to SSO provider authorization page
   - Includes `redirect_uri` and optional `code_challenge` (PKCE)

2. **User Authorization**
   - User logs in and authorizes at SSO provider
   - SSO provider redirects back to application with authorization code

3. **Token Exchange**
   - Client sends authorization code to `/api/v1/auth/signin`
   - Server exchanges access token with SSO provider

4. **Token Issuance**
   - Server validates user information
   - Returns Memos access token and sets refresh token Cookie

## Personal Access Token (PAT)

PAT is a long-lived API token suitable for scripts and automation scenarios.

### Create PAT

```
POST /api/v1/users/{user}/personalAccessTokens
```

**Request Body:**
```json
{
  "description": "For CI/CD scripts",
  "expiresAt": "2025-01-15T00:00:00Z"
}
```

**Response Example:**
```json
{
  "personalAccessToken": {
    "name": "users/1/personalAccessTokens/pat-abc123",
    "description": "For CI/CD scripts",
    "token": "memos_pat_xxxxxxxxxxxx",
    "expiresAt": "2025-01-15T00:00:00Z",
    "createdAt": "2024-01-15T10:00:00Z"
  }
}
```

**Important**: The token value is only returned once upon creation. Please save it securely.

### List PATs

```
GET /api/v1/users/{user}/personalAccessTokens
```

**Response Example:**
```json
{
  "personalAccessTokens": [
    {
      "name": "users/1/personalAccessTokens/pat-abc123",
      "description": "For CI/CD scripts",
      "expiresAt": "2025-01-15T00:00:00Z",
      "createdAt": "2024-01-15T10:00:00Z"
    }
  ]
}
```

Note: The list does not include token values, only metadata.

### Delete PAT

```
DELETE /api/v1/users/{user}/personalAccessTokens/{token_name}
```

Immediately revokes the specified PAT.

### Using PAT

PAT is used the same way as an access token:

```bash
curl -X GET https://your-memos.com/api/v1/memos \
  -H "Authorization: Bearer memos_pat_xxxxxxxxxxxx"
```

## Security Best Practices

### Access Token Security

1. **In-Memory Storage**: Store access tokens in memory variables, not in localStorage
2. **Short-Lived**: Leverage the 15-minute short-lived nature to reduce leakage risk
3. **Auto-Refresh**: Proactively refresh tokens before they expire

### PAT Security

1. **Limited Use Cases**: Only create PATs for automation scripts
2. **Set Expiration**: Do not create permanently valid PATs
3. **Regular Rotation**: Periodically delete old PATs and create new ones
4. **Environment Variables**: Do not hard-code PATs in code, use environment variables

### HTTPS

Production environments must use HTTPS to prevent token theft during transmission.

### PKCE

It is recommended to use PKCE (Proof Key for Code Exchange) for SSO sign-in to enhance security:

1. Client generates `code_verifier`
2. Calculates `code_challenge = BASE64URL(SHA256(code_verifier))`
3. Authorization request includes `code_challenge`
4. Token exchange includes `code_verifier`

## Error Handling

### Common Errors

**401 Unauthorized**
```json
{
  "code": 16,
  "message": "unauthenticated: access token is invalid or expired"
}
```

**Causes**:
- Access token is invalid or expired
- Access token not provided
- PAT has been revoked

**Solutions**:
- Check token format
- Refresh access token
- Sign in again

**403 Forbidden**
```json
{
  "code": 7,
  "message": "permission denied"
}
```

**Causes**:
- Insufficient user permissions
- Attempting to access another user's resources

**Solutions**:
- Verify user role
- Verify resource ownership

## Usage Examples

### JavaScript Complete Authentication Flow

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
      credentials: 'include', // Include cookies
      body: JSON.stringify({
        passwordCredentials: { username, password }
      })
    });

    const data = await response.json();
    this.accessToken = data.accessToken;

    // Set up auto-refresh
    const expiresIn = new Date(data.accessTokenExpiresAt) - new Date();
    setTimeout(() => this.refreshToken(), expiresIn - 60000); // Refresh 1 minute early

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

// Usage example
const client = new MemosAuthClient('https://your-memos.com');
await client.signIn('john', 'password');

// Subsequent API calls
fetch(`${client.baseUrl}/api/v1/memos`, {
  headers: client.getAuthHeaders()
});
```

---

**Related Topics**:
- [User API](/api/user) - User management and PAT management
- [Users and Permissions](/features/user-management) - User and permissions feature description