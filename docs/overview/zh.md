# Memos 概述

**前置条件**：无

## 项目简介

Memos 是一个开源、自托管的笔记服务。它专注于隐私保护、轻量化设计和知识管理，让用户完全掌控自己的数据，无需担心追踪、广告或订阅费用。

<!-- afs:image id="memos-overview" desc="Memos 应用主界面展示，包含笔记列表和编辑器" -->

### 核心特性

Memos 的设计理念是"简单、快速、私密"，提供以下核心特性：

- **🔒 隐私优先架构**
  - 自托管在您的基础设施上，零遥测
  - 完整的数据所有权和导出功能
  - 无追踪、无广告、无供应商锁定

- **📝 Markdown 原生支持**
  - 完整的 markdown 支持
  - 纯文本存储，数据可随时迁移

- **⚡ 极速性能**
  - Go 后端和 React 前端构建
  - 针对任何规模进行性能优化

- **🐳 简单部署**
  - 一行 Docker 命令即可安装
  - 支持 SQLite、MySQL 和 PostgreSQL

- **🔗 开发者友好**
  - 完整的 REST 和 gRPC API
  - 轻松集成到现有工作流

- **🎨 美观界面**
  - 简洁、现代的设计和深色模式支持
  - 移动端响应式布局

## 为什么选择 Memos

与云服务相比，Memos 提供了更好的隐私、成本和控制：

| 特性 | Memos | 云服务 |
|------|-------|--------|
| **隐私** | ✅ 自托管，零遥测 | ❌ 数据在第三方服务器 |
| **成本** | ✅ 永久免费，MIT 许可 | ❌ 订阅费用 |
| **性能** | ✅ 即时加载，无延迟 | ⚠️ 依赖互联网 |
| **所有权** | ✅ 完全控制和导出 | ❌ 供应商锁定 |
| **API 访问** | ✅ 完整的 REST + gRPC API | ⚠️ 有限或付费 |
| **定制化** | ✅ 开源，可 fork | ❌ 封闭生态系统 |

## 技术架构

Memos 采用现代化的技术栈，确保高性能和可维护性：

<!-- afs:image id="architecture-overview" key="memos-architecture" desc="Memos 系统架构图，展示前端、后端、API 层和数据库的关系" -->

### 技术栈

**后端：**
- Go 1.25
- gRPC + Connect RPC
- Echo HTTP 框架
- Protocol Buffers (v2)

**前端：**
- React 18.3
- TypeScript
- Vite 7
- Tailwind CSS v4

**数据库：**
- SQLite（默认）
- MySQL（可选）
- PostgreSQL（可选）

**API 层：**
- Connect RPC（浏览器客户端）
- gRPC-Gateway（REST API）

### 架构特点

1. **双协议 API 层**：同时支持 Connect RPC 和 REST API，满足不同客户端需求
2. **抽象存储层**：统一的 Driver 接口支持多种数据库
3. **内存缓存**：针对常用数据（用户、设置）进行缓存优化
4. **插件系统**：可扩展的插件机制支持调度、邮件、Webhook 等功能

## 许可证

Memos 采用 [MIT 许可证](https://github.com/usememos/memos/blob/main/LICENSE) 开源，您可以自由使用、修改和分发。

## 隐私政策

Memos 将隐私作为核心原则构建。作为自托管应用，所有数据都保存在您的基础设施上。没有遥测、没有追踪、没有数据收集。

---

**下一步**：
- [快速开始](/getting-started) - 开始部署和使用 Memos
- [功能使用指南](/features) - 了解 Memos 的核心功能
- [API 参考](/api) - 查看完整的 API 文档
