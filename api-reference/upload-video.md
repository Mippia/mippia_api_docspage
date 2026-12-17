# Upload video

Upload a music-video file for the AI music-video sub-label of the `youtube-labeling` model.

% PLANNED (2026-12-18): this endpoint does not exist on the platform yet.
% Merge this page only after the platform ships POST /api/v1/video and AI_DETECTION_VIDEO_INPUT=1 is set on the API server.

### Endpoint

| Method | URI             | Description |
| :--- |:----------------| :--- |
| POST | `/api/v1/video` | Upload a music-video file |

### Request Body

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `file` | binary | Yes | Video file (mp4, mov, webm, mkv, avi) with a video stream, up to 500 MB. Only the first 10 minutes are analyzed |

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
files = {
    "file": open("/path/to/music_video.mp4", "rb")
}

response = requests.post(url, headers=headers, files=files)
print(response.json())
```

## Response

| Field | Type     | Description                  |
| :--- |:---------|:-----------------------------|
| `videoId` | string   | Unique video identifier      |
| `title` | string   | filename                     |
| `createdAt` | string | ISO 8601 timestamp of upload |

```json
{
  "videoId": "VIDEO-UUID",
  "title": "music_video",
  "createdAt": "2026-12-18T05:29:20Z"
}
```

## Notes

- Use the `videoId` together with a `musicId` in `POST /api/v1/ai-detection/youtube-labeling`. Upload the track's audio separately with `POST /api/v1/music`.
- Links (for example YouTube URLs) are not accepted. Upload the file itself.
- Uploaded videos are deleted automatically after 30 days.
