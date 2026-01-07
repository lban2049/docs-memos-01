# 附件 API

**父主题**：[API 参考](/api)

附件 API 提供文件上传、下载和管理功能。

## 附件操作

### 上传附件

上传文件作为附件。

```
POST /api/v1/attachments
```

**认证**：需要

**Content-Type**：`multipart/form-data`

**表单字段：**
- `file`（必需）：文件数据
- `filename`（可选）：自定义文件名

**请求示例（cURL）：**
```bash
curl -X POST https://your-memos.com/api/v1/attachments \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -F "file=@/path/to/image.png" \
  -F "filename=my-image.png"
```

**请求示例（Python）：**
```python
import requests

url = "https://your-memos.com/api/v1/attachments"
headers = {"Authorization": "Bearer YOUR_TOKEN"}
files = {"file": open("image.png", "rb")}
data = {"filename": "my-image.png"}

response = requests.post(url, headers=headers, files=files, data=data)
print(response.json())
```

**响应示例：**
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

**字段说明：**
- `name`：资源名称
- `uid`：唯一标识符
- `type`：MIME 类型
- `size`：文件大小（字节）
- `filename`：文件名
- `url`：访问 URL
- `thumbnailUrl`：缩略图 URL（仅图片）

### 列出附件

获取附件列表。

```
GET /api/v1/attachments
```

**认证**：需要

**查询参数：**
- `page_size`（可选）：每页数量，默认 10
- `page_token`（可选）：分页令牌
- `filter`（可选）：过滤条件

**请求示例：**
```bash
curl -X GET "https://your-memos.com/api/v1/attachments?page_size=20" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**响应示例：**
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

### 获取附件详情

获取指定附件的详细信息。

```
GET /api/v1/attachments/{id}
```

**认证**：需要

**请求示例：**
```bash
curl -X GET https://your-memos.com/api/v1/attachments/123 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**响应示例：**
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

### 更新附件

更新附件的元信息。

```
PATCH /api/v1/attachments/{id}
```

**认证**：需要（仅创建者或管理员）

**请求体：**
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

**可更新字段：**
- `filename`：文件名
- `memo`：关联的笔记

### 删除附件

永久删除附件及其文件。

```
DELETE /api/v1/attachments/{id}
```

**认证**：需要（仅创建者或管理员）

**请求示例：**
```bash
curl -X DELETE https://your-memos.com/api/v1/attachments/123 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**注意**：
- 删除操作不可恢复
- 会从存储中删除物理文件
- 关联笔记中的引用需要手动清理

## 附件访问

### 直接访问附件

无需 API 调用，直接通过 URL 访问附件。

```
GET /o/r/attachments/{id}/{filename}
```

**认证**：取决于关联笔记的可见性

**示例：**
```
https://your-memos.com/o/r/attachments/123/screenshot.png
```

### 访问缩略图

获取图片附件的缩略图。

```
GET /o/r/attachments/{id}/thumbnail/{filename}
```

**缩略图规格：**
- 最大宽度：512px
- 保持宽高比
- JPEG 格式
- 质量：80%

**示例：**
```
https://your-memos.com/o/r/attachments/123/thumbnail/screenshot.png
```

## 附件类型

### 支持的文件类型

Memos 支持所有文件类型，常见类型包括：

**图片：**
- `image/png`
- `image/jpeg`
- `image/gif`
- `image/svg+xml`
- `image/webp`

**文档：**
- `application/pdf`
- `text/plain`
- `text/markdown`
- `application/msword`
- `application/vnd.openxmlformats-officedocument.wordprocessingml.document`

**视频音频：**
- `video/mp4`
- `video/webm`
- `audio/mpeg`
- `audio/wav`

### 文件大小限制

默认限制：
- 单个文件：32 MB
- 可通过配置调整

上传超过限制的文件会返回错误：
```json
{
  "code": 3,
  "message": "file size exceeds limit"
}
```

## 存储配置

### 本地存储

默认使用本地文件系统存储：

**存储路径：**
```
{MEMOS_DATA}/assets/attachments/{id}/{filename}
```

### S3 对象存储

配置 S3 存储后，新上传的附件会保存到 S3。

**配置示例（通过实例设置）：**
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

## 使用示例

### Python 完整示例

```python
import requests
import os

class MemosAttachmentClient:
    def __init__(self, base_url, token):
        self.base_url = base_url
        self.headers = {"Authorization": f"Bearer {token}"}
    
    def upload_file(self, file_path, custom_filename=None):
        """上传文件"""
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
        """列出附件"""
        response = requests.get(
            f"{self.base_url}/api/v1/attachments",
            headers=self.headers,
            params={"page_size": page_size}
        )
        return response.json()
    
    def get_attachment(self, attachment_id):
        """获取附件详情"""
        response = requests.get(
            f"{self.base_url}/api/v1/attachments/{attachment_id}",
            headers=self.headers
        )
        return response.json()
    
    def download_attachment(self, attachment_url, save_path):
        """下载附件"""
        response = requests.get(attachment_url, headers=self.headers)
        
        with open(save_path, 'wb') as f:
            f.write(response.content)
        
        return save_path
    
    def delete_attachment(self, attachment_id):
        """删除附件"""
        response = requests.delete(
            f"{self.base_url}/api/v1/attachments/{attachment_id}",
            headers=self.headers
        )
        return response.status_code == 200

# 使用示例
client = MemosAttachmentClient("https://your-memos.com", "YOUR_TOKEN")

# 上传文件
attachment = client.upload_file("screenshot.png")
print(f"Uploaded: {attachment['name']}")
print(f"URL: {attachment['url']}")

# 列出所有附件
attachments = client.list_attachments()
print(f"Total attachments: {len(attachments['attachments'])}")

# 下载附件
client.download_attachment(attachment['url'], "downloaded.png")

# 删除附件
# client.delete_attachment(attachment['name'].split('/')[-1])
```

### JavaScript 示例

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

// 使用示例
const client = new MemosAttachmentClient('https://your-memos.com', 'YOUR_TOKEN');

// 上传文件（从 input[type=file] 获取）
const fileInput = document.querySelector('input[type="file"]');
fileInput.addEventListener('change', async (e) => {
  const file = e.target.files[0];
  const attachment = await client.uploadFile(file);
  console.log('Uploaded:', attachment.url);
});

// 列出附件
const attachments = await client.listAttachments();
console.log('Attachments:', attachments.attachments);
```

## 常见问题

### Q: 如何限制上传文件类型？

A: 在服务器配置中设置允许的 MIME 类型白名单或禁止的扩展名黑名单。

### Q: 附件删除后能恢复吗？

A: 不能。删除操作会永久删除物理文件，建议在删除前做好备份。

### Q: 如何迁移到 S3 存储？

A: 在实例设置中配置 S3 参数，新上传的附件会自动使用 S3。已有附件需要手动迁移。

### Q: 如何批量上传附件？

A: API 不支持批量上传，需要逐个调用上传接口。建议使用并发请求提高效率。

---

**相关主题**：
- [附件管理](/features/attachment) - 附件功能使用指南
- [笔记 API](/api/memo) - 笔记附件关联
