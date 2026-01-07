# 架构概览

**前置条件**：[概述](/overview) - 了解 Memos 的基本信息

本文档简要介绍 Memos 的技术架构、核心设计和主要组件。

## 技术栈

### 后端技术栈

- **编程语言**：Go 1.25
- **Web 框架**：Echo v4
- **RPC 协议**：gRPC + Connect RPC
- **数据库**：SQLite（默认）/ MySQL / PostgreSQL
- **序列化**：Protocol Buffers v2

### 前端技术栈

- **框架**：React 18.3
- **语言**：TypeScript
- **构建工具**：Vite 7
- **状态管理**：React Query v5
- **样式**：Tailwind CSS v4

## 系统架构

<!-- afs:image id="system-architecture" key="memos-system-architecture" desc="Memos 系统架构图，展示前端、后端、API 层、存储层和插件系统的关系" -->

Memos 采用分层架构设计：

### 架构层次

1. **客户端层**
   - Web 应用（React）
   - 移动端（通过浏览器）
   - 第三方客户端（通过 API）

2. **API 层**
   - Connect RPC（浏览器优化）
   - gRPC-Gateway（REST API）
   - 认证拦截器
   - 日志和恢复拦截器

3. **服务层**
   - Memo Service：笔记管理
   - User Service：用户管理
   - Attachment Service：附件管理
   - Auth Service：认证服务
   - 其他服务...

4. **存储层**
   - Driver 接口（抽象层）
   - SQLite/MySQL/PostgreSQL 实现
   - 内存缓存层

5. **插件系统**
   - 调度器（Cron 任务）
   - 邮件发送
   - Webhook 分发
   - S3 存储
   - Markdown 渲染

## 核心设计

### 双协议 API 设计

Memos 同时支持两种 API 协议：

**Connect RPC：**
- 基于 HTTP 的 RPC 协议
- 类型安全的客户端
- 浏览器原生支持
- 更小的传输开销

**gRPC-Gateway（REST）：**
- 标准 HTTP/JSON API
- 兼容性好
- 易于调试和测试
- 适合第三方集成

两种协议共享同一套服务实现，确保功能一致性。

<!-- afs:image id="api-dual-protocol" key="memos-api-dual-protocol" desc="双协议 API 架构图，展示 Connect RPC 和 REST API 如何共享服务实现" -->

### 存储抽象层

Memos 通过 Driver 接口抽象数据库操作：

```go
type Driver interface {
    GetDB() *sql.DB
    Close() error
    
    CreateMemo(ctx context.Context, create *Memo) (*Memo, error)
    ListMemos(ctx context.Context, find *FindMemo) ([]*Memo, error)
    UpdateMemo(ctx context.Context, update *UpdateMemo) error
    DeleteMemo(ctx context.Context, delete *DeleteMemo) error
    // ... 更多方法
}
```

**优势：**
- 支持多种数据库后端
- 易于测试和模拟
- 数据库无关的业务逻辑

**实现：**
- `sqlite`：modernc.org/sqlite（纯 Go 实现）
- `mysql`：go-sql-driver/mysql
- `postgres`：lib/pq

### 缓存策略

Memos 实现了两层缓存：

**内存缓存：**
- 用户信息缓存
- 用户设置缓存
- 实例配置缓存
- TTL: 10 分钟
- 最大条目数：1000

**浏览器缓存：**
- React Query 管理服务器状态
- 默认 staleTime: 30 秒
- 自动重新验证

### 认证机制

**JWT 访问令牌：**
- 短期有效（15 分钟）
- 无状态验证
- 存储在内存中

**刷新令牌：**
- 存储在 HttpOnly Cookie
- 长期有效
- 用于刷新访问令牌

**Personal Access Token：**
- 长期令牌（可设置过期时间）
- SHA-256 哈希存储
- 适用于 API 和脚本

## 主要组件

### 后端组件

**1. Server（服务器）**
- Echo HTTP 服务器
- 路由注册
- 中间件配置
- 后台运行器

**2. Service（服务层）**
- gRPC 服务实现
- Connect RPC 包装器
- 业务逻辑处理
- 权限验证

**3. Store（存储层）**
- Driver 接口
- 数据库操作
- 缓存管理
- 迁移系统

**4. Plugin（插件系统）**
- Scheduler：任务调度
- Email：邮件发送
- Webhook：事件通知
- Storage/S3：对象存储
- Markdown：内容渲染

### 前端组件

**1. Pages（页面）**
- 主页面组件
- 路由配置

**2. Components（组件）**
- 可复用的 UI 组件
- 业务组件

**3. Contexts（上下文）**
- AuthContext：认证状态
- ViewContext：视图设置
- MemoFilterContext：过滤状态

**4. Hooks（钩子）**
- React Query 封装
- API 调用
- 状态管理

**5. Lib（工具库）**
- Query Client 配置
- Connect RPC 客户端
- 工具函数

## 数据模型

### 核心实体

**Memo（笔记）：**
- ID、UID、内容
- 可见性、置顶状态
- 创建者、时间戳
- 标签、附件、关系

**User（用户）：**
- ID、UID、用户名
- 角色、邮箱、昵称
- 头像、描述
- 创建/更新时间

**Attachment（附件）：**
- ID、UID、文件名
- 类型、大小
- 存储路径、访问 URL
- 关联笔记

**Relation（关系）：**
- 笔记 ID、关联笔记 ID
- 关系类型（引用/评论）

### 数据库 Schema

**主要表：**
- `memo`：笔记表
- `user`：用户表
- `user_setting`：用户设置表
- `attachment`：附件表
- `memo_relation`：笔记关系表
- `reaction`：反应表
- `activity`：活动记录表
- `idp`：身份提供商表
- `instance_setting`：实例设置表

## 部署架构

### 单机部署

最简单的部署方式：

```
┌─────────────────┐
│   Docker 容器   │
│                 │
│  ┌──────────┐   │
│  │  Memos   │   │
│  │ 前端+后端 │   │
│  └──────────┘   │
│       │         │
│  ┌──────────┐   │
│  │  SQLite  │   │
│  └──────────┘   │
└─────────────────┘
```

### 生产环境部署

推荐的生产环境架构：

```
┌──────────┐      ┌──────────┐
│ 负载均衡  │ ───> │  Nginx   │
└──────────┘      └──────────┘
                       │
          ┌────────────┼────────────┐
          │            │            │
     ┌────────┐   ┌────────┐   ┌────────┐
     │ Memos  │   │ Memos  │   │ Memos  │
     │ 实例 1  │   │ 实例 2  │   │ 实例 3  │
     └────────┘   └────────┘   └────────┘
          │            │            │
          └────────────┼────────────┘
                       │
                 ┌──────────┐
                 │ MySQL/PG │
                 └──────────┘
                       │
                 ┌──────────┐
                 │   S3     │
                 └──────────┘
```

**组件说明：**
- 负载均衡：分发请求到多个实例
- Nginx：反向代理、SSL 终止、静态文件服务
- Memos 实例：多个无状态实例
- MySQL/PostgreSQL：共享数据库
- S3：共享对象存储

## 性能优化

### 后端优化

1. **数据库优化**
   - 索引优化
   - 查询优化
   - 连接池管理

2. **缓存优化**
   - 内存缓存热点数据
   - 减少数据库查询

3. **并发优化**
   - Goroutine 池
   - 限制并发数

### 前端优化

1. **代码分割**
   - 路由级别代码分割
   - 第三方库单独打包

2. **状态管理**
   - React Query 减少重复请求
   - 智能缓存和更新

3. **资源优化**
   - 图片懒加载
   - 缩略图使用

## 安全性

### 数据安全

- **加密传输**：HTTPS/TLS
- **密码哈希**：bcrypt
- **令牌加密**：JWT 签名
- **SQL 注入防护**：参数化查询

### 访问控制

- **认证**：JWT + PAT
- **授权**：基于角色的访问控制
- **资源所有权**：用户只能访问自己的资源

### 隐私保护

- **零遥测**：不收集用户数据
- **自托管**：数据完全由用户控制
- **开源透明**：代码公开审计

---

**相关主题**：
- [开发指南](/development) - 了解如何参与开发
- [API 参考](/api) - 了解 API 设计
