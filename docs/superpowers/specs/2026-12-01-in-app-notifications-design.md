# In-App Notifications Design (Week 6 Day 6+)

**Date:** 2026-12-01  
**Repos:** `ek-shathe-backend`, `ek_shathe_mobile`  
**Status:** Implemented (2026-12-01)  
**Depends on:** Redis (Day 5), trip/expense/settlement APIs

## Goal

Durable **in-app** notifications (not push): when trip-related events happen, **other** users get a row they can see in a Notifications tab; tapping opens that trip’s detail. BullMQ creates rows asynchronously after the domain write commits.

## Decisions

| Topic | Choice |
|-------|--------|
| Channel | In-app feed only (no FCM/APNs) |
| Recipients | **Others only** (never notify the actor) |
| Delivery | After Postgres commit → enqueue BullMQ job → worker inserts `notifications` rows |
| Persistence | PostgreSQL `notifications` table (source of truth for the feed) |
| Navigation | Mobile tap → existing trip detail route |
| Scope | Full stack in one slice (API + worker + mobile tab) |
| Cron | Daily (or hourly for learning) stub: enqueue reminders for OPEN trips starting within 24h (others = organizers? skip self) — keep minimal |

## Notification types (v1)

| Type | Trigger | Recipients |
|------|---------|------------|
| `JOIN_REQUESTED` | Join request created | Organizer |
| `JOIN_ACCEPTED` | Join accepted | Requester |
| `JOIN_REJECTED` | Join rejected | Requester |
| `TRIP_STARTED` | Status → STARTED | Other active members |
| `TRIP_SETTLING` | End trip & settle | Other active members |
| `TRIP_COMPLETED` | Complete trip | Other active members |
| `EXPENSE_CREATED` | Expense created | Other active members |
| `PAYMENT_MARKED_PAID` | Mark paid | Receiver |
| `PAYMENT_CONFIRMED` | Confirm payment | Payer |

## Data model

`notifications`

| Column | Notes |
|--------|--------|
| `id` | PK |
| `user_id` | Recipient |
| `trip_id` | Deep-link target |
| `type` | Enum string above |
| `title` | Short string |
| `body` | Short string |
| `read_at` | null = unread |
| `created_at` / `updated_at` | timestamps |

Indexes: `(user_id, created_at DESC)`, `(user_id, read_at)` for unread.

## Backend

### APIs (auth required)

- `GET /api/v1/notifications` — list for current user (newest first; limit/offset or simple limit 50)
- `GET /api/v1/notifications/unread-count` — `{ count }`
- `POST /api/v1/notifications/:id/read` — set `read_at` if owned
- `POST /api/v1/notifications/read-all` — mark all unread as read

### BullMQ

- Queue: `notifications`
- Job name: `create-notifications`
- Payload: `{ type, tripId, actorUserId, meta? }`
- Worker: resolve recipients (exclude `actorUserId`), insert rows, retries 3 + exponential backoff
- Enqueue **after** successful domain commit; on enqueue failure log only (API still 2xx)
- Separate process: `npm run worker` → `src/workers/index.js`
- Shared Redis connection from `REDIS_URL`
- Cron in worker: scan OPEN trips with `startDate` in next 24h → enqueue a simple `TRIP_REMINDER` to organizer only if not actor… (or skip reminder types in v1 if timeboxed — **include minimal cron that logs + optional enqueue to organizer excluding none**)

Locked cron behavior: once daily, find OPEN trips with start within 24h; enqueue notification type `TRIP_STARTING_SOON` to **all active members** (no actor). Safe and useful.

### Wire-up points (after commit)

- `createJoinRequest`, `acceptJoinRequest`, `rejectJoinRequest`, `updateTripStatus` (STARTED), `completeTrip`
- `generateSettlement` (SETTLING)
- `createExpense`
- `markPaid`, `confirmPayment`

## Mobile

- Third bottom-nav tab: **Notifications**
- List with unread styling; pull-to-refresh
- Tap → `tripDetailPath(tripId)` + mark that notification read
- App bar / tab badge from unread-count (poll on tab focus or after actions)
- API + Riverpod + l10n EN/ES

## Out of scope

- Push/email SMS
- Transactional outbox table
- Real-time websockets
- Notification preferences
- Redis-backed rate-limit store

## Success criteria

- Domain actions create jobs; worker inserts rows for others only
- List/unread/read APIs work
- Mobile tab shows items; tap opens trip detail
- API works if worker is down (events still succeed; notifications appear when worker catches up)
- Redis down: enqueue fails soft; domain APIs still succeed

## Verify

1. Start Redis + API + worker
2. User B requests join → organizer sees `JOIN_REQUESTED`
3. Accept → B sees `JOIN_ACCEPTED`; tap opens trip
4. Create expense as A → B notified, A not
5. Unread count drops after read
