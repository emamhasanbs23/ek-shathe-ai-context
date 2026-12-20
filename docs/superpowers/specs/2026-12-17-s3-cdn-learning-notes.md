# How S3 + CDN work in Ek-Shathe (learning notes)

## Mental model

1. **S3 (here: local s3rver)** — private-ish object storage. The app never sends photo bytes through the API for storage. The API only creates a short-lived **presigned PUT URL**.
2. **CDN base URL** — the public URL prefix clients use to *read* images. Locally that is just the same s3rver HTTP path (`CDN_BASE_URL`). In production it would be CloudFront (or similar) in front of S3.

```
Mobile → API: POST /profiles/me/avatar/upload-url
API → Mobile: { uploadUrl, objectKey, publicUrl }
Mobile → S3: PUT bytes to uploadUrl
Mobile → API: POST /profiles/me/avatar/confirm { objectKey }
API → DB: save avatar_key
Clients → CDN_BASE_URL/avatar_key: GET image
```

## Run locally

```bash
# 1) Postgres + Redis (Compose)
cd ek-shathe-backend
docker compose up -d postgres redis

# 2) Migrate (includes avatar_key)
npm run migrate

# 3) Local S3 stand-in (terminal A)
npm run s3:local

# 4) API (terminal B) — do NOT use an old Docker API image without profiles
#    Prefer: docker compose stop api
npm run start:dev
```

Ensure `.env` has (see `.env.example`):

```
S3_ENDPOINT=http://localhost:9000
S3_BUCKET=ek-shathe-avatars
S3_ACCESS_KEY_ID=S3RVER
S3_SECRET_ACCESS_KEY=S3RVER
S3_FORCE_PATH_STYLE=true
CDN_BASE_URL=http://localhost:9000/ek-shathe-avatars
```

### Phone / emulator (critical)

`localhost` on the phone means the phone itself — uploads will fail with connection refused.

Set in `.env` (then rebuild/restart API):

```
S3_PUBLIC_ENDPOINT=http://YOUR_LAN_IP:9000
CDN_BASE_URL=http://YOUR_LAN_IP:9000/ek-shathe-avatars
```

- Physical device: same Wi‑Fi as Mac; use Mac LAN IP (`ipconfig getifaddr en0`)
- Android emulator: often `http://10.0.2.2:9000` instead of LAN IP
- Keep `npm run s3:local` running on the Mac while testing uploads

## Later: real AWS

Same code. Change env: real keys/region, drop or change `S3_ENDPOINT`, set `CDN_BASE_URL` to your CloudFront domain. No app rewrite.
