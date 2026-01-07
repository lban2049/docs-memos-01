# 快速开始

**前置条件**：[概述](/overview) - 了解 Memos 的基本概念

## Docker 快速部署（推荐）

使用 Docker 是最简单的部署方式，只需一行命令：

```bash
docker run -d \
  --name memos \
  -p 5230:5230 \
  -v ~/.memos:/var/opt/memos \
  neosmemo/memos:stable
```

启动后，访问 `http://localhost:5230` 开始使用！

### 参数说明

- `--name memos`：容器名称
- `-p 5230:5230`：端口映射，格式为 `主机端口:容器端口`
- `-v ~/.memos:/var/opt/memos`：数据卷挂载，将数据持久化到主机
- `neosmemo/memos:stable`：使用稳定版镜像

## 其他部署方式

### Docker Compose

推荐用于生产环境，提供更好的配置管理：

```yaml
version: '3'
services:
  memos:
    image: neosmemo/memos:stable
    container_name: memos
    ports:
      - "5230:5230"
    volumes:
      - ~/.memos:/var/opt/memos
    environment:
      - MEMOS_MODE=prod
      - MEMOS_PORT=5230
    restart: unless-stopped
```

保存为 `docker-compose.yml`，然后运行：

```bash
docker-compose up -d
```

### 预编译二进制文件

从 [GitHub Releases](https://github.com/usememos/memos/releases) 下载适用于您操作系统的二进制文件：

```bash
# Linux/macOS
chmod +x memos
./memos

# Windows
memos.exe
```

### 从源码构建

需要 Go 1.25+ 和 Node.js 18+：

```bash
# 克隆仓库
git clone https://github.com/usememos/memos.git
cd memos

# 构建前端
cd web && pnpm install && pnpm build && cd ..

# 构建后端
go build -o memos ./cmd/memos

# 运行
./memos
```

## 环境变量配置

Memos 支持通过环境变量进行配置：

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `MEMOS_MODE` | `dev` | 运行模式：`dev`、`prod`、`demo` |
| `MEMOS_PORT` | `8081` | HTTP 端口 |
| `MEMOS_ADDR` | `` | 绑定地址（空表示所有地址） |
| `MEMOS_DATA` | `~/.memos` | 数据目录 |
| `MEMOS_DRIVER` | `sqlite` | 数据库：`sqlite`、`mysql`、`postgres` |
| `MEMOS_DSN` | `` | 数据库连接字符串 |
| `MEMOS_INSTANCE_URL` | `` | 实例基础 URL |

### 使用 MySQL

```bash
docker run -d \
  --name memos \
  -p 5230:5230 \
  -e MEMOS_DRIVER=mysql \
  -e MEMOS_DSN="user:password@tcp(mysql-host:3306)/memos" \
  neosmemo/memos:stable
```

### 使用 PostgreSQL

```bash
docker run -d \
  --name memos \
  -p 5230:5230 \
  -e MEMOS_DRIVER=postgres \
  -e MEMOS_DSN="postgres://user:password@postgres-host:5432/memos" \
  neosmemo/memos:stable
```

## 初次使用

1. **访问应用**：在浏览器中打开 `http://localhost:5230`

2. **创建管理员账号**：首次访问时会引导您创建管理员账号

3. **开始创建笔记**：登录后即可开始创建和管理笔记

<!-- afs:image id="first-login" desc="Memos 首次登录界面和注册流程" -->

## 验证安装

检查 Memos 是否正常运行：

```bash
# 检查健康状态
curl http://localhost:5230/healthz

# 应该返回
{"status":"ok"}
```

## 在线演示

如果您想在安装前试用，可以访问 [在线演示](https://demo.usememos.com/)。

## 故障排查

### 端口被占用

如果 5230 端口已被占用，可以更改端口映射：

```bash
docker run -d \
  --name memos \
  -p 8080:5230 \
  -v ~/.memos:/var/opt/memos \
  neosmemo/memos:stable
```

然后访问 `http://localhost:8080`。

### 数据持久化问题

确保挂载的数据目录有正确的权限：

```bash
# Linux/macOS
chmod 755 ~/.memos
```

### 查看日志

```bash
docker logs memos
```

---

**下一步**：
- [功能使用指南](/features) - 了解如何使用 Memos 的各项功能
- [API 参考](/api) - 开始使用 API 进行集成
