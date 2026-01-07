# Architecture Overview

**Prerequisites**: [Overview](/overview) - Understand the basics of Memos

This document provides a brief introduction to Memos' technical architecture, core design, and main components.

## Tech Stack

### Backend Tech Stack

- **Programming Language**: Go 1.25
- **Web Framework**: Echo v4
- **RPC Protocol**: gRPC + Connect RPC
- **Database**: SQLite (default) / MySQL / PostgreSQL
- **Serialization**: Protocol Buffers v2

### Frontend Tech Stack

- **Framework**: React 18.3
- **Language**: TypeScript
- **Build Tool**: Vite 7
- **State Management**: React Query v5
- **Styling**: Tailwind CSS v4

## System Architecture

<!-- afs:image id="system-architecture" key="memos-system-architecture" desc="Memos system architecture diagram showing the relationship between frontend, backend, API layer, storage layer, and plugin system" -->

Memos adopts a layered architecture design:

### Architecture Layers

1. **Client Layer**
   - Web application (React)
   - Mobile (via browser)
   - Third-party clients (via API)

2. **API Layer**
   - Connect RPC (browser-optimized)
   - gRPC-Gateway (REST API)
   - Authentication interceptor
   - Logging and recovery interceptor

3. **Service Layer**
   - Memo Service: Memo management
   - User Service: User management
   - Attachment Service: Attachment management
   - Auth Service: Authentication service
   - Other services...

4. **Storage Layer**
   - Driver interface (abstraction layer)
   - SQLite/MySQL/PostgreSQL implementations
   - In-memory cache layer

5. **Plugin System**
   - Scheduler (Cron tasks)
   - Email sending
   - Webhook dispatching
   - S3 storage
   - Markdown rendering

## Core Design

### Dual-Protocol API Design

Memos supports two API protocols simultaneously:

**Connect RPC:**
- HTTP-based RPC protocol
- Type-safe client
- Native browser support
- Smaller transmission overhead

**gRPC-Gateway (REST):**
- Standard HTTP/JSON API
- Good compatibility
- Easy to debug and test
- Suitable for third-party integration

Both protocols share the same service implementation, ensuring functional consistency.

<!-- afs:image id="api-dual-protocol" key="memos-api-dual-protocol" desc="Dual-protocol API architecture diagram showing how Connect RPC and REST API share service implementation" -->

### Storage Abstraction Layer

Memos abstracts database operations through the Driver interface:

```go
type Driver interface {
    GetDB() *sql.DB
    Close() error
    
    CreateMemo(ctx context.Context, create *Memo) (*Memo, error)
    ListMemos(ctx context.Context, find *FindMemo) ([]*Memo, error)
    UpdateMemo(ctx context.Context, update *UpdateMemo) error
    DeleteMemo(ctx context.Context, delete *DeleteMemo) error
    // ... more methods
}
```

**Advantages:**
- Support for multiple database backends
- Easy to test and mock
- Database-agnostic business logic

**Implementations:**
- `sqlite`: modernc.org/sqlite (pure Go implementation)
- `mysql`: go-sql-driver/mysql
- `postgres`: lib/pq

### Caching Strategy

Memos implements two-layer caching:

**In-Memory Cache:**
- User information cache
- User settings cache
- Instance configuration cache
- TTL: 10 minutes
- Maximum entries: 1000

**Browser Cache:**
- React Query manages server state
- Default staleTime: 30 seconds
- Automatic revalidation

### Authentication Mechanism

**JWT Access Token:**
- Short-lived (15 minutes)
- Stateless verification
- Stored in memory

**Refresh Token:**
- Stored in HttpOnly Cookie
- Long-lived
- Used to refresh access token

**Personal Access Token:**
- Long-lived token (configurable expiration)
- SHA-256 hash storage
- Suitable for API and scripts

## Main Components

### Backend Components

**1. Server**
- Echo HTTP server
- Route registration
- Middleware configuration
- Background runners

**2. Service (Service Layer)**
- gRPC service implementation
- Connect RPC wrapper
- Business logic handling
- Permission validation

**3. Store (Storage Layer)**
- Driver interface
- Database operations
- Cache management
- Migration system

**4. Plugin (Plugin System)**
- Scheduler: Task scheduling
- Email: Email sending
- Webhook: Event notification
- Storage/S3: Object storage
- Markdown: Content rendering

### Frontend Components

**1. Pages**
- Main page components
- Route configuration

**2. Components**
- Reusable UI components
- Business components

**3. Contexts**
- AuthContext: Authentication state
- ViewContext: View settings
- MemoFilterContext: Filter state

**4. Hooks**
- React Query wrappers
- API calls
- State management

**5. Lib (Utility Library)**
- Query Client configuration
- Connect RPC client
- Utility functions

## Data Model

### Core Entities

**Memo:**
- ID, UID, content
- Visibility, pinned status
- Creator, timestamp
- Tags, attachments, relations

**User:**
- ID, UID, username
- Role, email, nickname
- Avatar, description
- Created/updated time

**Attachment:**
- ID, UID, filename
- Type, size
- Storage path, access URL
- Associated memo

**Relation:**
- Memo ID, related memo ID
- Relation type (reference/comment)

### Database Schema

**Main Tables:**
- `memo`: Memo table
- `user`: User table
- `user_setting`: User settings table
- `attachment`: Attachment table
- `memo_relation`: Memo relation table
- `reaction`: Reaction table
- `activity`: Activity log table
- `idp`: Identity provider table
- `instance_setting`: Instance settings table

## Deployment Architecture

### Single-Server Deployment

The simplest deployment method:

```
┌─────────────────┐
│ Docker Container│
│                 │
│  ┌──────────┐   │
│  │  Memos   │   │
│  │Frontend+ │   │
│  │Backend   │   │
│  └──────────┘   │
│       │         │
│  ┌──────────┐   │
│  │  SQLite  │   │
│  └──────────┘   │
└─────────────────┘
```

### Production Deployment

Recommended production environment architecture:

```
┌──────────┐      ┌──────────┐
│Load      │ ───> │  Nginx   │
│Balancer  │      └──────────┘
└──────────┘           │
          ┌────────────┼────────────┐
          │            │            │
     ┌────────┐   ┌────────┐   ┌────────┐
     │ Memos  │   │ Memos  │   │ Memos  │
     │Instance│   │Instance│   │Instance│
     │   1    │   │   2    │   │   3    │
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

**Component Description:**
- Load Balancer: Distributes requests to multiple instances
- Nginx: Reverse proxy, SSL termination, static file serving
- Memos Instances: Multiple stateless instances
- MySQL/PostgreSQL: Shared database
- S3: Shared object storage

## Performance Optimization

### Backend Optimization

1. **Database Optimization**
   - Index optimization
   - Query optimization
   - Connection pool management

2. **Cache Optimization**
   - In-memory caching of hot data
   - Reduced database queries

3. **Concurrency Optimization**
   - Goroutine pool
   - Concurrency limiting

### Frontend Optimization

1. **Code Splitting**
   - Route-level code splitting
   - Separate bundling for third-party libraries

2. **State Management**
   - React Query reduces duplicate requests
   - Smart caching and updates

3. **Resource Optimization**
   - Image lazy loading
   - Thumbnail usage

## Security

### Data Security

- **Encrypted Transmission**: HTTPS/TLS
- **Password Hashing**: bcrypt
- **Token Encryption**: JWT signing
- **SQL Injection Protection**: Parameterized queries

### Access Control

- **Authentication**: JWT + PAT
- **Authorization**: Role-based access control
- **Resource Ownership**: Users can only access their own resources

### Privacy Protection

- **Zero Telemetry**: No user data collection
- **Self-Hosted**: Data completely controlled by users
- **Open Source Transparency**: Code publicly auditable

---

**Related Topics**:
- [Development Guide](/development) - Learn how to contribute to development
- [API Reference](/api) - Learn about API design