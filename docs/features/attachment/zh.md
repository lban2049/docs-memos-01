# 附件管理

**父主题**：[功能使用指南](/features)

Memos 支持为笔记添加附件，包括图片、文档、视频等多种文件类型。附件可以存储在本地文件系统或 S3 兼容的对象存储中。

## 附件类型

Memos 支持多种附件类型：

### 图片

支持的图片格式：
- PNG
- JPEG/JPG
- GIF
- SVG
- WebP

图片附件会自动生成缩略图，优化加载性能。

### 文档

支持的文档格式：
- PDF
- TXT
- Markdown
- Word（.doc、.docx）
- Excel（.xls、.xlsx）

### 视频和音频

支持的媒体格式：
- MP4
- WebM
- MP3
- WAV

### 其他文件

支持任意文件类型作为附件，但可能无法预览。

## 上传附件

### 通过界面上传

1. 在笔记编辑器中点击附件按钮 📎
2. 选择要上传的文件
3. 等待上传完成
4. 附件会自动插入到笔记中

<!-- afs:image id="attachment-upload" desc="附件上传界面，展示文件选择和上传进度" -->

### 拖拽上传

将文件直接拖拽到编辑器中即可上传。

### 粘贴上传

复制图片后，在编辑器中按 `Ctrl/Cmd + V` 粘贴上传。

### 通过 API 上传

使用 API 上传附件：

```bash
POST /api/v1/attachments
Content-Type: multipart/form-data

file: <binary data>
filename: example.png
```

## 管理附件

### 查看附件列表

查看所有附件：

```bash
GET /api/v1/attachments
```

支持的过滤选项：
- 按文件名搜索
- 按类型过滤
- 按大小排序

### 获取附件详情

```bash
GET /api/v1/attachments/{id}
```

返回附件的元信息：
- ID
- 文件名
- 文件大小
- MIME 类型
- 创建时间
- 存储路径
- 访问 URL

### 更新附件

可以更新附件的部分信息：

```bash
PATCH /api/v1/attachments/{id}
```

支持更新的字段：
- `filename`：文件名
- `memo_id`：关联的笔记 ID

### 删除附件

删除附件是永久性操作：

```bash
DELETE /api/v1/attachments/{id}
```

删除附件时：
- 文件从存储中删除
- 与笔记的关联移除
- 操作不可恢复

## 笔记附件关联

### 添加附件到笔记

为笔记设置附件列表：

```bash
PATCH /api/v1/memos/{memo_id}/attachments

{
  "attachments": [
    "attachments/123",
    "attachments/456"
  ]
}
```

### 查看笔记附件

获取笔记的所有附件：

```bash
GET /api/v1/memos/{memo_id}/attachments
```

返回附件列表，包括：
- 附件 ID
- 文件名
- 文件大小
- 访问 URL
- 缩略图 URL（图片类型）

### 在笔记中引用附件

上传附件后，会自动在笔记内容中插入引用：

**图片：**
```markdown
![filename](https://your-memos.com/o/r/attachments/123/filename.png)
```

**其他文件：**
```markdown
[filename.pdf](https://your-memos.com/o/r/attachments/456/filename.pdf)
```

## 存储配置

### 本地存储（默认）

附件默认存储在本地文件系统：

```
~/.memos/assets/
```

配置示例：

```bash
MEMOS_DATA=/var/opt/memos
```

附件会保存到 `$MEMOS_DATA/assets/` 目录。

### S3 对象存储

Memos 支持 S3 兼容的对象存储服务：

**支持的服务：**
- Amazon S3
- MinIO
- 阿里云 OSS
- 腾讯云 COS
- 其他 S3 兼容服务

**配置方式：**

在实例设置中配置 S3：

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

**字段说明：**
- `endpoint`：S3 端点地址
- `region`：区域
- `bucket`：存储桶名称
- `access_key`：访问密钥
- `secret_key`：密钥
- `url_prefix`：CDN 前缀（可选）
- `url_suffix`：URL 后缀（可选）

<!-- afs:image id="storage-config" key="memos-storage-architecture" desc="Memos 存储架构图，展示本地存储和 S3 对象存储的工作原理" -->

## 附件访问

### 公开访问

附件的访问权限取决于关联笔记的可见性：
- PRIVATE 笔记的附件：仅创建者可访问
- PROTECTED 笔记的附件：拥有链接的人可访问
- PUBLIC 笔记的附件：所有人可访问

### 访问 URL

附件有两种访问方式：

**直接访问：**
```
GET /o/r/attachments/{id}/{filename}
```

**通过 API 访问：**
```
GET /api/v1/attachments/{id}
```

### 缩略图

图片附件会自动生成缩略图：

```
GET /o/r/attachments/{id}/thumbnail/{filename}
```

缩略图规格：
- 最大宽度：512px
- 保持宽高比
- JPEG 格式
- 质量：80%

## 附件限制

### 文件大小限制

默认限制：
- 单个文件：32 MB
- 可在配置中调整

### 文件类型限制

默认允许所有文件类型，可以配置：
- 允许的 MIME 类型白名单
- 禁止的文件扩展名黑名单

### 存储空间限制

根据存储方式不同：
- **本地存储**：受磁盘空间限制
- **S3 存储**：受存储桶配额限制

## 最佳实践

### 文件命名

1. **使用有意义的文件名**：`project-screenshot.png` 优于 `IMG_1234.png`
2. **避免中文和特殊字符**：使用英文和连字符
3. **包含日期**：`report-2024-01-15.pdf`

### 图片优化

1. **压缩图片**：上传前使用工具压缩图片
2. **选择合适格式**：
   - 照片：JPEG
   - 图表/图标：PNG 或 SVG
   - 动画：GIF 或 WebP
3. **合理尺寸**：避免上传过大的图片

### 存储管理

1. **定期清理**：删除不需要的附件
2. **备份重要附件**：定期备份附件目录
3. **使用对象存储**：生产环境建议使用 S3

### 安全性

1. **控制访问权限**：合理设置笔记可见性
2. **扫描病毒**：对上传文件进行安全检查
3. **防盗链**：配置 CDN 防盗链策略

---

**相关主题**：
- [笔记管理](/features/memo-management) - 在笔记中使用附件
- [附件 API](/api/attachment) - 通过 API 管理附件
