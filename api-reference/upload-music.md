# Upload audiofile

Upload an audio file to inspect. The response's `musicId` is what every analysis endpoint takes.

### Endpoints

| Method | URI             | Description |
| :--- |:----------------| :--- |
| POST | `/api/v1/music` | Upload an audio file to inspect |
| GET | `/api/v1/music` | List your uploaded files |

## Upload

### Request Body (multipart/form-data)

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `file` | binary | Yes | Audio file: mp3, m4a, wav, flac, aac, aiff (aif, aifc), ogg (oga), opus or tta. Up to 2 GB |

- The file is converted to MP3 for analysis. Only the first 10 minutes are analyzed.
- `title` is the file name without its extension.
- To analyze a music video, upload it with [`POST /api/v1/video`](upload-video.md).

---

## Request Example

### cURL

```bash
curl https://platform.mippia.com/api/v1/music \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -X POST \
  -F "file=@/path/to/audio.mp3"
```

### Python

```python
import requests

url = "https://platform.mippia.com/api/v1/music"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

with open("/path/to/audio.mp3", "rb") as f:
    response = requests.post(url, headers=headers, files={"file": f})
print(response.json())
```

## Response

| Field | Type     | Description                  |
| :--- |:---------|:-----------------------------|
| `musicId` | string   | Unique music identifier      |
| `title` | string   | File name without its extension |
| `createdAt` | string | ISO 8601 timestamp of upload |

```json
{
  "musicId": "MUSIC-UUID",
  "title": "audio",
  "createdAt": "2025-12-04T05:29:20Z"
}
```

## Errors

| Status | When |
| :--- | :--- |
| `400` | The file has no name, or its audio could not be decoded |
| `401` | The `Authorization` header is missing |
| `404` | The API key does not exist |
| `413` | The file is larger than 2 GB |
| `415` | The extension or the file type is not supported |
| `422` | The `file` field is missing |

The API key is checked before the file is received, so a `401` or `404` comes back without waiting for the upload.

Error bodies look like this:

```json
{
  "detail": "Unsupported file extension.",
  "request_id": "..."
}
```

---

## List Uploads

```bash
curl "https://platform.mippia.com/api/v1/music?page=1&limit=20" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

### Query Parameters

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `page` | integer | `1` | Page number, from 1 |
| `limit` | integer | `20` | Items per page, 1 to 100 |
| `includeTotal` | boolean | `true` | Include `total` and `totalPages` |

### Response

Newest first. Uploads made with `POST /api/v1/video` are listed too.

```json
{
  "data": [
    {
      "musicId": "MUSIC-UUID",
      "title": "audio",
      "createdAt": "2025-12-04T05:29:20Z"
    }
  ],
  "page": 1,
  "limit": 20,
  "total": 1,
  "totalPages": 1,
  "hasNext": false,
  "hasPrev": false
}
```
