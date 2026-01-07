# 开发指南

**前置条件**：[架构概览](/architecture) - 了解 Memos 的技术架构

本文档提供 Memos 开发环境配置、贡献流程和编码规范的基本指南。

## 环境要求

### 后端开发

- **Go**：1.25 或更高版本
- **Git**：用于版本控制
- **Make**：用于构建命令（可选）

### 前端开发

- **Node.js**：18 或更高版本
- **pnpm**：推荐的包管理器

### 数据库（可选）

- **MySQL**：8.0+（用于 MySQL 测试）
- **PostgreSQL**：13+（用于 PostgreSQL 测试）

## 快速开始

### 1. 克隆仓库

```bash
git clone https://github.com/usememos/memos.git
cd memos
```

### 2. 启动后端开发服务器

```bash
# 使用 SQLite（默认）
go run ./cmd/memos --mode dev --port 8081

# 使用 MySQL
DRIVER=mysql DSN="user:pass@tcp(localhost:3306)/memos" \
  go run ./cmd/memos --mode dev --port 8081

# 使用 PostgreSQL
DRIVER=postgres DSN="postgres://user:pass@localhost:5432/memos" \
  go run ./cmd/memos --mode dev --port 8081
```

后端服务将在 `http://localhost:8081` 启动。

### 3. 启动前端开发服务器

```bash
cd web
pnpm install
pnpm dev
```

前端开发服务器将在 `http://localhost:3000` 启动，API 请求会自动代理到后端。

### 4. 访问应用

在浏览器中打开 `http://localhost:3000`。

## 开发命令

### 后端命令

```bash
# 运行所有测试
go test ./...

# 运行特定包的测试
go test ./store/...
go test ./server/router/api/v1/...

# 代码格式化
go fmt ./...
goimports -w .

# 代码检查
golangci-lint run

# 构建二进制文件
go build -o memos ./cmd/memos
```

### 前端命令

```bash
cd web

# 安装依赖
pnpm install

# 启动开发服务器
pnpm dev

# 类型检查
pnpm lint

# 自动修复 lint 问题
pnpm lint:fix

# 格式化代码
pnpm format

# 构建生产版本
pnpm build

# 构建并复制到后端
pnpm release
```

### Protocol Buffers 命令

当修改 `.proto` 文件后，需要重新生成代码：

```bash
cd proto
buf generate

# 检查 proto 文件
buf lint

# 检查破坏性变更
buf breaking --against .git#main
```

这会生成：
- Go 代码：`proto/gen/api/v1/`
- TypeScript 代码：`web/src/types/proto/api/v1/`

## 项目结构

```
memos/
├── cmd/                    # 入口点
│   └── memos/              # 主程序
├── server/                 # 服务器代码
│   ├── router/             # 路由和 API
│   │   ├── api/v1/         # API v1 实现
│   │   ├── frontend/       # 前端静态文件服务
│   │   └── fileserver/     # 文件服务
│   ├── auth/               # 认证
│   └── runner/             # 后台任务
├── store/                  # 数据存储层
│   ├── db/                 # 数据库驱动
│   │   ├── sqlite/         # SQLite 实现
│   │   ├── mysql/          # MySQL 实现
│   │   └── postgres/       # PostgreSQL 实现
│   └── migration/          # 数据库迁移
├── proto/                  # Protocol Buffers 定义
│   └── api/v1/             # API v1 定义
├── plugin/                 # 插件系统
│   ├── scheduler/          # 任务调度
│   ├── email/              # 邮件
│   ├── webhook/            # Webhook
│   └── storage/s3/         # S3 存储
├── internal/               # 内部包
└── web/                    # 前端代码
    ├── src/
    │   ├── components/     # React 组件
    │   ├── contexts/       # React Context
    │   ├── hooks/          # React Hooks
    │   ├── pages/          # 页面组件
    │   └── lib/            # 工具库
    ├── public/             # 静态资源
    └── package.json        # 前端依赖
```

## 开发流程

### 添加新的 API 端点

1. **定义 Protocol Buffer**

编辑 `proto/api/v1/*_service.proto`：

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

2. **生成代码**

```bash
cd proto && buf generate
```

3. **实现服务**

在 `server/router/api/v1/memo_service.go` 中实现：

```go
func (s *MemoService) GetMemoStats(ctx context.Context, req *apiv1.GetMemoStatsRequest) (*apiv1.GetMemoStatsResponse, error) {
    // 实现逻辑
    return &apiv1.GetMemoStatsResponse{
        ViewCount: 100,
        CommentCount: 5,
    }, nil
}
```

4. **如果是公开端点，添加到白名单**

编辑 `server/router/api/v1/acl_config.go`：

```go
var methodsAllowedWithoutAuth = []string{
    // ...
    "/memos.api.v1.MemoService/GetMemoStats",
}
```

5. **前端调用**

创建或更新 `web/src/hooks/useMemoQueries.ts`：

```typescript
export const useMemoStats = (memoName: string) => {
  return useQuery({
    queryKey: memoKeys.stats(memoName),
    queryFn: () => memoService.getMemoStats({ name: memoName }),
  });
};
```

### 数据库 Schema 变更

1. **创建迁移文件**

为每种数据库创建迁移文件：

```
store/migration/sqlite/0.29/1__add_stats_column.sql
store/migration/mysql/0.29/1__add_stats_column.sql
store/migration/postgres/0.29/1__add_stats_column.sql
```

示例内容：

```sql
-- SQLite
ALTER TABLE memo ADD COLUMN view_count INTEGER DEFAULT 0;
```

2. **更新 LATEST.sql**

同时更新每个数据库的 `LATEST.sql` 文件：

```
store/migration/sqlite/LATEST.sql
store/migration/mysql/LATEST.sql
store/migration/postgres/LATEST.sql
```

3. **更新 Store 接口（如需要）**

如果需要新的查询方法，更新 `store/driver.go`。

4. **测试迁移**

```bash
go test ./store/test/...
```

### 添加前端页面

1. **创建页面组件**

在 `web/src/pages/` 创建新组件：

```typescript
// NewPage.tsx
import { useQuery } from '@tanstack/react-query';

export const NewPage = () => {
  const { data, isLoading } = useQuery(...);
  
  return (
    <div>
      {/* 页面内容 */}
    </div>
  );
};
```

2. **添加路由**

在 `web/src/App.tsx` 中添加路由。

3. **使用 React Query 获取数据**

```typescript
import { useMemos } from '@/hooks/useMemoQueries';

const { data, isLoading } = useMemos({ filter: '...' });
```

## 编码规范

### Go 代码规范

1. **遵循 Go 标准**
   - 使用 `go fmt` 格式化代码
   - 使用 `goimports` 管理导入

2. **命名规范**
   - 包名：小写单词，如 `store`、`server`
   - 导出函数：大写开头，如 `CreateMemo`
   - 私有函数：小写开头，如 `validateMemo`

3. **错误处理**
   - 使用 `github.com/pkg/errors` 包装错误
   - 返回 gRPC 状态错误：`status.Errorf(codes.NotFound, "...")`

4. **注释**
   - 导出函数必须有注释（golangci-lint 强制）
   - 使用 `//` 单行注释

### TypeScript 代码规范

1. **使用 Biome**
   - 运行 `pnpm lint` 检查代码
   - 运行 `pnpm lint:fix` 自动修复

2. **命名规范**
   - 组件：PascalCase，如 `MemoCard`
   - 函数/变量：camelCase，如 `getMemoList`
   - 类型/接口：PascalCase，如 `MemoData`

3. **组件规范**
   - 使用函数组件和 Hooks
   - Props 类型定义：`interface Props { ... }`

4. **状态管理**
   - 服务器状态：使用 React Query
   - 客户端状态：使用 React Context
   - 避免 useState 管理服务器数据

### Git 提交规范

使用语义化提交信息：

```bash
# 格式
<type>(<scope>): <subject>

# 示例
feat(api): add memo stats endpoint
fix(store): correct memo filter logic
docs(readme): update installation guide
refactor(auth): simplify token validation
test(memo): add memo creation tests
```

**类型（type）：**
- `feat`：新功能
- `fix`：修复 bug
- `docs`：文档
- `refactor`：重构
- `test`：测试
- `chore`：构建/工具

## 测试

### 后端测试

**运行测试：**
```bash
# 所有测试
go test ./...

# 特定包
go test ./store/...

# 带覆盖率
go test -cover ./...

# 详细输出
go test -v ./store/...
```

**测试不同数据库：**
```bash
# SQLite（默认）
go test ./store/...

# MySQL
DRIVER=mysql DSN="user:pass@tcp(localhost:3306)/memos_test" go test ./store/...

# PostgreSQL
DRIVER=postgres DSN="postgres://user:pass@localhost:5432/memos_test" go test ./store/...
```

**编写测试：**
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

### 前端测试

前端主要依赖 TypeScript 类型检查：

```bash
cd web
pnpm lint
```

## 贡献流程

### 1. Fork 仓库

在 GitHub 上 fork `usememos/memos` 仓库。

### 2. 创建分支

```bash
git checkout -b feature/my-new-feature
```

### 3. 开发和测试

- 编写代码
- 添加测试
- 运行测试确保通过
- 遵循编码规范

### 4. 提交更改

```bash
git add .
git commit -m "feat: add my new feature"
git push origin feature/my-new-feature
```

### 5. 创建 Pull Request

在 GitHub 上创建 PR，描述你的更改。

### 6. 代码审查

维护者会审查你的代码，可能会提出修改建议。

### 7. 合并

审查通过后，你的代码会被合并到主分支。

## 常见问题

### Q: 如何调试后端代码？

A: 使用 VS Code 的 Go 调试功能，或者在代码中添加 `fmt.Println` 调试输出。

### Q: 前端如何调试 API 调用？

A: 使用浏览器开发者工具的 Network 标签，或者使用 React Query DevTools（开发模式自动启用）。

### Q: 如何重置数据库？

A: 删除数据文件重新启动：
```bash
rm -rf ~/.memos
go run ./cmd/memos --mode dev
```

### Q: Proto 文件修改后前端类型不更新？

A: 确保运行了 `cd proto && buf generate`，然后重启前端开发服务器。

## 社区

- **GitHub Issues**：报告 bug 和提出功能请求
- **GitHub Discussions**：讨论和提问
- **Discord**：实时交流
- **Twitter/X**：[@usememos](https://x.com/usememos)

## 许可证

Memos 采用 MIT 许可证，欢迎自由使用和贡献。

---

**相关主题**：
- [架构概览](/architecture) - 了解系统架构
- [API 参考](/api) - API 设计和使用
