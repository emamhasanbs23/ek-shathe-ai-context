# User Profiles & Avatars (S3 / CDN)

**Date:** 2026-12-14  
**Repos:** `ek-shathe-backend`, `ek_shathe_mobile`  
**Status:** Implemented

## Decisions

- Presigned PUT uploads (client → S3); API never receives image bytes
- Profile: name (editable own), email (visible own + others, not editable), avatarUrl
- Store `avatarKey` in DB; expose `avatarUrl = CDN_BASE_URL + key`
- Local learning storage: `npm run s3:local` (s3rver) or MinIO Docker when available
- Same env shape for later AWS S3 + CloudFront

## APIs

- `GET/PATCH /api/v1/profiles/me`
- `POST /api/v1/profiles/me/avatar/upload-url`
- `POST /api/v1/profiles/me/avatar/confirm`
- `GET /api/v1/profiles/:userId`

## Mobile

- Own profile from My Trips; other profile via member tap
