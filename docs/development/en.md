# Development Guide

**Prerequisites**: [Architecture Overview](/architecture) - Understanding Memos' technical architecture

This document provides essential guidelines for Memos development environment setup, contribution workflow, and coding standards.

## Environment Requirements

### Backend Development

- **Go**: 1.25 or higher
- **Git**: For version control
- **Make**: For build commands (optional)

### Frontend Development

- **Node.js**: 18 or higher
- **pnpm**: Recommended package manager

### Database (Optional)

- **MySQL**: 8.0+ (for MySQL testing)
- **PostgreSQL**: 13+ (for PostgreSQL testing)

## Quick Start

### 1. Clone Repository

```bash
git clone https://github.com/usememos/memos.git
cd memos
```

### 2. Start Backend Development Server

```bash
# Using SQLite (default)
go run ./cmd/memos --mode dev --port 8081

# Using MySQL
DRIVER=mysql DSN="user:pass@tcp(localhost:3306)/memos" \
  go run ./cmd/memos --mode dev --port 8081

# Using PostgreSQL
DRIVER=postgres DSN="postgres://user:pass@localhost:5432/memos" \
  go run ./cmd/memos --mode dev --port 8081
```

The backend service will start at `http://localhost:8081`.

### 3. Start Frontend Development Server

```bash
cd web
pnpm install
pnpm dev
```

The frontend development server will start at `http://localhost:3000`, with API requests automatically proxied to the backend.

### 4. Access Application

Open `http://localhost:3000` in your browser.

## Development Commands

### Backend Commands

```bash
# Run all tests
go test ./...

# Run tests for specific package
go test ./store/...
go test ./server/router/api/v1/...

# Code formatting
go fmt ./...
goimports -w .

# Code linting
golangci-lint run

# Build binary
go build -o memos ./cmd/memos
```

### Frontend Commands

```bash
cd web

# Install dependencies
pnpm install

# Start development server
pnpm dev

# Type checking
pnpm lint

# Auto-fix lint issues
pnpm lint:fix

# Format code
pnpm format

# Build for production
pnpm build

# Build and copy to backend
pnpm release
```

### Protocol Buffers Commands

After modifying `.proto` files, regenerate code:

```bash
cd proto
buf generate

# Lint proto files
buf lint

# Check breaking changes
buf breaking --against .git#main
```

This generates:
- Go code: `proto/gen/api/v1/`
- TypeScript code: `web/src/types/proto/api/v1/`

## Project Structure

```
memos/
├── cmd/                    # Entry points
│   └── memos/              # Main program
├── server/                 # Server code
│   ├── router/             # Routes and API
│   │   ├── api/v1/         # API v1 implementation
│   │   ├── frontend/       # Frontend static file serving
│   │   └── fileserver/     # File serving
│   ├── auth/               # Authentication
│   └── runner/             # Background tasks
├── store/                  # Data storage layer
│   ├── db/                 # Database drivers
│   │   ├── sqlite/         # SQLite implementation
│   │   ├── mysql/          # MySQL implementation
│   │   └── postgres/       # PostgreSQL implementation
│   └── migration/          # Database migrations
├── proto/                  # Protocol Buffers definitions
│   └── api/v1/             # API v1 definitions
├── plugin/                 # Plugin system
│   ├── scheduler/          # Task scheduling
│   ├── email/              # Email
│   ├── webhook/            # Webhook
│   └── storage/s3/         # S3 storage
├── internal/               # Internal packages
└── web/                    # Frontend code
    ├── src/
    │   ├── components/     # React components
    │   ├── contexts/       # React Context
    │   ├── hooks/          # React Hooks
    │   ├── pages/          # Page components
    │   └── lib/            # Utility libraries
    ├── public/             # Static assets
    └── package.json        # Frontend dependencies
```

## Development Workflow

### Adding New API Endpoint

1. **Define Protocol Buffer**

Edit `proto/api/v1/*_service.proto`:

```protobuf
service MemoService {
  rpc GetMemoStats(GetMemoStatsRequest) returns (GetMemoStatsResponse) {
    option (google.api.http) = {get: "/api/v1/{name=memos/*}:getStats"};
  }
}

message GetMemoStatsRequest {
  string name = 1;
}

message GetMemoStatsResponse {
  int32 view_count = 1;
  int32 comment_count = 2;
}
```

2. **Generate Code**

```bash
cd proto && buf generate
```

3. **Implement Service**

Implement in `server/router/api/v1/memo_service.go`:

```go
func (s *MemoService) GetMemoStats(ctx context.Context, req *apiv1.GetMemoStatsRequest) (*apiv1.GetMemoStatsResponse, error) {
    // Implementation logic
    return &apiv1.GetMemoStatsResponse{
        ViewCount: 100,
        CommentCount: 5,
    }, nil
}
```

4. **Add to Whitelist for Public Endpoints**

Edit `server/router/api/v1/acl_config.go`:

```go
var methodsAllowedWithoutAuth = []string{
    // ...
    "/memos.api.v1.MemoService/GetMemoStats",
}
```

5. **Frontend Integration**

Create or update `web/src/hooks/useMemoQueries.ts`:

```typescript
export const useMemoStats = (memoName: string) => {
  return useQuery({
    queryKey: memoKeys.stats(memoName),
    queryFn: () => memoService.getMemoStats({ name: memoName }),
  });
};
```

### Database Schema Changes

1. **Create Migration Files**

Create migration files for each database:

```
store/migration/sqlite/0.29/1__add_stats_column.sql
store/migration/mysql/0.29/1__add_stats_column.sql
store/migration/postgres/0.29/1__add_stats_column.sql
```

Example content:

```sql
-- SQLite
ALTER TABLE memo ADD COLUMN view_count INTEGER DEFAULT 0;
```

2. **Update LATEST.sql**

Update `LATEST.sql` file for each database:

```
store/migration/sqlite/LATEST.sql
store/migration/mysql/LATEST.sql
store/migration/postgres/LATEST.sql
```

3. **Update Store Interface (If Needed)**

If new query methods are needed, update `store/driver.go`.

4. **Test Migration**

```bash
go test ./store/test/...
```

### Adding Frontend Page

1. **Create Page Component**

Create new component in `web/src/pages/`:

```typescript
// NewPage.tsx
import { useQuery } from '@tanstack/react-query';

export const NewPage = () => {
  const { data, isLoading } = useQuery(...);
  
  return (
    <div>
      {/* Page content */}
    </div>
  );
};
```

2. **Add Route**

Add route in `web/src/App.tsx`.

3. **Use React Query for Data Fetching**

```typescript
import { useMemos } from '@/hooks/useMemoQueries';

const { data, isLoading } = useMemos({ filter: '...' });
```

## Coding Standards

### Go Code Standards

1. **Follow Go Standards**
   - Use `go fmt` to format code
   - Use `goimports` to manage imports

2. **Naming Conventions**
   - Package names: lowercase words, e.g., `store`, `server`
   - Exported functions: capitalized, e.g., `CreateMemo`
   - Private functions: lowercase, e.g., `validateMemo`

3. **Error Handling**
   - Use `github.com/pkg/errors` to wrap errors
   - Return gRPC status errors: `status.Errorf(codes.NotFound, "...")`

4. **Comments**
   - Exported functions must have comments (enforced by golangci-lint)
   - Use `//` for single-line comments

### TypeScript Code Standards

1. **Use Biome**
   - Run `pnpm lint` to check code
   - Run `pnpm lint:fix` for auto-fix

2. **Naming Conventions**
   - Components: PascalCase, e.g., `MemoCard`
   - Functions/Variables: camelCase, e.g., `getMemoList`
   - Types/Interfaces: PascalCase, e.g., `MemoData`

3. **Component Standards**
   - Use function components and Hooks
   - Props type definition: `interface Props { ... }`

4. **State Management**
   - Server state: use React Query
   - Client state: use React Context
   - Avoid useState for managing server data

### Git Commit Conventions

Use semantic commit messages:

```bash
# Format
<type>(<scope>): <subject>

# Examples
feat(api): add memo stats endpoint
fix(store): correct memo filter logic
docs(readme): update installation guide
refactor(auth): simplify token validation
test(memo): add memo creation tests
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `refactor`: Refactoring
- `test`: Tests
- `chore`: Build/tools

## Testing

### Backend Testing

**Run Tests:**
```bash
# All tests
go test ./...

# Specific package
go test ./store/...

# With coverage
go test -cover ./...

# Verbose output
go test -v ./store/...
```

**Test Different Databases:**
```bash
# SQLite (default)
go test ./store/...

# MySQL
DRIVER=mysql DSN="user:pass@tcp(localhost:3306)/memos_test" go test ./store/...

# PostgreSQL
DRIVER=postgres DSN="postgres://user:pass@localhost:5432/memos_test" go test ./store/...
```

**Write Tests:**
```go
func TestMemoCreation(t *testing.T) {
    ctx := context.Background()
    store := test.NewTestingStore(ctx, t)
    
    user := createTestUser(ctx, store, t)
    
    memo, err := store.CreateMemo(ctx, &store.Memo{
        CreatorID: user.ID,
        Content:   "Test memo",
    })
    
    require.NoError(t, err)
    assert.NotNil(t, memo)
    assert.Equal(t, "Test memo", memo.Content)
}
```

### Frontend Testing

Frontend primarily relies on TypeScript type checking:

```bash
cd web
pnpm lint
```

## Contribution Workflow

### 1. Fork Repository

Fork the `usememos/memos` repository on GitHub.

### 2. Create Branch

```bash
git checkout -b feature/my-new-feature
```

### 3. Develop and Test

- Write code
- Add tests
- Run tests to ensure they pass
- Follow coding standards

### 4. Commit Changes

```bash
git add .
git commit -m "feat: add my new feature"
git push origin feature/my-new-feature
```

### 5. Create Pull Request

Create a PR on GitHub describing your changes.

### 6. Code Review

Maintainers will review your code and may suggest modifications.

### 7. Merge

After review approval, your code will be merged into the main branch.

## FAQ

### Q: How to debug backend code?

A: Use VS Code's Go debugging feature, or add `fmt.Println` debug output in your code.

### Q: How to debug API calls in frontend?

A: Use browser developer tools' Network tab, or use React Query DevTools (automatically enabled in development mode).

### Q: How to reset database?

A: Delete data files and restart:
```bash
rm -rf ~/.memos
go run ./cmd/memos --mode dev
```

### Q: Frontend types not updating after proto file changes?

A: Ensure you've run `cd proto && buf generate`, then restart the frontend development server.

## Community

- **GitHub Issues**: Report bugs and feature requests
- **GitHub Discussions**: Discussions and questions
- **Discord**: Real-time communication
- **Twitter/X**: [@usememos](https://x.com/usememos)

## License

Memos is licensed under the MIT License, free to use and contribute.

---

**Related Topics**:
- [Architecture Overview](/architecture) - Understanding system architecture
- [API Reference](/api) - API design and usage