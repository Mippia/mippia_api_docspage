# Authentication

All API requests require authentication using an API key.

## Getting Your API Key

1. Sign up at [platform.mippia.com](https://platform.mippia.com)
2. Navigate to your dashboard
3. Go to Settings > API Keys
4. Generate a new API key
5. Copy and store it securely

## Using Your API Key

Include your API key in the `Authorization` header for all requests:

```http
Authorization: Bearer YOUR_API_KEY
```

## Example Request

```bash
curl https://platform.mippia.com/api/v1/ai-detection/standard \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -X POST \
  -d '{"musicId": "YOUR_MUSIC_ID"}'
```

A request without the header gets `401`. A key that does not exist or was revoked gets `404`. For uploads, the key is checked before the file is received, so a wrong key fails at once instead of after the upload.

> ⚠️ **Warning:** Never share your API key publicly or commit it to version control.