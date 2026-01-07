# Quick Start

**Prerequisites**: [Overview](/overview) - Understand the basic concepts of Memos

## Docker Quick Deployment (Recommended)

Using Docker is the simplest deployment method, requiring just one command:

```bash
docker run -d \
  --name memos \
  -p 5230:5230 \
  -v ~/.memos:/var/opt/memos \
  neosmemo/memos:stable
```

After startup, visit `http://localhost:5230` to get started!

### Parameter Description

- `--name memos`: Container name
- `-p 5230:5230`: Port mapping, format is `host-port:container-port`
- `-v ~/.memos:/var/opt/memos`: Volume mount, persists data to the host
- `neosmemo/memos:stable`: Use stable version image

## Other Deployment Methods

### Docker Compose

Recommended for production environments, providing better configuration management:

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

Save as `docker-compose.yml`, then run:

```bash
docker-compose up -d
```

### Precompiled Binaries

Download the binary for your operating system from [GitHub Releases](https://github.com/usememos/memos/releases):

```bash
# Linux/macOS
chmod +x memos
./memos

# Windows
memos.exe
```

### Building from Source

Requires Go 1.25+ and Node.js 18+:

```bash
# Clone repository
git clone https://github.com/usememos/memos.git
cd memos

# Build frontend
cd web && pnpm install && pnpm build && cd ..

# Build backend
go build -o memos ./cmd/memos

# Run
./memos
```

## Environment Variable Configuration

Memos supports configuration via environment variables:

| Variable | Default | Description |
|------|--------|------|
| `MEMOS_MODE` | `dev` | Run mode: `dev`, `prod`, `demo` |
| `MEMOS_PORT` | `8081` | HTTP port |
| `MEMOS_ADDR` | `` | Bind address (empty means all addresses) |
| `MEMOS_DATA` | `~/.memos` | Data directory |
| `MEMOS_DRIVER` | `sqlite` | Database: `sqlite`, `mysql`, `postgres` |
| `MEMOS_DSN` | `` | Database connection string |
| `MEMOS_INSTANCE_URL` | `` | Instance base URL |

### Using MySQL

```bash
docker run -d \
  --name memos \
  -p 5230:5230 \
  -e MEMOS_DRIVER=mysql \
  -e MEMOS_DSN="user:password@tcp(mysql-host:3306)/memos" \
  neosmemo/memos:stable
```

### Using PostgreSQL

```bash
docker run -d \
  --name memos \
  -p 5230:5230 \
  -e MEMOS_DRIVER=postgres \
  -e MEMOS_DSN="postgres://user:password@postgres-host:5432/memos" \
  neosmemo/memos:stable
```

## First-Time Use

1. **Access the application**: Open `http://localhost:5230` in your browser

2. **Create admin account**: On first visit, you will be guided to create an admin account by entering a username and password

3. **Start creating notes**: After logging in, you can start creating and managing notes

## Verify Installation

Check if Memos is running properly:

```bash
# Check health status
curl http://localhost:5230/healthz

# Should return
{"status":"ok"}
```

## Online Demo

If you want to try it before installing, visit the [online demo](https://demo.usememos.com/).

## Troubleshooting

### Port Already in Use

If port 5230 is already in use, you can change the port mapping:

```bash
docker run -d \
  --name memos \
  -p 8080:5230 \
  -v ~/.memos:/var/opt/memos \
  neosmemo/memos:stable
```

Then visit `http://localhost:8080`.

### Data Persistence Issues

Ensure the mounted data directory has correct permissions:

```bash
# Linux/macOS
chmod 755 ~/.memos
```

### View Logs

```bash
docker logs memos
```

---

**Next Steps**:
- [Feature Guide](/features) - Learn how to use various features of Memos
- [API Reference](/api) - Start integrating using the API