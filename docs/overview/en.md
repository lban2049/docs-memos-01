# Memos Overview

**Prerequisites**: None

## Project Introduction

Memos is an open-source, self-hosted note-taking service. It focuses on privacy protection, lightweight design, and knowledge management, giving users complete control over their data without worrying about tracking, ads, or subscription fees.

### Core Features

Memos is designed with the philosophy of "simple, fast, and private," offering the following core features:

- **🔒 Privacy-First Architecture**
  - Self-hosted on your infrastructure with zero telemetry
  - Complete data ownership and export capabilities
  - No tracking, no ads, no vendor lock-in

- **📝 Markdown Native Support**
  - Full markdown support
  - Plain text storage with portable data

- **⚡ Lightning-Fast Performance**
  - Built with Go backend and React frontend
  - Optimized for performance at any scale

- **🐳 Simple Deployment**
  - Install with a single Docker command
  - Support for SQLite, MySQL, and PostgreSQL

- **🔗 Developer-Friendly**
  - Complete REST and gRPC APIs
  - Easy integration into existing workflows

- **🎨 Beautiful Interface**
  - Clean, modern design with dark mode support
  - Mobile-responsive layout

## Why Choose Memos

Compared to cloud services, Memos offers better privacy, cost, and control:

| Feature | Memos | Cloud Services |
|------|-------|--------|
| **Privacy** | ✅ Self-hosted with zero telemetry | ❌ Data on third-party servers |
| **Cost** | ✅ Free forever, MIT licensed | ❌ Subscription fees |
| **Performance** | ✅ Instant load with no latency | ⚠️ Dependent on internet |
| **Ownership** | ✅ Full control and export | ❌ Vendor lock-in |
| **API Access** | ✅ Full REST + gRPC APIs | ⚠️ Limited or paid |
| **Customization** | ✅ Open source, forkable | ❌ Closed ecosystem |

## Technical Architecture

Memos uses a modern technology stack to ensure high performance and maintainability:

<!-- afs:image id="architecture-overview" key="memos-architecture" desc="Memos system architecture diagram showing the relationships between frontend, backend, API layer, and database" -->

### Technology Stack

**Backend:**
- Go 1.25
- gRPC + Connect RPC
- Echo HTTP framework
- Protocol Buffers (v2)

**Frontend:**
- React 18.3
- TypeScript
- Vite 7
- Tailwind CSS v4

**Database:**
- SQLite (default)
- MySQL (optional)
- PostgreSQL (optional)

**API Layer:**
- Connect RPC (browser clients)
- gRPC-Gateway (REST API)

### Architecture Highlights

1. **Dual-Protocol API Layer**: Supports both Connect RPC and REST API to meet different client needs
2. **Abstracted Storage Layer**: Unified Driver interface supporting multiple databases
3. **In-Memory Caching**: Cache optimization for frequently accessed data (users, settings)
4. **Plugin System**: Extensible plugin mechanism supporting scheduling, email, webhooks, and more

## License

Memos is open-sourced under the [MIT License](https://github.com/usememos/memos/blob/main/LICENSE), allowing you to freely use, modify, and distribute it.

## Privacy Policy

Memos is built with privacy as a core principle. As a self-hosted application, all data remains on your infrastructure. No telemetry, no tracking, no data collection.

---

**Next Steps**:
- [Getting Started](/getting-started) - Start deploying and using Memos
- [Feature Guide](/features) - Learn about Memos' core features
- [API Reference](/api) - View complete API documentation