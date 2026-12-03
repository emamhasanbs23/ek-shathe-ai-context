# In-App Notifications Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (or executing-plans) to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax.

**Goal:** Durable in-app notifications for trip events: BullMQ after commit → Postgres rows → Notifications tab → trip detail. Notify others only.

**Architecture:** Domain services enqueue `create-notifications` jobs (soft-fail). Worker resolves recipients (exclude actor), inserts `notifications`. Mobile third tab lists/marks read and deep-links to trip detail. Cron daily for `TRIP_STARTING_SOON`.

**Tech Stack:** Sequelize, BullMQ + ioredis (via bullmq), Express, Flutter Riverpod/Retrofit/Freezed.

---

### Task 1: Notification model + list/read APIs

**Files:**
- Create: `ek-shathe-backend/src/models/notification.model.js`
- Modify: `ek-shathe-backend/src/models/index.js`
- Create: `ek-shathe-backend/src/modules/notifications/*`

- [ ] Model + associations
- [ ] Service: list, unreadCount, markRead, markAllRead
- [ ] Controller + routes + validation
- [ ] Mount `/api/v1/notifications` in `app.js`

### Task 2: BullMQ queue + worker + cron

**Files:**
- Create: `ek-shathe-backend/src/queues/notification.queue.js`
- Create: `ek-shathe-backend/src/queues/enqueueNotification.js`
- Create: `ek-shathe-backend/src/workers/notification.worker.js`
- Create: `ek-shathe-backend/src/workers/index.js`
- Modify: `package.json` (`bullmq`, `worker` script)
- Modify: `.env.example`

- [ ] Queue + enqueue helper (no-throw)
- [ ] Worker: resolve recipients by type, bulk create
- [ ] Cron: OPEN trips starting within 24h → `TRIP_STARTING_SOON` to active members
- [ ] `npm run worker`

### Task 3: Enqueue after domain events

**Files:**
- Modify: `trip.service.js`, `expense.service.js`, `settlement.service.js`

- [ ] Wire each event with type, tripId, actorUserId, meta

### Task 4: OpenAPI + Postman

- [ ] Document notification endpoints + jobs note
- [ ] Postman Notifications folder

### Task 5: Mobile notifications feature

**Files:**
- Create: API, models, repo, providers, page
- Modify: router, shell, routes, arb EN/ES
- Run: `build_runner` + `flutter gen-l10n`

- [ ] Third tab Notifications
- [ ] List + unread badge + mark read on tap → trip detail

### Task 6: Manual verify

- [ ] API + worker + Redis up
- [ ] Join request notifies organizer only; accept notifies requester; expense excludes actor
- [ ] Mark read + unread count
