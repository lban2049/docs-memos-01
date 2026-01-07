# 認証 API

**親トピック**：[API リファレンス](/api)

認証 API は、ユーザーのログイン、ログアウト、トークンリフレッシュ、ユーザー情報取得機能を提供します。

## API エンドポイント

### 現在のユーザー情報の取得

現在認証されているユーザーの情報を取得します。

```
GET /api/v1/auth/me
```

**認証**：有効なアクセストークンが必要

**リクエスト例：**
```bash
curl -X GET https://your-memos.com/api/v1/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**レスポンス例：**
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

### ログイン

ユーザー名とパスワード、または SSO で認証を行います。

```
POST /api/v1/auth/signin
```

**認証**：認証不要（公開エンドポイント）

#### ユーザー名とパスワードによるログイン

**リクエストボディ：**
```json
{
  "passwordCredentials": {
    "username": "john",
    "password": "your-password"
  }
}
```

**リクエスト例：**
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

**レスポンス例：**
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

ログイン成功後：
- 短期アクセストークン（15 分間有効）が返されます
- サーバーはリフレッシュトークンを保存する HttpOnly Cookie を設定します
- クライアントはアクセストークンをメモリに保存する必要があります（localStorage に保存しないでください）

#### SSO ログイン

**リクエストボディ：**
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

**フィールド説明：**
- `idpId`：ID プロバイダー ID（システム設定で構成）
- `code`：SSO 認可コード
- `redirectUri`：OAuth リダイレクト URI
- `codeVerifier`：PKCE コード検証子（オプション、セキュリティ強化のため推奨）

### ログアウト

ユーザーの認証セッションを終了します。

```
POST /api/v1/auth/signout
```

**認証**：有効なアクセストークンが必要

**リクエスト例：**
```bash
curl -X POST https://your-memos.com/api/v1/auth/signout \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**レスポンス：**
```json
{}
```

ログアウト操作により：
- リフレッシュトークンが無効化されます
- 認証 Cookie がクリアされます
- 現在のアクセストークンが無効化されます

### トークンのリフレッシュ

リフレッシュトークンを使用して新しいアクセストークンを取得します。

```
POST /api/v1/auth/refresh
```

**認証**：有効なリフレッシュトークンが必要（Cookie から自動的に読み取られます）

**リクエストボディ：**
```json
{}
```

**リクエスト例：**
```bash
curl -X POST https://your-memos.com/api/v1/auth/refresh \
  -H "Content-Type: application/json" \
  --cookie "refresh-token=..."
  -d '{}'
```

**レスポンス例：**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "expiresAt": "2024-01-15T10:30:00Z"
}
```

## 認証フロー

### ユーザー名とパスワードによる認証フロー

<!-- afs:image id="password-auth-flow" key="memos-password-auth-flow" desc="ユーザー名とパスワードによる認証フロー図、ログイン、トークン発行、リフレッシュの完全なフローを示す" -->

1. **ユーザーログイン**
   - クライアントがユーザー名とパスワードを `/api/v1/auth/signin` に送信
   - サーバーが認証情報を検証

2. **トークン発行**
   - 検証成功後、アクセストークン（15 分間）を返します
   - リフレッシュトークンを保存する HttpOnly Cookie を設定

3. **アクセストークンの使用**
   - クライアントは後続のリクエストでアクセストークンを送信
   - 形式：`Authorization: Bearer <access_token>`

4. **トークンのリフレッシュ**
   - アクセストークンの有効期限が切れる前に `/api/v1/auth/refresh` を呼び出し
   - Cookie 内のリフレッシュトークンを使用して新しいアクセストークンを取得

5. **ログアウト**
   - `/api/v1/auth/signout` を呼び出し
   - リフレッシュトークンと Cookie をクリア

### SSO 認証フロー

<!-- afs:image id="sso-auth-flow" key="memos-sso-auth-flow" desc="SSO シングルサインオンフロー図、OAuth/OIDC 認証フローを示す" -->

1. **SSO ログインの開始**
   - クライアントが SSO プロバイダーの認可ページにリダイレクト
   - `redirect_uri` とオプションの `code_challenge`（PKCE）を含む

2. **ユーザー認可**
   - ユーザーが SSO プロバイダーでログインして認可
   - SSO プロバイダーが認可コードを含めてアプリにリダイレクト

3. **トークン交換**
   - クライアントが認可コードを `/api/v1/auth/signin` に送信
   - サーバーが SSO プロバイダーとアクセストークンを交換

4. **トークン発行**
   - サーバーがユーザー情報を検証
   - Memos アクセストークンを返し、リフレッシュトークン Cookie を設定

## Personal Access Token（PAT）

PAT は長期有効な API トークンで、スクリプトや自動化シナリオに適しています。

### PAT の作成

```
POST /api/v1/users/{user}/personalAccessTokens
```

**リクエストボディ：**
```json
{
  "description": "CI/CD スクリプト用",
  "expiresAt": "2025-01-15T00:00:00Z"
}
```

**レスポンス例：**
```json
{
  "personalAccessToken": {
    "name": "users/1/personalAccessTokens/pat-abc123",
    "description": "CI/CD スクリプト用",
    "token": "memos_pat_xxxxxxxxxxxx",
    "expiresAt": "2025-01-15T00:00:00Z",
    "createdAt": "2024-01-15T10:00:00Z"
  }
}
```

**重要**：トークン値は作成時に一度だけ返されます。安全に保管してください。

### PAT の一覧表示

```
GET /api/v1/users/{user}/personalAccessTokens
```

**レスポンス例：**
```json
{
  "personalAccessTokens": [
    {
      "name": "users/1/personalAccessTokens/pat-abc123",
      "description": "CI/CD スクリプト用",
      "expiresAt": "2025-01-15T00:00:00Z",
      "createdAt": "2024-01-15T10:00:00Z"
    }
  ]
}
```

注意：一覧にはトークン値は含まれず、メタ情報のみが表示されます。

### PAT の削除

```
DELETE /api/v1/users/{user}/personalAccessTokens/{token_name}
```

指定した PAT を即座に無効化します。

### PAT の使用

PAT はアクセストークンと同じ方法で使用します：

```bash
curl -X GET https://your-memos.com/api/v1/memos \
  -H "Authorization: Bearer memos_pat_xxxxxxxxxxxx"
```

## セキュリティのベストプラクティス

### アクセストークンのセキュリティ

1. **メモリ保存**：アクセストークンはメモリ変数に保存し、localStorage は使用しない
2. **短期有効性**：15 分間の短期特性を利用して、漏洩リスクを低減
3. **自動リフレッシュ**：トークンの有効期限が切れる前に積極的にリフレッシュ

### PAT のセキュリティ

1. **使用シナリオの制限**：自動化スクリプトのためにのみ PAT を作成
2. **有効期限の設定**：永久有効な PAT は作成しない
3. **定期的なローテーション**：定期的に古い PAT を削除して新しい PAT を作成
4. **環境変数**：コード内に PAT をハードコーディングせず、環境変数を使用

### HTTPS

本番環境では必ず HTTPS を使用し、トークンが送信中に盗まれるのを防ぎます。

### PKCE

SSO ログイン時は PKCE（Proof Key for Code Exchange）の使用を推奨してセキュリティを強化します：

1. クライアントが `code_verifier` を生成
2. `code_challenge = BASE64URL(SHA256(code_verifier))` を計算
3. 認可リクエストに `code_challenge` を含める
4. トークン交換時に `code_verifier` を含める

## エラー処理

### よくあるエラー

**401 Unauthorized**
```json
{
  "code": 16,
  "message": "unauthenticated: access token is invalid or expired"
}
```

**原因**：
- アクセストークンが無効または期限切れ
- アクセストークンが提供されていない
- PAT が無効化されている

**解決方法**：
- トークン形式を確認
- アクセストークンをリフレッシュ
- 再ログイン

**403 Forbidden**
```json
{
  "code": 7,
  "message": "permission denied"
}
```

**原因**：
- ユーザー権限が不足
- 他のユーザーのリソースへのアクセスを試行

**解決方法**：
- ユーザーロールを確認
- リソースの所有権を確認

## 使用例

### JavaScript による完全な認証フロー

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
      credentials: 'include', // Cookie を含める
      body: JSON.stringify({
        passwordCredentials: { username, password }
      })
    });

    const data = await response.json();
    this.accessToken = data.accessToken;

    // 自動リフレッシュを設定
    const expiresIn = new Date(data.accessTokenExpiresAt) - new Date();
    setTimeout(() => this.refreshToken(), expiresIn - 60000); // 1 分前にリフレッシュ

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

// 使用例
const client = new MemosAuthClient('https://your-memos.com');
await client.signIn('john', 'password');

// 後続の API 呼び出し
fetch(`${client.baseUrl}/api/v1/memos`, {
  headers: client.getAuthHeaders()
});
```

---

**関連トピック**：
- [ユーザー API](/api/user) - ユーザー管理と PAT 管理
- [ユーザーと権限](/features/user-management) - ユーザーと権限機能の説明