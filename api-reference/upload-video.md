# Upload video

Upload a music video. MIPPIA extracts its audio and returns a `musicId`, the same response as [`POST /api/v1/music`](upload-music.md).

Use the `musicId` with any analysis endpoint, as you would for an audio upload. [`youtube-labeling`](ai-detection.md) also analyzes the video itself for the AI music-video sub-label (`sub_labels.ai_mv`). The other models use only the audio.

### Endpoint

| Method | URI             | Description |
| :--- |:----------------| :--- |
| POST | `/api/v1/video` | Upload a music video |

### Request Body (multipart/form-data)

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `file` | binary | Yes | Video file: mp4, mov, mkv, webm or avi, up to 2 GB. It must have a video stream and an audio stream |

- Only the first 10 minutes of the audio are analyzed.
- Links (for example YouTube URLs) are not accepted. Upload the file itself.
- A large file takes as long as its upload. Set your client's timeout accordingly.

---

## Request Example

### cURL

```bash
curl https://platform.mippia.com/api/v1/video \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -X POST \
  -F "file=@/path/to/music_video.mp4"
```

### Python

```python
import requests

url = "https://platform.mippia.com/api/v1/video"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

with open("/path/to/music_video.mp4", "rb") as f:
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
  "title": "music_video",
  "createdAt": "2026-12-21T05:29:20Z"
}
```

Then request the analysis with that `musicId`:

```bash
curl https://platform.mippia.com/api/v1/ai-detection/youtube-labeling \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -X POST \
  -d '{"musicId": "MUSIC-UUID"}'
```

## Errors

| Status | When |
| :--- | :--- |
| `400` | The file has no name, or no audio could be extracted (for example, a video without sound) |
| `401` | The `Authorization` header is missing |
| `404` | The API key does not exist |
| `413` | The file is larger than 2 GB |
| `415` | The extension is not supported, or the file is not a valid video for its extension |
| `422` | The `file` field is missing |

The API key is checked before the file is received, so a `401` or `404` comes back without waiting for the upload.
