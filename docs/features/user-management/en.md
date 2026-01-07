# Users and Permissions

**Parent Topic**: [Feature Guide](/features)

Memos supports a multi-user system with comprehensive user management, authentication, and permission control features.

## User Roles

Memos defines three user roles, each with different permissions:

### HOST (Administrator)

System administrator with the highest privileges:
- Manage all users
- Access system settings
- View all public memos
- Manage instance configuration

The account created during initial deployment automatically becomes HOST.

### USER (Regular User)

Regular user permissions:
- Manage own memos
- Manage own attachments
- Modify personal settings
- View public memos

### GUEST (Visitor)

Guest role (limited functionality):
- Read-only access to public content
- Cannot create or modify content
- Requires administrator to enable guest mode

<!-- afs:image id="user-roles" key="memos-user-roles" desc="Memos user roles and permission hierarchy diagram, showing HOST, USER, and GUEST permission levels" -->

## User Management

### Creating Users

**Administrator action:**

1. Go to user management page
2. Click "Create User"
3. Fill in user information:
   - Username (required, unique)
   - Email (optional)
   - Nickname (optional)
   - Role (USER or HOST)
   - Password

**Field descriptions:**
- **username**: Login username, must be unique, can only contain letters, numbers, and underscores
- **email**: Email address for notifications and password reset
- **nickname**: Display name
- **role**: User role
- **password**: Login password

### Viewing User List

Administrators can view all users:
- Username
- Role
- Creation time
- Update time

Supports search by username and filter by role.

### Updating Users

Administrators can update user information:
- Modify nickname
- Modify email
- Modify role
- Reset password

Regular users can update their own:
- Nickname
- Email
- Password
- Personal settings

### Deleting Users

Administrators can delete user accounts. Deletion will:
- Delete user account
- Preserve memos created by the user (transfer to administrator or mark as anonymous)

**Note**: At least one HOST user must be retained.

## Authentication

### Login Methods

Memos supports multiple login methods:

#### Username and Password Login

The most basic login method:
1. Enter username
2. Enter password
3. Click login

#### SSO Single Sign-On

Supports login through external Identity Providers (IdP):
- OAuth 2.0
- OIDC (OpenID Connect)

Requires administrator to configure IdP in system settings.

### JWT Token

After successful login, the system issues a JWT access token:

**Token characteristics:**
- Validity period: 15 minutes
- Automatic refresh mechanism
- Stored in browser cookies
- Supports cross-origin authentication

**Token format:**
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

### Personal Access Token (PAT)

Personal access tokens are used for API and script access:

**Creating PAT:**
1. Go to personal settings
2. Select "Personal Access Tokens"
3. Click "Create Token"
4. Set token name and expiration time
5. Save token (displayed only once)

**Using PAT:**
```bash
curl -H "Authorization: Bearer <PAT>" \
  https://your-memos.com/api/v1/memos
```

**PAT characteristics:**
- Long-term validity (expiration time can be set)
- Suitable for API calls and automation scripts
- Can be revoked at any time
- Each user can create multiple PATs

<!-- afs:image id="auth-flow" key="memos-auth-flow" desc="Memos authentication flow diagram, showing login, JWT token issuance, and PAT usage flow" -->

## User Settings

### General Settings

Each user can configure personal settings:

**Interface settings:**
- Language
- Theme: Light/Dark/Auto
- Layout: List view/Waterfall view

**Memo settings:**
- Default visibility
- Memo sorting method
- Editor preferences

**Notification settings:**
- Email notifications
- Comment notifications
- Reaction notifications

### Getting Settings

Get specific settings through API:

```bash
GET /api/v1/users/{user}/settings/{setting_key}
```

### Updating Settings

```bash
PATCH /api/v1/users/{user}/settings/{setting_key}
```

### Setting Types

Supported setting types:
- `general`: General settings
- `memo`: Memo settings
- `notification`: Notification settings

## User Statistics

### Viewing Personal Statistics

Each user can view their own statistics:
- Total memos
- Total attachments
- Storage space usage
- Creation timeline

### Viewing All User Statistics

Administrators can view statistics for all users:
```bash
GET /api/v1/users:stats
```

## Permission Control

### Memo Permissions

Memo access permissions are determined by visibility and ownership:

| Visibility | Creator | Other Users | Guest |
|------------|---------|-------------|-------|
| PRIVATE | Read/Write | No access | No access |
| PROTECTED | Read/Write | Readable with link | Readable with link |
| PUBLIC | Read/Write | Read | Read |

### API Permissions

API endpoint permission control:
- **Public endpoints**: No authentication required (e.g., login, registration)
- **Authenticated endpoints**: Requires valid token
- **Administrator endpoints**: Requires HOST role

### Resource Ownership

Users can only manage their own resources:
- Memos: Can only edit/delete memos they created
- Attachments: Can only delete attachments they uploaded
- Settings: Can only modify their own settings

Administrator exception: Can manage all users' resources.

## Security Recommendations

### Password Security

1. **Use strong passwords**: At least 8 characters, including letters, numbers, and special characters
2. **Change regularly**: Recommended to change every 3-6 months
3. **Don't share**: Don't share accounts with others

### PAT Security

1. **Limit permissions**: Only create necessary PATs
2. **Set expiration**: Set reasonable expiration time for PATs
3. **Regular audits**: Regularly review and revoke unnecessary PATs
4. **Secure storage**: Don't hardcode PATs in code

### Session Security

1. **Log out promptly**: Log out promptly after using public devices
2. **HTTPS**: Use HTTPS for encrypted transmission in production environment
3. **CORS configuration**: Configure appropriate cross-origin policies

---

**Related Topics**:
- [Authentication API](/api/auth) - Authentication API documentation
- [User API](/api/user) - User management API documentation