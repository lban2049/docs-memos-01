# Memo Management

**Parent Topic**: [Feature Guide](/features)

Memo is the core feature of Memos, supporting complete CRUD operations including create, edit, query, and delete, as well as advanced features like attachments, relations, comments, and reactions.

## Creating Memos

### Basic Creation

Enter content in the editor on the main interface, with Markdown format support:

```markdown
# This is a heading

This is a paragraph of plain text.

- List item 1
- List item 2

**Bold text** and *italic text*
```

After entering the content, click the "Save" button to create the memo.

### Setting Visibility

You can choose the visibility level when creating a memo:

- **PRIVATE**: Default option, visible only to yourself
- **PROTECTED**: Accessible to anyone with the link
- **PUBLIC**: Visible to everyone

### Using Tags

Add tags in memo content using the `#tagname` syntax:

```markdown
Today I learned the basics of #golang and #docker.

#learning-notes #technology
```

The system will automatically recognize and extract tags for easy filtering and retrieval.

## Editing Memos

### Updating Content

Click the edit button in the upper right corner of the memo, modify the content, and save. The following fields can be updated:

- **content**: Memo content
- **visibility**: Visibility level
- **pinned**: Whether to pin
- **display_time**: Display time (can modify the display order of memos)

### Pinning Memos

Important memos can be pinned, and pinned memos will appear at the top of the list:

```markdown
[Click pin button] 📌
```

## Querying Memos

### List Query

Memos supports multiple filtering and sorting options:

**Filter by visibility:**
```
filter: visibility == "PRIVATE"
filter: visibility == "PUBLIC"
```

**Filter by tag:**
```
filter: tag == "golang"
```

**Filter by creator:**
```
filter: creator == "users/1"
```

**Search by content:**
```
filter: content contains "docker"
```

### Pagination

Queries support pagination parameters:
- **page_size**: Number per page (default 10, maximum 100)
- **page_token**: Pagination token

### Sorting

Supports the following sorting methods:
- By creation time
- By update time
- By display time
- By pinned status

## Deleting Memos

Deleting a memo is a permanent operation and cannot be undone. Please use with caution.

Click the delete button in the upper right corner of the memo and confirm to delete.

## Advanced Features

### Memo Relations

Memos supports establishing relations between memos to create a knowledge network:

**Referencing other memos:**
```markdown
Related memo: @memos/123
```

**Setting memo relations:**
- **REFERENCE**: Reference relation
- **COMMENT**: Comment relation

<!-- afs:image id="memo-relations" key="memo-knowledge-graph" desc="Memo relations graph showing reference and association relationships between memos" -->

### Memo Comments

You can add comments to memos to create discussions:

1. Open the memo detail page
2. Enter content in the comment section
3. Submit comment

Comments themselves are memos, associated with the parent memo.

### Memo Reactions

Supports adding emoji reactions to memos:

- 👍 Like
- ❤️ Love
- 😄 Happy
- etc...

Each user can react with each emoji only once per memo.

## Attachment Management

Memos can be associated with multiple attachments. See [Attachment Management](/features/attachment) for details.

### Adding Attachments

Click the attachment button in the editor and select the file to upload.

### Viewing Attachments

The memo detail page will display all associated attachments, with support for preview and download.

## Batch Operations

### Batch Query

Use filter conditions to query multiple memos:

```
GET /api/v1/memos?filter=tag=="golang"&page_size=50
```

### Batch Export

Memo data can be exported in JSON or Markdown format (requires API or third-party tools).

## Usage Tips

### Markdown Syntax

Memos supports full Markdown syntax:

```markdown
# Heading 1
## Heading 2

**Bold** *Italic* ~~Strikethrough~~

[Link](https://example.com)

`Inline code`

​```python
# Code block
print("Hello, Memos!")
​```

- Unordered list
1. Ordered list

> Quote text

| Header 1 | Header 2 |
|-------|-------|
| Cell 1 | Cell 2 |
```

### Keyboard Shortcuts

- `Ctrl/Cmd + Enter`: Submit memo
- `Ctrl/Cmd + B`: Bold
- `Ctrl/Cmd + I`: Italic

### Content Organization

1. **Use headings**: Organize content with Markdown headings
2. **Add tags**: Add category tags to memos
3. **Create associations**: Reference related memos to form a knowledge network
4. **Add attachments**: Associate images, documents, etc. as attachments

---

**Related Topics**:
- [Attachment Management](/features/attachment) - Manage memo attachments
- [Tags and Shortcuts](/features/tags-shortcuts) - Organize memos with tags
- [Memo API](/api/memo) - Manage memos through API