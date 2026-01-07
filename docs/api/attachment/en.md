# Attachment API

**Parent Topic**: [API Reference](/api)

The Attachment API provides file upload, download, and management capabilities.

## Attachment Operations

### Upload Attachment

Upload a file as an attachment.

```
POST /api/v1/attachments
```

**Authentication**: Required

**Content-Type**: `multipart/form-data`

**Form Fields:**
- `file` (required): File data
- `filename` (optional): Custom filename

**Request Example (cURL):**
```bash
curl -X POST https://your-memos.com/api/v1/attachments \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -F "file=@/path/to/image.png" \
  -F "filename=my-image.png"
```

**Request Example (Python):**
```python
import requests

url = "https://your-memos.com/api/v1/attachments"
headers = {"Authorization": "Bearer YOUR_TOKEN"}
files = {"file": open("image.png", "rb")}
data = {"filename": "my-image.png"}

response = requests.post(url, headers=headers, files=files, data=data)
print(response.json())
```

**Response Example:**
```json
{
  "name": "attachments/123",
  "uid": "file-abc123",
  "type": "image/png",
  "size": "102400",
  "filename": "my-image.png",
  "memo": "",
  "createTime": "2024-01-15T10:00:00Z",
  "url": "https://your-memos.com/o/r/attachments/123/my-image.png",
  "thumbnailUrl": "https://your-memos.com/o/r/attachments/123/thumbnail/my-image.png"
}
```

**Field Descriptions:**
- `name`: Resource name
- `uid`: Unique identifier
- `type`: MIME type
- `size`: File size (bytes)
- `filename`: Filename
- `url`: Access URL
- `thumbnailUrl`: Thumbnail URL (images only)

### List Attachments

Retrieve a list of attachments.

```
GET /api/v1/attachments
```

**Authentication**: Required

**Query Parameters:**
- `page_size` (optional): Items per page, default 10
- `page_token` (optional): Pagination token
- `filter` (optional): Filter criteria

**Request Example:**
```bash
curl -X GET "https://your-memos.com/api/v1/attachments?page_size=20" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Response Example:**
```json
{
  "attachments": [
    {
      "name": "attachments/123",
      "uid": "file-abc123",
      "type": "image/png",
      "size": "102400",
      "filename": "screenshot.png",
      "createTime": "2024-01-15T10:00:00Z"
    },
    {
      "name": "attachments/124",
      "type": "application/pdf",
      "size": "204800",
      "filename": "document.pdf"
    }
  ],
  "nextPageToken": "def456"
}
```

### Get Attachment Details

Retrieve detailed information for a specific attachment.

```
GET /api/v1/attachments/{id}
```

**Authentication**: Required

**Request Example:**
```bash
curl -X GET https://your-memos.com/api/v1/attachments/123 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Response Example:**
```json
{
  "name": "attachments/123",
  "uid": "file-abc123",
  "type": "image/png",
  "size": "102400",
  "filename": "screenshot.png",
  "memo": "memos/456",
  "createTime": "2024-01-15T10:00:00Z",
  "url": "https://your-memos.com/o/r/attachments/123/screenshot.png",
  "thumbnailUrl": "https://your-memos.com/o/r/attachments/123/thumbnail/screenshot.png",
  "storage": {
    "type": "LOCAL",
    "path": "/var/opt/memos/assets/attachments/123/screenshot.png"
  }
}
```

### Update Attachment

Update attachment metadata.

```
PATCH /api/v1/attachments/{id}
```

**Authentication**: Required (creator or admin only)

**Request Body:**
```json
{
  "attachment": {
    "name": "attachments/123",
    "filename": "new-filename.png",
    "memo": "memos/789"
  },
  "updateMask": {
    "paths": ["filename", "memo"]
  }
}
```

**Updatable Fields:**
- `filename`: Filename
- `memo`: Associated memo

### Delete Attachment

Permanently delete an attachment and its file.

```
DELETE /api/v1/attachments/{id}
```

**Authentication**: Required (creator or admin only)

**Request Example:**
```bash
curl -X DELETE https://your-memos.com/api/v1/attachments/123 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Notes:**
- Deletion is irreversible
- Physical file will be removed from storage
- References in associated memos need to be cleaned up manually

## Attachment Access

### Direct Attachment Access

Access attachments directly via URL without API calls.

```
GET /o/r/attachments/{id}/{filename}
```

**Authentication**: Depends on associated memo's visibility

**Example:**
```
https://your-memos.com/o/r/attachments/123/screenshot.png
```

### Access Thumbnail

Retrieve thumbnail for image attachments.

```
GET /o/r/attachments/{id}/thumbnail/{filename}
```

**Thumbnail Specifications:**
- Maximum width: 512px
- Maintains aspect ratio
- JPEG format
- Quality: 80%

**Example:**
```
https://your-memos.com/o/r/attachments/123/thumbnail/screenshot.png
```

## Attachment Types

### Supported File Types

Memos supports all file types, including common types:

**Images:**
- `image/png`
- `image/jpeg`
- `image/gif`
- `image/svg+xml`
- `image/webp`

**Documents:**
- `application/pdf`
- `text/plain`
- `text/markdown`
- `application/msword`
- `application/vnd.openxmlformats-officedocument.wordprocessingml.document`

**Video/Audio:**
- `video/mp4`
- `video/webm`
- `audio/mpeg`
- `audio/wav`

### File Size Limits

Default limits:
- Single file: 32 MB
- Configurable

Uploading files exceeding the limit will return an error:
```json
{
  "code": 3,
  "message": "file size exceeds limit"
}
```

## Storage Configuration

### Local Storage

Uses local filesystem storage by default:

**Storage Path:**
```
{MEMOS_DATA}/assets/attachments/{id}/{filename}
```

### S3 Object Storage

After configuring S3 storage, newly uploaded attachments will be saved to S3.

**Configuration Example (via instance settings):**
```json
{
  "storage_service_id": "s3",
  "endpoint": "https://s3.amazonaws.com",
  "region": "us-east-1",
  "bucket": "memos-attachments",
  "access_key": "your-access-key",
  "secret_key": "your-secret-key"
}
```

## Usage Examples

### Complete Python Example

```python
import requests
import os

class MemosAttachmentClient:
    def __init__(self, base_url, token):
        self.base_url = base_url
        self.headers = {"Authorization": f"Bearer {token}"}
    
    def upload_file(self, file_path, custom_filename=None):
        """Upload a file"""
        filename = custom_filename or os.path.basename(file_path)
        
        with open(file_path, 'rb') as f:
            files = {'file': (filename, f)}
            data = {'filename': filename}
            
            response = requests.post(
                f"{self.base_url}/api/v1/attachments",
                headers=self.headers,
                files=files,
                data=data
            )
        
        return response.json()
    
    def list_attachments(self, page_size=20):
        """List attachments"""
        response = requests.get(
            f"{self.base_url}/api/v1/attachments",
            headers=self.headers,
            params={"page_size": page_size}
        )
        return response.json()
    
    def get_attachment(self, attachment_id):
        """Get attachment details"""
        response = requests.get(
            f"{self.base_url}/api/v1/attachments/{attachment_id}",
            headers=self.headers
        )
        return response.json()
    
    def download_attachment(self, attachment_url, save_path):
        """Download an attachment"""
        response = requests.get(attachment_url, headers=self.headers)
        
        with open(save_path, 'wb') as f:
            f.write(response.content)
        
        return save_path
    
    def delete_attachment(self, attachment_id):
        """Delete an attachment"""
        response = requests.delete(
            f"{self.base_url}/api/v1/attachments/{attachment_id}",
            headers=self.headers
        )
        return response.status_code == 200

# Usage example
client = MemosAttachmentClient("https://your-memos.com", "YOUR_TOKEN")

# Upload a file
attachment = client.upload_file("screenshot.png")
print(f"Uploaded: {attachment['name']}")
print(f"URL: {attachment['url']}")

# List all attachments
attachments = client.list_attachments()
print(f"Total attachments: {len(attachments['attachments'])}")

# Download an attachment
client.download_attachment(attachment['url'], "downloaded.png")

# Delete an attachment
# client.delete_attachment(attachment['name'].split('/')[-1])
```

### JavaScript Example

```javascript
class MemosAttachmentClient {
  constructor(baseUrl, token) {
    this.baseUrl = baseUrl;
    this.headers = {
      'Authorization': `Bearer ${token}`
    };
  }

  async uploadFile(file, customFilename = null) {
    const formData = new FormData();
    formData.append('file', file);
    if (customFilename) {
      formData.append('filename', customFilename);
    }

    const response = await fetch(`${this.baseUrl}/api/v1/attachments`, {
      method: 'POST',
      headers: this.headers,
      body: formData
    });

    return response.json();
  }

  async listAttachments(pageSize = 20) {
    const response = await fetch(
      `${this.baseUrl}/api/v1/attachments?page_size=${pageSize}`,
      { headers: this.headers }
    );

    return response.json();
  }

  async deleteAttachment(attachmentId) {
    const response = await fetch(
      `${this.baseUrl}/api/v1/attachments/${attachmentId}`,
      {
        method: 'DELETE',
        headers: this.headers
      }
    );

    return response.ok;
  }
}

// Usage example
const client = new MemosAttachmentClient('https://your-memos.com', 'YOUR_TOKEN');

// Upload a file (from input[type=file])
const fileInput = document.querySelector('input[type="file"]');
fileInput.addEventListener('change', async (e) => {
  const file = e.target.files[0];
  const attachment = await client.uploadFile(file);
  console.log('Uploaded:', attachment.url);
});

// List attachments
const attachments = await client.listAttachments();
console.log('Attachments:', attachments.attachments);
```

## FAQ

### Q: How to restrict uploaded file types?

A: Set an allowed MIME type whitelist or a forbidden extension blacklist in the server configuration.

### Q: Can deleted attachments be recovered?

A: No. Deletion permanently removes the physical file. It is recommended to make backups before deletion.

### Q: How to migrate to S3 storage?

A: Configure S3 parameters in instance settings, and newly uploaded attachments will automatically use S3. Existing attachments need to be migrated manually.

### Q: How to upload attachments in batch?

A: The API does not support batch uploads; you need to call the upload endpoint individually. It is recommended to use concurrent requests for efficiency.

---

**Related Topics**:
- [Attachment Management](/features/attachment) - Attachment feature usage guide
- [Memo API](/api/memo) - Memo attachment associations