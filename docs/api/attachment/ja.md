# 添付ファイル API

**親トピック**：[API リファレンス](/api)

添付ファイル API は、ファイルのアップロード、ダウンロード、管理機能を提供します。

## 添付ファイル操作

### 添付ファイルをアップロード

ファイルを添付ファイルとしてアップロードします。

```
POST /api/v1/attachments
```

**認証**：必要

**Content-Type**：`multipart/form-data`

**フォームフィールド：**
- `file`（必須）：ファイルデータ
- `filename`（オプション）：カスタムファイル名

**リクエスト例（cURL）：**
```bash
curl -X POST https://your-memos.com/api/v1/attachments \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -F "file=@/path/to/image.png" \
  -F "filename=my-image.png"
```

**リクエスト例（Python）：**
```python
import requests

url = "https://your-memos.com/api/v1/attachments"
headers = {"Authorization": "Bearer YOUR_TOKEN"}
files = {"file": open("image.png", "rb")}
data = {"filename": "my-image.png"}

response = requests.post(url, headers=headers, files=files, data=data)
print(response.json())
```

**レスポンス例：**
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

**フィールド説明：**
- `name`：リソース名
- `uid`：一意識別子
- `type`：MIME タイプ
- `size`：ファイルサイズ（バイト）
- `filename`：ファイル名
- `url`：アクセス URL
- `thumbnailUrl`：サムネイル URL（画像のみ）

### 添付ファイル一覧を取得

添付ファイルのリストを取得します。

```
GET /api/v1/attachments
```

**認証**：必要

**クエリパラメータ：**
- `page_size`（オプション）：1ページあたりの件数、デフォルト 10
- `page_token`（オプション）：ページネーショントークン
- `filter`（オプション）：フィルター条件

**リクエスト例：**
```bash
curl -X GET "https://your-memos.com/api/v1/attachments?page_size=20" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**レスポンス例：**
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

### 添付ファイルの詳細を取得

指定した添付ファイルの詳細情報を取得します。

```
GET /api/v1/attachments/{id}
```

**認証**：必要

**リクエスト例：**
```bash
curl -X GET https://your-memos.com/api/v1/attachments/123 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**レスポンス例：**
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

### 添付ファイルを更新

添付ファイルのメタ情報を更新します。

```
PATCH /api/v1/attachments/{id}
```

**認証**：必要（作成者または管理者のみ）

**リクエストボディ：**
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

**更新可能なフィールド：**
- `filename`：ファイル名
- `memo`：関連付けられたメモ

### 添付ファイルを削除

添付ファイルとそのファイルを完全に削除します。

```
DELETE /api/v1/attachments/{id}
```

**認証**：必要（作成者または管理者のみ）

**リクエスト例：**
```bash
curl -X DELETE https://your-memos.com/api/v1/attachments/123 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**注意事項：**
- 削除操作は復元できません
- ストレージから物理ファイルが削除されます
- 関連メモ内の参照は手動でクリーンアップする必要があります

## 添付ファイルへのアクセス

### 添付ファイルへの直接アクセス

API 呼び出しなしで、URL から直接添付ファイルにアクセスします。

```
GET /o/r/attachments/{id}/{filename}
```

**認証**：関連メモの可視性に依存

**例：**
```
https://your-memos.com/o/r/attachments/123/screenshot.png
```

### サムネイルへのアクセス

画像添付ファイルのサムネイルを取得します。

```
GET /o/r/attachments/{id}/thumbnail/{filename}
```

**サムネイル仕様：**
- 最大幅：512px
- アスペクト比を維持
- JPEG 形式
- 品質：80%

**例：**
```
https://your-memos.com/o/r/attachments/123/thumbnail/screenshot.png
```

## 添付ファイルタイプ

### サポートされているファイルタイプ

Memos はすべてのファイルタイプをサポートしており、一般的なタイプには以下が含まれます：

**画像：**
- `image/png`
- `image/jpeg`
- `image/gif`
- `image/svg+xml`
- `image/webp`

**ドキュメント：**
- `application/pdf`
- `text/plain`
- `text/markdown`
- `application/msword`
- `application/vnd.openxmlformats-officedocument.wordprocessingml.document`

**動画・音声：**
- `video/mp4`
- `video/webm`
- `audio/mpeg`
- `audio/wav`

### ファイルサイズ制限

デフォルト制限：
- 単一ファイル：32 MB
- 設定により調整可能

制限を超えるファイルをアップロードするとエラーが返されます：
```json
{
  "code": 3,
  "message": "file size exceeds limit"
}
```

## ストレージ設定

### ローカルストレージ

デフォルトではローカルファイルシステムを使用してストレージします：

**ストレージパス：**
```
{MEMOS_DATA}/assets/attachments/{id}/{filename}
```

### S3 オブジェクトストレージ

S3 ストレージを設定すると、新しくアップロードされた添付ファイルは S3 に保存されます。

**設定例（インスタンス設定経由）：**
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

## 使用例

### Python 完全な例

```python
import requests
import os

class MemosAttachmentClient:
    def __init__(self, base_url, token):
        self.base_url = base_url
        self.headers = {"Authorization": f"Bearer {token}"}
    
    def upload_file(self, file_path, custom_filename=None):
        """ファイルをアップロード"""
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
        """添付ファイル一覧を取得"""
        response = requests.get(
            f"{self.base_url}/api/v1/attachments",
            headers=self.headers,
            params={"page_size": page_size}
        )
        return response.json()
    
    def get_attachment(self, attachment_id):
        """添付ファイルの詳細を取得"""
        response = requests.get(
            f"{self.base_url}/api/v1/attachments/{attachment_id}",
            headers=self.headers
        )
        return response.json()
    
    def download_attachment(self, attachment_url, save_path):
        """添付ファイルをダウンロード"""
        response = requests.get(attachment_url, headers=self.headers)
        
        with open(save_path, 'wb') as f:
            f.write(response.content)
        
        return save_path
    
    def delete_attachment(self, attachment_id):
        """添付ファイルを削除"""
        response = requests.delete(
            f"{self.base_url}/api/v1/attachments/{attachment_id}",
            headers=self.headers
        )
        return response.status_code == 200

# 使用例
client = MemosAttachmentClient("https://your-memos.com", "YOUR_TOKEN")

# ファイルをアップロード
attachment = client.upload_file("screenshot.png")
print(f"Uploaded: {attachment['name']}")
print(f"URL: {attachment['url']}")

# すべての添付ファイルを一覧表示
attachments = client.list_attachments()
print(f"Total attachments: {len(attachments['attachments'])}")

# 添付ファイルをダウンロード
client.download_attachment(attachment['url'], "downloaded.png")

# 添付ファイルを削除
# client.delete_attachment(attachment['name'].split('/')[-1])
```

### JavaScript 例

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

// 使用例
const client = new MemosAttachmentClient('https://your-memos.com', 'YOUR_TOKEN');

// ファイルをアップロード（input[type=file] から取得）
const fileInput = document.querySelector('input[type="file"]');
fileInput.addEventListener('change', async (e) => {
  const file = e.target.files[0];
  const attachment = await client.uploadFile(file);
  console.log('Uploaded:', attachment.url);
});

// 添付ファイル一覧を取得
const attachments = await client.listAttachments();
console.log('Attachments:', attachments.attachments);
```

## よくある質問

### Q: アップロードするファイルタイプを制限するには？

A: サーバー設定で許可する MIME タイプのホワイトリストまたは禁止する拡張子のブラックリストを設定します。

### Q: 添付ファイルを削除した後、復元できますか？

A: できません。削除操作は物理ファイルを完全に削除するため、削除前にバックアップを取ることをお勧めします。

### Q: S3 ストレージへ移行するには？

A: インスタンス設定で S3 パラメータを設定すると、新しくアップロードされる添付ファイルは自動的に S3 を使用します。既存の添付ファイルは手動で移行する必要があります。

### Q: 添付ファイルを一括アップロードするには？

A: API は一括アップロードをサポートしていないため、アップロード API を個別に呼び出す必要があります。並行リクエストを使用して効率を向上させることをお勧めします。

---

**関連トピック**：
- [添付ファイル管理](/features/attachment) - 添付ファイル機能使用ガイド
- [メモ API](/api/memo) - メモと添付ファイルの関連付け