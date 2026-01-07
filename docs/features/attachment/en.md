# Attachment Management

**Parent Topic**: [Feature Guide](/features)

Memos supports adding attachments to notes, including various file types such as images, documents, videos, and more. Attachments can be stored in the local file system or S3-compatible object storage.

## Attachment Types

Memos supports multiple attachment types:

### Images

Supported image formats:
- PNG
- JPEG/JPG
- GIF
- SVG
- WebP

Image attachments automatically generate thumbnails to optimize loading performance.

### Documents

Supported document formats:
- PDF
- TXT
- Markdown
- Word (.doc, .docx)
- Excel (.xls, .xlsx)

### Video and Audio

Supported media formats:
- MP4
- WebM
- MP3
- WAV

### Other Files

Any file type is supported as an attachment, though preview may not be available.

## Uploading Attachments

### Upload via Interface

1. Click the attachment button 📎 in the note editor
2. Select the file to upload
3. Wait for the upload to complete
4. The attachment will be automatically inserted into the note

### Drag and Drop Upload

Drag files directly into the editor to upload.

### Paste Upload

After copying an image, press `Ctrl/Cmd + V` in the editor to paste and upload.

### Upload via API

Upload attachments using the API:

```bash
POST /api/v1/attachments
Content-Type: multipart/form-data

file: <binary data>
filename: example.png
```

## Managing Attachments

### View Attachment List

View all attachments:

```bash
GET /api/v1/attachments
```

Supported filter options:
- Search by filename
- Filter by type
- Sort by size

### Get Attachment Details

```bash
GET /api/v1/attachments/{id}
```

Returns attachment metadata:
- ID
- Filename
- File size
- MIME type
- Creation time
- Storage path
- Access URL

### Update Attachment

You can update certain attachment information:

```bash
PATCH /api/v1/attachments/{id}
```

Updatable fields:
- `filename`: Filename
- `memo_id`: Associated note ID

### Delete Attachment

Deleting an attachment is a permanent operation:

```bash
DELETE /api/v1/attachments/{id}
```

When deleting an attachment:
- File is removed from storage
- Association with note is removed
- Operation is irreversible

## Note-Attachment Association

### Add Attachments to Note

Set the attachment list for a note:

```bash
PATCH /api/v1/memos/{memo_id}/attachments

{
  "attachments": [
    "attachments/123",
    "attachments/456"
  ]
}
```

### View Note Attachments

Get all attachments for a note:

```bash
GET /api/v1/memos/{memo_id}/attachments
```

Returns a list of attachments, including:
- Attachment ID
- Filename
- File size
- Access URL
- Thumbnail URL (for image types)

### Reference Attachments in Notes

After uploading an attachment, a reference is automatically inserted into the note content:

**Images:**
```markdown
![filename](https://your-memos.com/o/r/attachments/123/filename.png)
```

**Other files:**
```markdown
[filename.pdf](https://your-memos.com/o/r/attachments/456/filename.pdf)
```

## Storage Configuration

### Local Storage (Default)

Attachments are stored in the local file system by default:

```
~/.memos/assets/
```

Configuration example:

```bash
MEMOS_DATA=/var/opt/memos
```

Attachments will be saved to the `$MEMOS_DATA/assets/` directory.

### S3 Object Storage

Memos supports S3-compatible object storage services:

**Supported services:**
- Amazon S3
- MinIO
- Alibaba Cloud OSS
- Tencent Cloud COS
- Other S3-compatible services

**Configuration method:**

Configure S3 in instance settings:

```json
{
  "storage_service_id": "s3",
  "endpoint": "https://s3.amazonaws.com",
  "region": "us-east-1",
  "bucket": "memos-attachments",
  "access_key": "your-access-key",
  "secret_key": "your-secret-key",
  "url_prefix": "https://cdn.example.com",
  "url_suffix": ""
}
```

**Field descriptions:**
- `endpoint`: S3 endpoint address
- `region`: Region
- `bucket`: Bucket name
- `access_key`: Access key
- `secret_key`: Secret key
- `url_prefix`: CDN prefix (optional)
- `url_suffix`: URL suffix (optional)

<!-- afs:image id="storage-config" key="memos-storage-architecture" desc="Memos storage architecture diagram showing how local storage and S3 object storage work" -->

## Attachment Access

### Public Access

Attachment access permissions depend on the visibility of the associated note:
- PRIVATE note attachments: Accessible only to the creator
- PROTECTED note attachments: Accessible to anyone with the link
- PUBLIC note attachments: Accessible to everyone

### Access URLs

Attachments can be accessed in two ways:

**Direct access:**
```
GET /o/r/attachments/{id}/{filename}
```

**API access:**
```
GET /api/v1/attachments/{id}
```

### Thumbnails

Image attachments automatically generate thumbnails:

```
GET /o/r/attachments/{id}/thumbnail/{filename}
```

Thumbnail specifications:
- Maximum width: 512px
- Maintains aspect ratio
- JPEG format
- Quality: 80%

## Attachment Limitations

### File Size Limits

Default limits:
- Single file: 32 MB
- Can be adjusted in configuration

### File Type Restrictions

All file types are allowed by default, but can be configured:
- Whitelist of allowed MIME types
- Blacklist of prohibited file extensions

### Storage Space Limits

Varies by storage method:
- **Local storage**: Limited by disk space
- **S3 storage**: Limited by bucket quota

## Best Practices

### File Naming

1. **Use meaningful filenames**: `project-screenshot.png` is better than `IMG_1234.png`
2. **Avoid non-ASCII characters and special symbols**: Use English and hyphens
3. **Include dates**: `report-2024-01-15.pdf`

### Image Optimization

1. **Compress images**: Use tools to compress images before uploading
2. **Choose appropriate formats**:
   - Photos: JPEG
   - Charts/icons: PNG or SVG
   - Animations: GIF or WebP
3. **Appropriate dimensions**: Avoid uploading oversized images

### Storage Management

1. **Regular cleanup**: Delete unnecessary attachments
2. **Backup important attachments**: Regularly backup the attachments directory
3. **Use object storage**: S3 is recommended for production environments

### Security

1. **Control access permissions**: Set note visibility appropriately
2. **Scan for viruses**: Perform security checks on uploaded files
3. **Prevent hotlinking**: Configure CDN anti-hotlinking policies

---

**Related Topics**:
- [Note Management](/features/memo-management) - Using attachments in notes
- [Attachment API](/api/attachment) - Managing attachments via API