# Feature Usage Guide

**Prerequisites**: [Quick Start](/getting-started) - Complete the installation and deployment of Memos

Memos provides rich note management features. This guide will detail the usage methods and best practices for each core feature.

## Feature Overview

The core features of Memos include:

- **Note Management**: Create, edit, query, and manage notes with Markdown support
- **Users and Permissions**: Multi-user support, role-based access control, and authentication
- **Attachment Management**: Upload and manage images, files, and other attachments
- **Tags and Shortcuts**: Categorize notes with tags and quick access through shortcuts

<!-- afs:image id="features-overview" desc="Memos feature module overview diagram showing the relationships between notes, users, attachments, tags, and other modules" -->

## Core Concepts

### Memo

Memo is the core data unit in Memos. Each memo contains:
- **Content**: Text content in Markdown format
- **Visibility**: Public, private, or link-only access
- **Attachments**: Associated images, files, etc.
- **Relations**: Reference relationships with other memos
- **Tags**: Categorization and organization of memos

### Users and Roles

Memos supports multiple users, each with different roles:
- **HOST**: System administrator with full permissions
- **USER**: Regular user managing their own notes
- **GUEST**: Visitor with read-only access

### Visibility Levels

Notes support three visibility levels:
- **PRIVATE**: Private, visible only to the creator
- **PROTECTED**: Protected, visible to anyone with the link
- **PUBLIC**: Public, visible to everyone

## Feature Module Details

This section contains the following sub-documents detailing the usage of each feature module:

- [Note Management](/features/memo-management) - Create, edit, query, and manage notes
- [Users and Permissions](/features/user-management) - User management, authentication, and access control
- [Attachment Management](/features/attachment) - File upload, storage, and attachment management
- [Tags and Shortcuts](/features/tags-shortcuts) - Use tags for categorization and shortcuts to improve efficiency

## Best Practices

### Note Organization

1. **Use tags for categorization**: Add meaningful tags to notes for easy classification and retrieval
2. **Establish note relationships**: Use `@memo-id` syntax to reference other notes and build a knowledge network
3. **Set appropriate visibility**: Choose the right visibility level based on content nature

### Search and Filtering

1. **Use keyword search**: Enter keywords in the search box to quickly find notes
2. **Filter by tags**: Click on tags to quickly filter related notes
3. **Use shortcuts**: Create frequently used filter conditions as shortcuts

### Data Management

1. **Regular backups**: Export note data for backup purposes
2. **Clean up unused attachments**: Regularly check and delete unnecessary attachments
3. **Archive old notes**: Use tags or visibility settings to manage old content

---

**Sub-documents**:
- [Note Management](/features/memo-management)
- [Users and Permissions](/features/user-management)
- [Attachment Management](/features/attachment)
- [Tags and Shortcuts](/features/tags-shortcuts)

**Related Topics**:
- [API Reference](/api) - Feature integration through API