# Ek-Shathe: 8-Week Learning Handbook

**What we learned, where it lives in the code, and how it helps the product**

| | |
|---|---|
| Product | Ek-Shathe (trip discovery and shared expenses). The mobile app ships as **SafarNama** (renamed from Cholo-Mile on 2026-12-23). |
| Backend repo | `ek-shathe-backend`: Node.js 22, Express 5, PostgreSQL 17, Sequelize 6, Redis 7, BullMQ, Docker |
| Mobile repo | `ek_shathe_mobile`: Flutter, Riverpod 3, GoRouter, Dio + Retrofit, Freezed, fpdart |
| Source material | `docs/superpowers/Week_1…8_Backend_Learning_Summary_Ek_Shathe_Project.docx`, plus the specs and plans in `docs/superpowers/specs` and `docs/superpowers/plans` |
| Written | 2026-12-22, updated 2026-12-23 (invitations, Home and weather, onboarding, rebrand) |

---

## How to read this document

Each week has three parts:

1. **What we learned**: the concept in a few lines.
2. **Where it is used**: the real file paths in the backend or mobile repo.
3. **How it helps**: what would break, or what we would lose, without it.

Paths starting with `backend/` are in `ek-shathe-backend/`. Paths starting with `mobile/` are in `ek_shathe_mobile/`.

Section 12 lists what the roadmap taught that the code does **not** do yet, so the gaps stay visible.

---

## Contents

1. [The product in one page](#1-the-product-in-one-page)
2. [Week 1: Database theory, data modelling and Sequelize](#2-week-1--database-theory-data-modelling-and-sequelize)
3. [Week 2: Transactions, constraints and concurrency](#3-week-2--transactions-constraints-and-concurrency)
4. [Week 3: Node.js, Express architecture and REST](#4-week-3--nodejs-express-architecture-and-rest)
5. [Week 4: Authentication, authorization and API security](#5-week-4--authentication-authorization-and-api-security)
6. [Week 5: Expense ledger, balances and settlement](#6-week-5--expense-ledger-balances-and-settlement)
7. [Week 6: Reliability: caching, rate limiting and background jobs](#7-week-6--reliability-caching-rate-limiting-and-background-jobs)
8. [Week 7: Docker, migrations and operations](#8-week-7--docker-migrations-and-operations)
9. [Week 8: End-to-end integration, documentation and review](#9-week-8--end-to-end-integration-documentation-and-review)
10. [Beyond the roadmap: object storage, email OTP, bookmarks and invitations](#10-beyond-the-roadmap--object-storage-email-otp-bookmarks-and-invitations)
11. [The Flutter client: what we learned on mobile](#11-the-flutter-client--what-we-learned-on-mobile)
12. [Gaps: taught but not yet implemented](#12-gaps--taught-but-not-yet-implemented)
13. [One request, end to end](#13-one-request-end-to-end)
14. [Concept to file index](#14-concept-to-file-index)

---

## 1. The product in one page

A user signs up and verifies their email with a 6-digit code. They create a trip, or discover one and ask to join. The organizer can also search for people and invite them; an invitee accepts or declines from the trip screen. The organizer accepts members up to the trip's capacity, then starts the trip. During the trip, members record expenses: who paid, and who shared. At the end, the organizer generates a settlement. The backend works out who owes whom and creates the fewest practical payment instructions. Each payer marks their payment as paid, the receiver confirms it, and once every payment is confirmed the organizer completes the trip.

### Trip lifecycle

```
OPEN ──(organizer starts, ≥2 members)──► STARTED ──(organizer generates settlement)──► SETTLING ──(all payments CONFIRMED)──► COMPLETED
  │
  └──(organizer cancels)──► CANCELLED
```

| Status | What is allowed |
|---|---|
| `OPEN` | Discover, join requests, accept/reject, start, cancel |
| `STARTED` | Create/edit/delete expenses, view balances, generate settlement |
| `SETTLING` | Ledger is locked; payers mark paid, receivers confirm |
| `COMPLETED` | Read-only history |

### Data model (PostgreSQL)

```
users ─┬─< refresh_tokens
       ├─< otp_codes              (one row per user + purpose)
       ├─< trips (organizer_id)
       ├─< trip_members >─ trips  (UNIQUE trip_id + user_id)
       ├─< join_requests >─ trips
       ├─< trip_bookmarks >─ trips (UNIQUE user_id + trip_id)
       └─< notifications >─ trips

trips ─< expenses ─< expense_participants   (UNIQUE expense_id + user_id)
trips ─< settlement_snapshots ─< settlements ─1 settlement_payments
```

Money is stored in `BIGINT` **poisha** (1 taka = 100 poisha) everywhere.

---

## 2. Week 1: Database theory, data modelling and Sequelize

### 2.1 Relational fundamentals: keys and constraints

**What we learned.** Tables hold one kind of entity. A primary key identifies a row, and a foreign key points at a row in another table. Constraints (`NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT`, `FOREIGN KEY`) are rules the database enforces even if the application has a bug.

**Where it is used.**
- `backend/src/migrations/20260315120000-init-schema.js` creates every core table with primary keys, `allowNull: false`, foreign-key `references`, and `unique` on `users.email` and `refresh_tokens.tokenHash`.
- `backend/src/models/*.model.js` mirrors the same rules in Sequelize.

**How it helps.** A trip cannot point at a user who does not exist, and two accounts cannot share an email. Bad data is rejected at the lowest layer instead of being cleaned up later.

### 2.2 Relationships: one-to-one, one-to-many, many-to-many

**What we learned.** A user organizes many trips (one-to-many, `trips.organizer_id`). Users and trips are many-to-many, so we need an explicit join table that can carry its own fields.

**Where it is used.**
- `backend/src/models/tripMember.model.js` is the explicit join model with `role` (`ORGANIZER` / `MEMBER`), `status` and `joinedAt`.
- `backend/src/models/index.js` registers every association once, with consistent aliases (`organizer`, `members`, `trip`, `user`, `participants`, `payment`, ...).

**How it helps.** Membership is a real record with its own lifecycle. A person can organize one trip and be an ordinary member of another, because the role lives on the membership, not on the user.

### 2.3 Normalization (1NF, 2NF, 3NF)

**What we learned.** Store each fact once. Never put comma-separated IDs in a single column, and keep each attribute in the table it actually depends on.

**Where it is used.**
- The expense total lives once in `expenses.amount`, and each person's share lives in `expense_participants.share_amount`.
- Participants are rows, not a list column.
- Balances are **not stored**; they are derived (see Week 5).

**How it helps.** Editing an expense cannot leave a stale copy of the total somewhere else. There is one source of truth.

### 2.4 Indexes and query planning

**What we learned.** Indexes speed up reads and cost writes and storage. Choose them from real query patterns, a composite index's column order matters, and `EXPLAIN ANALYZE` shows what the planner actually does.

**Where it is used.**
- Composite unique indexes: `trip_members (trip_id, user_id)`, `expense_participants (expense_id, user_id)`, `otp_codes (user_id, purpose)`, `trip_bookmarks (user_id, trip_id)`.
- Notification feed indexes: `notifications (user_id, createdAt)` and `notifications (user_id, read_at)`, which match the "my feed, newest first" and "unread count" queries (`backend/src/models/notification.model.js` and the init migration).

**How it helps.** The notifications tab and unread badge stay fast as the table grows, and the unique indexes double as data-integrity guards.

### 2.5 Sequelize fundamentals, CRUD, querying and associations

**What we learned.** Sequelize is an ORM: models map to tables, `field:` maps camelCase properties to snake_case columns, `include` loads associations through JOINs, and `Op` builds filters.

**Where it is used.**
- `backend/src/config/database.js` holds the single Sequelize instance, with SQL logging only in development.
- `backend/src/modules/trips/trip.service.js`:
  - `Op.iLike` keyword search on origin/destination, with LIKE wildcards escaped by `escapeLike`.
  - `Op.gte` / `Op.lte` date-range filters.
  - `include` with `required: true` for "my trips".
- `backend/src/utils/balance.util.js` loads expenses with `include: participants`.

**How it helps.** Queries are readable, parameterized (no SQL injection), and consistent across modules.

---

## 3. Week 2: Transactions, constraints and concurrency

### 3.1 ACID and managed transactions

**What we learned.** A business action that changes several rows must commit or roll back as one unit. Sequelize *managed* transactions (`sequelize.transaction(async (t) => …)`) commit when the callback resolves and roll back when it throws. Every query inside must receive `{ transaction: t }`.

**Where it is used.**

| Workflow | File | What is atomic |
|---|---|---|
| Create trip | `trip.service.js` → `createTrip` | Trip row **and** organizer's `TripMember` row |
| Accept join request | `trip.service.js` → `acceptJoinRequest` | New member **and** request marked `ACCEPTED` |
| Create expense | `expense.service.js` → `createExpense` | Expense **and** all participant shares |
| Edit expense | `expense.service.js` → `updateExpense` | Delete old shares, insert new, update expense |
| Generate settlement | `settlement.service.js` → `generateSettlement` | Snapshot, every settlement and payment row, trip → `SETTLING` |
| Complete trip | `trip.service.js` → `completeTrip` | Check all payments confirmed, trip → `COMPLETED` |
| Verify OTP | `auth/otp.service.js` → `consumeCode` | Attempt counter, verify user, delete code |

**How it helps.** There is never an expense with missing shares, a trip with no organizer, or a half-generated settlement.

### 3.2 Constraints as the last line of defence

**What we learned.** Application checks can race; database constraints cannot. Use both. A pre-check gives a friendly message, and the constraint guarantees correctness.

**Where it is used.**
- `createJoinRequest` checks for an existing member or pending request first. The `UNIQUE (trip_id, user_id)` constraint still blocks duplicates.
- `backend/src/common/errorHandler.js` turns any Sequelize `UniqueConstraintError` into a clean **409** ("Email already registered" or "Resource already exists").

**How it helps.** Two parallel sign-ups with the same email, or two taps on "Join", cannot create duplicates.

### 3.3 Row-level locking (`SELECT … FOR UPDATE`)

**What we learned.** When two requests compete for a shared resource, such as the last seat on a trip, lock the parent row so they run one after the other.

**Where it is used.**
- `acceptJoinRequest` locks the **Trip** row (`lock: t.LOCK.UPDATE`) and the **JoinRequest** row, then counts members and checks capacity.
- `generateSettlement` and `completeTrip` lock the Trip row, so the status change and settlement creation cannot interleave.
- `consumeCode` locks the OTP row, so parallel guesses cannot share one attempt count.

**How it helps.** The classic "last slot" race is closed. Two approvals for a 5-seat trip that has 4 members result in one success and one **409 Trip is full**.

### 3.4 Isolation levels, deadlocks and keeping transactions short

**What we learned.** PostgreSQL defaults to `READ COMMITTED`. Locks plus constraints are usually enough for our workflows. Keep transactions short, and never call slow external services while holding a lock.

**Where it is used.** Every notification and email enqueue happens **after** the transaction returns, never inside it (see Week 6). Cache invalidation also runs after commit.

**How it helps.** Locks are held for milliseconds, and a slow Redis or SMTP server can never stall a database transaction.

---

## 4. Week 3: Node.js, Express architecture and REST

### 4.1 Event loop and async/await

**What we learned.** Node runs JavaScript on one thread and delegates I/O. `await` pauses only the current function, and `Promise.all` runs independent work concurrently.

**Where it is used.**
- `trip.service.js` → `personalizeDiscover` loads memberships and pending requests in parallel with `Promise.all`.
- `utils/tripAccess.util.js` → `assertActiveMembers` checks all participants in parallel.

**How it helps.** Independent database round trips overlap instead of queueing.

### 4.2 Express app, middleware order and modular routes

**What we learned.** Middleware runs in registration order. The error middleware has four arguments and goes last. Routers keep URLs grouped by feature.

**Where it is used.** `backend/src/app.js`:

```
trust proxy → helmet → cors → express.json(100kb) → /health → /media/*
→ /api rate limiter → /api-docs (Swagger) → feature routers → errorHandler
```

Feature routers live in `backend/src/modules/<feature>/<feature>.routes.js`. Nested routers use `express.Router({ mergeParams: true })` so `/trips/:tripId/expenses` can read `tripId`.

**How it helps.** Security headers and limits apply to everything, and every error leaves through one consistent formatter.

### 4.3 REST design and status codes

**What we learned.** Use resource URLs, the right HTTP verbs, versioning (`/api/v1`), and meaningful status codes.

**Where it is used.** All 36 documented paths are under `/api/v1/...`. The status codes used in practice:

| Code | Example in Ek-Shathe |
|---|---|
| 201 | Trip, expense or settlement created |
| 400 | Joi validation failed; invalid OTP |
| 401 | Missing/expired access token; wrong password |
| 403 | Not the organizer; not a trip member; email not verified (`EMAIL_NOT_VERIFIED`) |
| 404 | Trip, expense or settlement not found |
| 409 | Trip full, not `OPEN`, ledger locked, wrong payment state, duplicate |
| 429 | Rate limit; OTP resend cooldown (`OTP_COOLDOWN`) |
| 503 | Email queue or avatar storage unavailable |

### 4.4 Layered architecture: routes, controllers, services, models

**What we learned.** The controller handles HTTP only, the service holds business rules, and the model handles persistence. A repository layer is optional, so we skipped it to avoid empty abstraction.

**Where it is used.** Every feature folder follows the same shape:

```
backend/src/modules/trips/
├── trip.routes.js       # URL + middleware chain
├── trip.validation.js   # Joi schemas
├── trip.controller.js   # read req, call service, sendSuccess
└── trip.service.js      # rules, transactions, cache, enqueue
```

Shared rule helpers sit in `backend/src/utils/tripAccess.util.js` (`assertActiveMember`, `assertTripStarted`, `assertLedgerUnlocked`, `assertCreatorOrOrganizer`).

**How it helps.** Business rules are reusable, by the worker for example, and readable without Express in the way.

### 4.5 Validation and centralized error handling

**What we learned.** Validate at the boundary, raise typed application errors, and format them in one place without leaking stack traces or SQL.

**Where it is used.**
- `backend/src/common/validate.js` is one middleware that validates `params`, `query` and `body` with Joi (`abortEarly: false`, `stripUnknown: true`). It also works around Express 5's read-only `req.query` with `Object.defineProperty`.
- `backend/src/common/AppError.js` holds `message`, `statusCode` and an optional machine-readable `code`.
- `backend/src/common/errorHandler.js` maps Joi errors to 400, `UniqueConstraintError` to 409, `AppError` to its status, and anything else to a generic 500.
- `backend/src/common/response.js` provides `sendSuccess` and the `{ success: true, data, message? }` envelope.

**How it helps.** The mobile app parses exactly one envelope shape, and the stable `code` values (`EMAIL_NOT_VERIFIED`, `OTP_COOLDOWN`, `INVALID_RESET_TOKEN`) let it branch reliably.

---

## 5. Week 4: Authentication, authorization and API security

### 5.1 Password hashing with bcrypt

**What we learned.** Never store passwords. Store a slow, salted hash, compare with `bcrypt.compare`, and stay within bcrypt's 72-byte limit.

**Where it is used.** `backend/src/utils/password.util.js` (12 salt rounds) is used by `auth.service.js` (`register`, `login`, `resetPassword`).

### 5.2 Registration and login without leaking account state

**What we learned.** Normalize email, return one generic "Invalid email or password", and never return hashes.

**Where it is used.** `auth.service.js`:
- `normalizeEmail` trims and lowercases.
- `toPublicUser` never includes `passwordHash`.
- The email-verified check runs **after** the password check, so a password guesser cannot learn whether an account is verified.

### 5.3 JWT access and refresh tokens with rotation and reuse detection

**What we learned.** A short-lived access token is used for API calls. A longer-lived refresh token is stored **hashed** on the server, rotated on every use, and a reused token revokes the whole family.

**Where it is used.**
- `backend/src/utils/jwt.util.js`:
  - Separate secrets.
  - `HS256` pinned on sign **and** verify.
  - Refresh tokens carry `type: "refresh"` and a random `jti`.
  - `verifyRefreshToken` rejects anything that is not a refresh token.
- `backend/src/utils/tokenHash.util.js` stores a SHA-256 of the refresh token, never the raw token.
- `auth.service.js` → `refresh`:
  - If the stored token is already revoked, **every** active token for that user is revoked (reuse means likely theft).
  - Otherwise the old token is revoked and a new pair is issued.
- `logout` revokes the presented refresh token. `resetPassword` revokes all of the user's tokens.

**How it helps.** A stolen access token expires in 15 minutes, and a stolen refresh token stops working the moment either party uses it twice.

### 5.4 Authentication middleware

**Where it is used.** `backend/src/middlewares/auth.middleware.js` reads `Authorization: Bearer …`, verifies it, checks that `sub` is a positive integer, and sets `req.user = { id }`. Services take the caller's identity only from `req.user.id`, never from the request body.

### 5.5 Authorization: trip roles, ownership and IDOR/BOLA

**What we learned.** Being logged in is not permission. Every resource ID must be checked in context. Roles are per trip, not global.

**Where it is used.**

| Rule | Enforced in |
|---|---|
| Only the organizer can accept/reject, start, cancel, generate settlement, complete | `assertOrganizer` in `trip.service.js`; check in `generateSettlement` |
| Only active members can view or add expenses, balances, settlement | `assertActiveMember` in `tripAccess.util.js` |
| Only the expense creator or organizer can edit/delete | `assertCreatorOrOrganizer` |
| Only the assigned payer marks paid; only the receiver confirms | `markPaid` / `confirmPayment` in `settlement.service.js` |
| Expense / settlement IDs are always queried **within** the trip | `Expense.findOne({ where: { id, tripId } })`, `Settlement.findOne({ where: { id, tripId } })` |
| Avatar object keys must start with `avatars/<userId>/` | `assertObjectKeyOwnedByUser` in `profile.service.js` |

**How it helps.** Changing `tripId` or `expenseId` in a URL does not expose another group's money.

### 5.6 Rate limiting, Helmet, CORS and body limits

**Where it is used.**
- `backend/src/middlewares/rateLimit.middleware.js`:
  - `generalLimiter`: 100 requests per 15 minutes on `/api`.
  - `authLimiter`: login, register, refresh, reset.
  - `otpLimiter`: 15 per 15 minutes on verify and resend.
- `app.js` adds:
  - `helmet()`
  - an explicit `CORS_ORIGINS` allow-list (empty means no browser origins)
  - `express.json({ limit: "100kb" })`
  - `trust proxy = 1`, so limits see the real client IP behind ngrok or a proxy
- `otp.service.js` adds a per-code attempt limit and a per-user resend cooldown on top.

**How it helps.** Brute-forcing passwords or 6-digit codes is impractical, and oversized payloads are refused early.

---

## 6. Week 5: Expense ledger, balances and settlement

### 6.1 Money in integer poisha with BigInt

**What we learned.** Never use floating point for money. Store integer minor units (`BIGINT`), calculate with `BigInt`, and send amounts as **strings** in JSON so no precision is lost.

**Where it is used.**
- `backend/src/utils/money.util.js`: `assertPositiveIntegerAmount`, `equalSplitShares`, `toAmountString`.
- `expense.validation.js` accepts an amount as a positive integer or a digit string (`^[1-9]\d*$`).
- `mobile/lib/features/expenses/presentation/money_format.dart`:
  - `bdtToPoisha("123.45")` gives `"12345"`.
  - `poishaToBdtDisplay("1250000")` gives `৳12,500.00`, all with Dart `BigInt`.

**How it helps.** ৳100 split three ways is exactly 3,334 + 3,333 + 3,333 poisha, never 33.333…

### 6.2 Expense types and deterministic splitting

**What we learned.** Only the selected participants share an expense. Remainder poisha are handed out deterministically, so a recalculation always gives the same answer.

**Where it is used.** `expense.service.js` → `buildParticipantRows`:
- `PERSONAL`: the payer owes the full amount (one participant row).
- `SHARED`: `equalSplitShares` de-duplicates and sorts user IDs ascending, then gives the remainder one poisha at a time to the lowest IDs.

The payer and every participant must be **active members** (`assertActiveMember(s)`).

### 6.3 Balances derived from the ledger (never stored)

**What we learned.** `net = totalPaid − totalShare`. The sum of all nets must be zero. Positive means the member should receive money; negative means they owe.

**Where it is used.** `backend/src/utils/balance.util.js` → `computeTripBalances` walks every `ACTIVE` expense with its participants and returns `totalPaid`, `totalOwed` and `net` per member as strings. It is exposed at `GET /trips/:tripId/balances` and frozen into the settlement snapshot.

**How it helps.** Editing or deleting an expense can never leave balances out of sync, because there are no stored balances to drift.

### 6.4 Greedy debt simplification

**What we learned.** Split members into debtors and creditors and repeatedly settle `min(debt, credit)`. This is efficient and correct, though not always the global minimum number of transfers.

**Where it is used.** `settlement.service.js` → `buildTransfers` sorts both lists by size, largest first, before matching, which usually reduces the number of transfers.

### 6.5 Settlement snapshot, payment lifecycle and ledger lock

**What we learned.** Generating a settlement is not the same as paying it. Track the payer's claim and the receiver's confirmation separately, and freeze the ledger once settlement starts.

**Where it is used.**
- `SettlementSnapshot` (`balances_json`, `generated_by`, `status`) is an immutable record of the balances at that moment.
- `Settlement` is one debtor-to-creditor instruction. `SettlementPayment` tracks its state: `PENDING → MARKED_PAID` (payer) `→ CONFIRMED` (receiver).
- `assertLedgerUnlocked` makes expense create, edit and delete return **409** once an active snapshot exists.
- `completeTrip` refuses unless **every** payment is `CONFIRMED`.

**How it helps.** Nobody can add a "forgotten" expense after the numbers are agreed, and the trip only closes when the money has actually changed hands.

---

## 7. Week 6: Reliability: caching, rate limiting and background jobs

### 7.1 Cache-aside with Redis (PostgreSQL stays authoritative)

**What we learned.** Read from the cache first. On a miss, read the database and fill the cache with a TTL. Invalidate after successful writes. If Redis is down, fall back to the database.

**Where it is used.**
- `backend/src/config/redis.js`: `connectRedis` logs and continues if Redis is unavailable; `isRedisReady()` gates every cache call.
- `backend/src/utils/cache.util.js`: `cacheGet`, `cacheSet`, `cacheDel`, and `invalidateTripCaches`. Keys are `trip:<id>` (300 s TTL) and `trips:discover:open` (60 s TTL).
- `trip.service.js` → `getTripById` and `discover`. Only the **unfiltered** discover list is cached, and per-user personalization is applied **after** the cache read, so one user's view is never served to another.
- Invalidation runs after commit in `createTrip`, `acceptJoinRequest`, `updateTripStatus`, `generateSettlement` and `completeTrip`.

**What is deliberately not cached:** balances, settlements and payment status. Financial data is always read live.

### 7.2 Background jobs with BullMQ

**What we learned.** Do slow work outside the request. Producers add jobs, and a separate worker process consumes them with retries, exponential backoff and idempotent handlers.

**Where it is used.**

| Piece | File |
|---|---|
| Queues | `backend/src/queues/notification.queue.js`, `backend/src/queues/email.queue.js` (3 attempts, exponential backoff) |
| Fail-fast producer | `backend/src/queues/redisConnection.js`: the API uses `enableOfflineQueue: false`, `maxRetriesPerRequest: 1` and a 2 s connect timeout; the worker uses `maxRetriesPerRequest: null` |
| Enqueue timeout | `backend/src/queues/addJobWithTimeout.js` gives up after 1.5 s |
| Soft-fail enqueue | `backend/src/queues/enqueueNotification.js` never throws, so the domain write already succeeded |
| Worker entry | `backend/src/workers/index.js` (`npm run worker`) |
| Notification worker | `backend/src/workers/notification.worker.js` resolves recipients (excluding the actor) and bulk-inserts `notifications` rows |
| Email worker | `backend/src/workers/email.worker.js` sends OTP emails through Nodemailer, HTML-escapes content, and never logs job data, which contains the code |

Notification events: `JOIN_REQUESTED`, `JOIN_ACCEPTED`, `JOIN_REJECTED`, `TRIP_STARTED`, `TRIP_SETTLING`, `TRIP_COMPLETED`, `EXPENSE_CREATED`, `PAYMENT_MARKED_PAID`, `PAYMENT_CONFIRMED`, `TRIP_STARTING_SOON`.

### 7.3 Scheduled jobs

**What we learned.** `node-cron` triggers code on a schedule, but every instance runs it. A Redis-backed repeatable job runs once, however many instances exist.

**Where it is used.** `scheduleStartingSoonCron` registers a BullMQ **repeatable** job (`0 9 * * *`, fixed `jobId`) that notifies members of `OPEN` trips starting within 24 hours. We chose this over `node-cron` for exactly the multi-instance reason above.

**How it helps.** A Redis outage never breaks an API request (it returns in under 2 s and the write is kept), and a temporary worker failure is retried.

### 7.4 In-app notifications API

**Where it is used.** `backend/src/modules/notifications/`: list (paginated), unread count, mark one read, mark all read, all scoped to `req.user.id`.

---

## 8. Week 7: Docker, migrations and operations

### 8.1 Centralized, validated configuration

**What we learned.** Load environment variables in one place, fail fast if required ones are missing, and never commit secrets.

**Where it is used.**
- `backend/src/config/env.js` throws at startup if any `DB_*` or `JWT_*` variable is missing. It exposes typed groups (`db`, `jwt`, `mail`, `otp`, `s3`, ...).
- `.env.example` documents every variable with safe placeholders.
- `.gitignore` and `.dockerignore` exclude `.env` and `.env.*`.

### 8.2 Docker and Docker Compose

**What we learned.** An image is a template and a container is a running instance. Compose runs a multi-service stack with health checks and `depends_on: condition: service_healthy`. Containers talk to each other by service name, not `localhost`.

**Where it is used.**
- `backend/Dockerfile`: `node:22-alpine` and `npm ci --omit=dev`.
- `backend/compose.yaml` runs six services:

| Service | Role |
|---|---|
| `api` | Express API on `:5050`; overrides `DB_HOST=postgres`, `REDIS_URL=redis://redis:6379`, `S3_ENDPOINT=http://s3:9000` |
| `worker` | Same image, `node src/workers/index.js` |
| `postgres` | `postgres:17-alpine`, host port `5433`, named volume, `pg_isready` health check |
| `redis` | `redis:7-alpine`, `redis-cli ping` health check |
| `s3` | Local S3 stand-in (`s3rver`) on `:9000`, persistent volume |
| `mailpit` | Fake SMTP inbox: SMTP `:1025`, web UI `:8025` |

- Compose uses required-variable interpolation (`${DB_USER:?DB_USER is required}`), as the Week 7 notes recommend.
- `server.js` listens on `0.0.0.0`, so traffic reaches it inside a container.

### 8.3 Migrations instead of `sync()`

**What we learned.** A model describes the code's view, while a migration changes the real database. Never use `sync({ alter/force })` on real data.

**Where it is used.**
- `backend/.sequelizerc` and `backend/src/config/sequelize-cli.js`.
- `backend/src/migrations/`: init schema, avatar key, drop expense adjustments, email verification, generalize OTP codes, trip bookmarks.
- npm scripts: `migrate`, `migrate:status`, `migrate:undo`, `migrate:generate`.
- The server only calls `sequelize.authenticate()`; it never runs `sync()`.

**How it helps.** Every environment reaches the same schema through reviewed, versioned steps, recorded in `SequelizeMeta`.

### 8.4 Health check

**Where it is used.** `GET /health` returns `{ success: true, data: { status: "ok" } }`. This is a liveness check; see section 12 for readiness.

---

## 9. Week 8: End-to-end integration, documentation and review

### 9.1 Consistent API contract

**Where it is used.**

| Side | Shape |
|---|---|
| Backend success | `{ success: true, data, message? }` |
| Backend error | `{ success: false, message, errors: [], code? }` |
| Mobile | `mobile/lib/core/network/api/api_envelope.dart` mirrors both; `api_response_utils.dart` turns `success:false` plus `code` into typed failures |

### 9.2 OpenAPI / Swagger

**Where it is used.**
- `backend/src/docs/openapi.yaml`: a hand-written OpenAPI 3 spec, about 2,000 lines covering 36 paths, with `bearerAuth`.
- `backend/src/config/swagger.js` serves it at **`/api-docs`** through `swagger-ui-express`.
- Amounts are documented as strings, matching the BIGINT-as-string rule.

### 9.3 Postman

**Where it is used.** `backend/postman/Ek-Shathe-API.postman_collection.json` (42 requests, grouped by feature) and `Ek-Shathe.local.postman_environment.json` (token and ID variables).

### 9.4 Full workflow and review

The full journey (register, verify, create trip, join, accept, start, expenses, balances, settle, mark paid, confirm, complete) is implemented across `auth`, `trips`, `expenses` and `settlements`, and can be driven from both Postman and the app.

---

## 10. Beyond the roadmap: object storage, email OTP, bookmarks and invitations

These came from our own specs (`docs/superpowers/specs/2026-12-14-user-profiles-avatars-design.md`, `docs/superpowers/specs/2026-12-17-s3-cdn-learning-notes.md`) after the 8 weeks.

### 10.1 S3 object storage and a CDN-style public URL (profile avatars)

**What we learned.** Do not stream big files through your database. Store the object in S3, store only its **key** in PostgreSQL, and serve it from a CDN URL. Presigned URLs let the client upload directly.

**Where it is used.**
- `backend/src/config/s3.js`:
  - Two S3 clients: an internal one for server operations, and a public one for URLs the phone must reach.
  - `buildAvatarUrl(key)` returns `CDN_BASE_URL/key`.
  - A small middleware rewrites the Host header for `s3rver` inside Compose.
- `backend/src/modules/profiles/profile.service.js` runs a three-step flow:
  1. `POST /profiles/me/avatar/upload-url` returns `{ uploadUrl, objectKey }`. The key is `avatars/<userId>/<uuid>.<ext>`, and only JPEG, PNG and WebP are allowed.
  2. The client `PUT`s the bytes. Either they go straight to S3 (presigned), or, for phones behind ngrok, to `PUT /profiles/me/avatar/upload`, which is authorized by an **HMAC signature with an expiry**, compared with `timingSafeEqual`. The limit is 5 MB.
  3. `POST /profiles/me/avatar/confirm` runs `HeadObject` to prove the file exists, then saves `users.avatar_key`.
- `GET /media/*path` streams objects for local development, standing in for CloudFront.
- `scripts/local-s3.js` runs the local `s3rver`. `docker-compose.minio.yml` is an alternative MinIO setup.
- `mobile/lib/features/profiles/` picks an image (`image_picker`, max 1024 px, quality 85) and performs the three steps.

**How it helps.** Moving to real AWS S3 plus CloudFront means changing environment variables only. `avatarUrl` is computed, so a CDN change does not touch the database.

### 10.2 Email OTP: signup verification and password reset

**What we learned.** Store only a keyed hash of the code. Use constant-time comparison, attempt limits, expiry, a resend cooldown, and responses that do not reveal whether an account exists.

**Where it is used.** `backend/src/modules/auth/otp.service.js`:
- Codes come from `crypto.randomInt`.
- The stored value is HMAC-SHA256 of `userId:purpose:code`, so a hash cannot be replayed for another user or purpose.
- `timingSafeEqual` compares codes.
- Settings: 10-minute TTL, 5 attempts, 60-second cooldown.
- Each failed attempt is **committed**, not rolled back, so it counts.
- Resend and forgot-password for unknown emails return the same quiet success.

`backend/src/utils/passwordResetToken.util.js` handles the reset token:
- A verified reset code is exchanged for a short-lived **reset token**.
- The token is signed with a key **derived** from the OTP secret and has `audience: "password-reset"`, so it can never pass as an access token.
- It carries a fingerprint of the current password hash, which makes it single-use.
- A successful reset revokes every refresh token.

Email delivery goes through the BullMQ email queue and Nodemailer. Locally, Mailpit catches every message at `http://localhost:8025`.

### 10.3 Trip bookmarks

**Where it is used.** `backend/src/modules/bookmarks/` provides idempotent `PUT` and `DELETE /trips/:tripId/bookmark` (`findOrCreate` plus a unique index) and `GET /trips/bookmarks`. The router is mounted **before** the trip router so `/bookmarks` is not read as a `:tripId`. The mobile app migrates old device-only bookmarks to the API once (`StorageKeys.bookmarkedTripsPrefix`).

### 10.4 Personalized discovery and search

**Where it is used.** `trip.service.js` → `discover` / `personalizeDiscover`:
- Hides trips you organize or have joined.
- Tags trips where your request is `PENDING`.
- Hides full trips.
- Supports a keyword search (`q`) and a date range (`from` / `to`, `YYYY-MM-DD`).

On mobile, `TripSearchField` debounces input by 400 ms.

### 10.5 Trip invitations: a second way in, kept consistent with the first

**What we learned.** When two flows lead to the same result (a join request and an invitation both make someone a member), each must close the other, or stale rows pile up and the UI lies. Uniqueness that only applies to *some* rows needs a **partial** unique index. Search over other users' data must leak as little as possible.

**Where it is used.**
- `backend/src/migrations/20261222120000-create-trip-invitations.js`:
  - `trip_invitations` keeps history (`PENDING` → `ACCEPTED` / `DECLINED` / `CANCELLED`, `decided_at`).
  - Partial unique index on (`trip_id`, `invited_user_id`) **WHERE `status = 'PENDING'`**: at most one open invitation per person, while old rows stay. A lost race surfaces as `SequelizeUniqueConstraintError` and is mapped to 409 (Week 2: the constraint is the last line of defence).
  - Index (`invited_user_id`, `status`) for "invitations waiting for me" lookups.
- `backend/src/modules/invitations/invitation.service.js`:
  - `searchInvitableUsers`: organizer only; `iLike` on name or email with `%` and `_` escaped (`escapeLike`); max 20 results; skips active members **and people with a pending join request**; emails masked (`j***@gmail.com`); flags people already invited.
  - `createInvitation`: rejects self, non-`OPEN` trips, full trips, members, pending requesters and duplicate invitations with 409.
  - `acceptInvitation`: the Week 2 pattern again: transaction, **lock the Trip row**, lock the invitation, re-check status and capacity, create the `TripMember`, mark the invitation `ACCEPTED`, and close any pending join request for that user.
  - Authorization (Week 4, IDOR): the invitee's row is looked up by `id` **and** `invitedUserId = req.user.id`, so nobody can answer someone else's invitation.
- `backend/src/modules/trips/trip.service.js → acceptJoinRequest` marks a pending invitation for the same user `ACCEPTED` in the same transaction. Before this fix, a member could stay on the organizer's "Invited" list forever.
- Routes are mounted **before** the trip router (`app.js`) and declare `/invitations/me` before `/invitations/:invitationId`, so `me` is never parsed as an id (same lesson as bookmarks in 10.3).
- Notifications (`workers/notification.worker.js`): `INVITATION_RECEIVED` and `INVITATION_CANCELLED` go to the invitee (`meta.targetUserId`); `INVITATION_ACCEPTED` and `INVITATION_DECLINED` go to the organizer. The type column is a plain string, so new types need no migration.

**How it helps.** Organizers can fill seats with people they know instead of waiting for requests, without breaking the capacity guarantee or exposing other users' emails.

### 10.6 Operations lesson: containers run the image, not your folder

**What happened.** After adding `INVITATION_CANCELLED`, withdrawn invitations still produced no notification. The code was correct: the `api` and `worker` containers had been restarted but **not rebuilt**, and `compose.yaml` has no bind mount, so they ran the old code (checked with `docker exec ek-shathe-worker grep -c INVITATION_CANCELLED …` → 0).

**Rule.** After any backend change, run `docker compose up -d --build api worker`. A plain `restart` or `up -d` reuses the old image. Rebuild the worker too, even if you only touched a service, because it imports the same source tree. (Week 7: an image is an immutable snapshot.)

---

## 11. The Flutter client: what we learned on mobile

The mobile app applies the same ideas on the client side: layers, typed errors, exact money and secure tokens.

### 11.1 Clean Architecture per feature

```
mobile/lib/features/<feature>/
├── data/
│   ├── models/          # Freezed + json_serializable DTOs (wire shapes)
│   └── repositories/    # *_repository_impl.dart, calls Retrofit API through guardApi()
├── domain/
│   ├── entities/        # app-level types
│   ├── repositories/    # abstract contracts
│   └── usecases/        # (auth) one action per class
└── presentation/
    ├── riverpod/        # providers and controllers (code-generated)
    ├── widgets/
    └── *_page.dart
```

Features: `auth`, `onboarding`, `home`, `weather`, `trips`, `expenses`, `settlements`, `notifications`, `profiles`, `splash`.

**How it helps.** Same idea as the backend's controller/service split: UI never talks to Dio directly, and repositories can be faked in tests (`mocktail`).

### 11.2 Typed networking: Dio, Retrofit and an envelope-aware guard

- `mobile/lib/core/network/dio_client.dart` sets 15 s timeouts and JSON headers, adds the auth interceptor, and adds a pretty logger in dev only.
- `mobile/lib/core/network/api/*_api.dart` holds Retrofit interfaces, one per backend module. Paths are collected in `api_endpoints.dart`.
- `mobile/lib/core/network/network_guard.dart`: `guardApi()` wraps each call and converts both `DioException` and `success:false` envelopes into a `Failure`.

### 11.3 Errors as values: fpdart `Either` plus a sealed `Failure`

- `mobile/lib/core/error/failures.dart` is a `sealed class Failure` with exhaustive `toMessage(context)` mapping to localized text. Subtypes include `NoConnectionFailure`, `TimeoutFailure`, `UnauthorizedFailure`, `RateLimitFailure`, `ApiFailure(errorCode)` and `EmailNotVerifiedFailure`.
- `mobile/lib/core/error/dio_failure_mapper.dart` maps 400/422 to validation, 401/403 to unauthorized, 404, 429 and 5xx.
- Repositories return `Future<Either<Failure, T>>`, so the UI must handle both outcomes.

This is the mobile mirror of the backend's `AppError` plus `errorHandler`.

### 11.4 Secure token storage and silent refresh (mirrors Week 4)

- `mobile/lib/core/storage/secure_storage_service.dart` uses `flutter_secure_storage` (Keychain / Keystore), never plain preferences, as the Week 4 notes required.
- `mobile/lib/core/network/auth_interceptor.dart`:
  - Attaches `Authorization: Bearer` and `Accept-Language`.
  - On **401**, refreshes the token **once**: concurrent 401s share a single `_refreshFuture`, so the rotated refresh token is not used twice and does not trigger the backend's reuse detection.
  - Retries the original request with a flag that prevents loops.
  - If the refresh fails, clears tokens and raises a session-expired signal.
- `mobile/lib/core/session/session_expired.dart` is a Riverpod notifier that the router listens to, sending the user back to login.

### 11.5 State management with Riverpod (code-generated)

- Providers are annotated with `@riverpod` / `@Riverpod(keepAlive: true)`, and `build_runner` generates the code.
- After a mutation, controllers `ref.invalidate(...)` the affected providers. For example, confirming a payment invalidates `tripSettlementProvider` and `tripBalancesProvider`. This is the client-side version of cache invalidation.
- Notification providers are `keepAlive` so "mark all read" can finish its API call and then clear the Unread tab.
- **Lesson: `keepAlive` data must be keyed to the user.** A new login used to show the previous account's notification count and list, because the keepAlive providers never rebuilt. Now they `ref.watch(currentUserProvider).value?.id` and return empty while signed out, and the session-expired path also invalidates `currentUserProvider` (`features/notifications/presentation/riverpod/notification_providers.dart`, `features/auth/presentation/riverpod/auth_providers.dart`). Any cache that outlives a screen has to be scoped to whoever it belongs to, which is the client-side version of IDOR thinking.
- One API call, two views: `homeTripsProvider` (unfiltered `/trips/mine`, filtered on the client to open trips the user organizes, max two) and `myTripsProvider` (with the search query). Mutations invalidate both.
- `bootstrap.dart` overrides providers at startup (flavor config, auth repository builder, session-expired signal, crash reporter, analytics) inside a `ProviderScope`.

### 11.6 Navigation with GoRouter and an auth redirect

- `mobile/lib/core/router/app_router.dart` uses a single `authRedirect` driven by the splash state and `isAuthenticatedProvider`. A `refreshListenable` re-runs the redirect when the session changes.
- `app_routes.dart`: `publicPaths` (login, register, verify-email, forgot/reset password); everything else needs a session.
- The password-reset token travels in GoRouter `extra`, **never in the URL**.
- The signed-in shell has a bottom nav: **Home, Discover, Alerts, Profile**. My trips is a pushed screen (`/my-trips`) opened from Home's *See all*.
- First run: the splash sends signed-out users to `/onboarding` until the `onboarding_seen` flag is stored in secure storage; signed-in users go to Home. The decision lives in the same pure `authRedirect` function, so it is unit-tested (`test/features/onboarding/onboarding_redirect_test.dart`).

### 11.7 Flavors and build-time configuration (mirrors Week 7)

- `mobile/lib/core/config/flavor.dart` defines `dev`, `staging` and `prod`, each with its own base URL, CDN URL, app name and logging setting.
- `--dart-define=BASE_URL=…`, `CLOUD_FRONT_URL`, `APP_NAME` and `DIO_LOGGING` override the defaults without code changes. This is the client-side version of `.env`.
- Entry points: `lib/main_dev.dart`, `main_staging.dart`, `main_prod.dart`.

### 11.8 Exact money on the client

`money_format.dart` parses user input like `"123.45"` into a poisha string and formats poisha strings as `৳12,500.00` using Dart `BigInt`. No `double` touches money.

### 11.9 Resilience and UX

- `connectivity_plus` drives a global `ConnectivityBanner`.
- Shimmer loading, empty and error states, and pull-to-refresh.
- `bootstrap.dart` routes all uncaught errors (`FlutterError.onError`, `PlatformDispatcher.onError`, `runZonedGuarded`) to a crash-reporter interface. It is a no-op today and ready for Sentry or Crashlytics.

### 11.10 Localization, theming and code quality

- `flutter gen-l10n` with `lib/l10n/app_en.arb` and `app_es.arb`; every failure message is localized.
- Material 3 theme in `core/theme/`, `flutter_screenutil` for responsive sizing, and branded native splash and launcher icons.
- `very_good_analysis` lint rules.
- Widget and provider tests in `mobile/test/` cover OTP input, email verification, password-reset routes, bookmarks, trip search, onboarding redirects, the Home greeting and open-trip filter, every invitation view (organizer, member, invitee, full trip, confirm dialogs), the invite sheet, and the weather card for every condition × day/night × light/dark (85 tests).

### 11.11 Calling third-party APIs from the app (weather)

**What we learned.** Not every HTTP call should carry the user's identity. Ask for the least permission that does the job, and treat external services as unreliable.

**Where it is used.** `mobile/lib/features/weather/`:
- `weather_providers.dart` builds a **separate plain Dio** (`weatherDioProvider`) with no `AuthInterceptor`, so the JWT never leaves our own backend.
- `weather_repository.dart`: `geolocator` with **coarse** location only (`ACCESS_COARSE_LOCATION`, iOS `NSLocationWhenInUseUsageDescription`); last known position first, else a low-accuracy fix with an 8 s limit → BigDataCloud reverse geocoding (keyless) for the place name → Open-Meteo forecast (keyless, `timezone=auto`). Any failure becomes `WeatherUnavailable`, and the card shows Retry.
- `domain/weather_snapshot.dart` maps WMO weather codes to a small `WeatherCondition` enum, so the UI never deals with raw codes.
- `currentWeatherProvider(languageCode)` is `keepAlive`, so switching tabs does not re-fetch.

### 11.12 Custom painting, animation and accessibility (weather moods)

**What we learned.** A `CustomPainter` driven by one `AnimationController` can give each state its own feel cheaply, as long as the painting is deterministic and respects the user's motion settings.

**Where it is used.** `mobile/lib/features/weather/presentation/widgets/weather_mood.dart` and `weather_card.dart`:
- `WeatherMood.of(snapshot, darkTheme:)` picks a palette and an effect: sunny glow, twinkling stars (clear night), drifting clouds, slanted rain, rain + lightning flash (storm), swaying snow, mist bands. Night, storms and the dark theme always use a dark card.
- `SkyDecorPainter` uses a **seeded pseudo-random** function, so stars and drops sit in the same places every frame; only `t` (0 → 1, 6 s loop) moves them.
- `RepaintBoundary` keeps the animated layer from repainting the text above it; `IgnorePointer` keeps it out of hit-testing.
- `MediaQuery.disableAnimationsOf(context)` (Reduce Motion) stops the loop and shows a still scene; the loading pulse does the same.
- `Semantics(label: summary + tip, excludeSemantics: true)` gives screen readers one sentence instead of a dozen fragments.
- `test/features/weather/weather_card_test.dart` renders all 32 combinations, pumping fixed frames (never `pumpAndSettle` on an endless animation).

### 11.13 Building UI that fits the design system

**What we learned.** New screens should reuse the shared pieces before inventing new ones, and feedback from real screenshots beats guessing.

**Where it is used.**
- `core/widgets/app_button.dart` gained `compact: true` (40 px, smaller label) instead of one-off button styles; it is used for invitation Accept / Decline and settlement Mark as paid / Confirm received.
- Invitation UI (`features/trips/presentation/widgets/invitation_widgets.dart`, `invite_users_sheet.dart`) is built from `GroupCard`, `DetailPill`, `DetailBanner`, `TintedIcon` and `MemberAvatar`. A first version used a large navy hero card. The review showed it repeated trip details already on the page, so it became a plain white card ("*Name* invited you" + two buttons) like the sections around it.
- Destructive or one-way actions (decline, withdraw, cancel trip) go through the same confirm dialog: tinted icon, title, body, filled confirm, outlined Cancel.
- Feedback is specific: each action shows its own toast ("You're in!", "Invitation withdrawn"), read from the controller's marker only if this action set it (`identical(before, after)` check), so a settlement action never shows an invitation message.

### 11.14 Onboarding and rebranding

- `features/onboarding/`: a `PageView` of three slides plus a welcome screen; remote photos (Pexels) are precached and fade in, with a tinted fallback on error; the Next button shows progress as a ring; Skip jumps to the welcome screen. Seen once, then the flag is stored.
- **Rebrand to SafarNama** touched every place a user sees the name: Android `android:label`, iOS `CFBundleDisplayName` / `CFBundleName` and permission texts, macOS `PRODUCT_NAME`, web `index.html` + `manifest.json`, flavor names (`core/config/flavor.dart`), `appTitle` and in-app sentences in both ARB files, README and tests. The bundle ID and Dart package name were **not** changed, so installs update in place.
- The new logo (`assets/branding/safarnama_full_logo_transparent.png`) was generated from the old artwork: symbol and tagline pixels kept, only the wordmark band redrawn ("Safar" navy, "Nama" orange, Roboto Bold, same width and baseline). Launcher icon and splash use the symbol only, so they did not change.

---

## 12. Gaps: taught but not yet implemented

An honest list from comparing the weekly summaries with the code on 2026-12-22. None of these is a bug in the happy path. They are the next items on the production-readiness checklist.

| Roadmap topic (week) | Current state | Suggested next step |
|---|---|---|
| Structured logging with Winston + Morgan (W7) | `console.log` / `console.error` only | Add `config/logger.js` (Winston JSON) and Morgan → `logger.http` |
| Error tracking with Sentry (W7) | Not installed (backend); no-op reporter (mobile) | Add `@sentry/node`; wire the mobile `CrashReporter` |
| Readiness probe `/ready` (W7) | Only `/health` (liveness) | Add `/ready` that checks `sequelize.authenticate()` |
| Graceful shutdown (W7) | No SIGTERM/SIGINT handling | Close the HTTP server, Sequelize, Redis and workers on signal |
| Non-root Docker user (W7) | Runs as root | Add `USER node`, `COPY --chown=node:node`, `npm cache clean` |
| Pagination on discover / my trips (W3, W8) | Returns the full list | Add `page` / `limit` with `findAndCountAll` |
| N+1 member counts (W8) | `countActiveMembers` runs per trip in a loop | One grouped `COUNT … GROUP BY trip_id` query |
| Shared rate-limit store (W4, W6) | In-memory, per process | Use a Redis store for `express-rate-limit` when scaling out |
| Transactional outbox (W6) | Enqueue after commit; a lost enqueue is logged and dropped | Outbox table written in the same transaction, published by the worker |
| Financial history retention (W1, W2) | FKs use `ON DELETE CASCADE`; expense delete is a hard delete | Prefer `RESTRICT` on financial tables; soft-delete expenses (the `status` column exists) |
| Expense edit history (W2) | Edits overwrite | `expense_revisions` table written in the same transaction |
| Automated backend tests (W8) | None (`npm test` is a placeholder); Postman only | Add integration tests for capacity races, settlement and auth |
| Backups and restore drill (W7) | Not scripted | `pg_dump` script plus a documented restore test |
| Push notifications | `firebase_messaging` declared on mobile but not wired | Connect FCM tokens to the notification worker |
| "My invitations" inbox | An invitee finds an invitation only via its notification or by opening the trip | `GET /invitations/mine` (the `(invited_user_id, status)` index already exists) and a Home section |
| Stale invitations on non-open trips | Pending invitations stay `PENDING` when a trip starts or is cancelled (accept is still blocked) | Cancel them in `updateTripStatus`, with an `INVITATION_CANCELLED` notification |
| Dev hot reload in Docker | Images bake in the source; every change needs `--build` | A dev Compose override with a bind mount and `nodemon` |

---

## 13. One request, end to end

**"Accept a join request for the last seat"** touches nearly every week:

| Step | What happens | Week |
|---|---|---|
| 1 | The app's `AuthInterceptor` attaches the Bearer token from secure storage | 4, mobile |
| 2 | `helmet`, CORS, JSON limit and `generalLimiter` run | 4, 6 |
| 3 | `authenticate` verifies the JWT and sets `req.user.id` | 4 |
| 4 | `validate({ params: requestIdParams })` checks the IDs with Joi | 3 |
| 5 | The controller calls `tripService.acceptJoinRequest` | 3 |
| 6 | A managed transaction starts and **locks the Trip row** | 2 |
| 7 | `assertOrganizer` is checked (resource-level authorization) | 4 |
| 8 | The JoinRequest row is locked; it must be `PENDING`, and the trip must be `OPEN` | 2, 5 |
| 9 | Active members are counted against capacity; if full, **409** | 2 |
| 10 | `TripMember` is created (`UNIQUE (trip_id, user_id)` as the backstop) and the request is updated | 1, 2 |
| 11 | Commit | 2 |
| 12 | `invalidateTripCaches` deletes `trip:<id>` and the discover list | 6 |
| 13 | `enqueueNotification(JOIN_ACCEPTED)` runs: 1.5 s timeout, soft-fail | 6 |
| 14 | `sendSuccess` returns `{ success: true, data }` | 3, 8 |
| 15 | The worker inserts a `notifications` row for the new member | 6 |
| 16 | The app invalidates its providers; the new member sees the alert badge | mobile |

---

## 14. Concept to file index

| Concept | Backend | Mobile |
|---|---|---|
| DB connection | `src/config/database.js` | n/a |
| Models and associations | `src/models/index.js` | `features/*/data/models/` |
| Migrations | `src/migrations/`, `.sequelizerc` | n/a |
| Transactions + row locks | `modules/trips/trip.service.js`, `modules/settlements/settlement.service.js`, `modules/auth/otp.service.js` | n/a |
| Validation | `src/common/validate.js`, `modules/*/…validation.js` | form validators in `presentation/` |
| Error model | `src/common/AppError.js`, `src/common/errorHandler.js` | `core/error/failures.dart`, `dio_failure_mapper.dart` |
| Response envelope | `src/common/response.js` | `core/network/api/api_envelope.dart` |
| JWT + refresh rotation | `src/utils/jwt.util.js`, `modules/auth/auth.service.js` | `core/network/auth_interceptor.dart` |
| Secure secrets / tokens | `src/config/env.js`, `.env.example` | `core/storage/secure_storage_service.dart` |
| Authorization helpers | `src/utils/tripAccess.util.js` | router `authRedirect` |
| Rate limiting / Helmet / CORS | `src/middlewares/rateLimit.middleware.js`, `src/app.js` | n/a |
| Money | `src/utils/money.util.js` | `features/expenses/presentation/money_format.dart` |
| Balances | `src/utils/balance.util.js` | `features/settlements/presentation/balances_settlement_page.dart` |
| Settlement algorithm | `settlement.service.js` → `buildTransfers` | n/a |
| Caching | `src/config/redis.js`, `src/utils/cache.util.js` | Riverpod `ref.invalidate` |
| Queues and workers | `src/queues/`, `src/workers/` | `features/notifications/` |
| Object storage | `src/config/s3.js`, `modules/profiles/profile.service.js` | `features/profiles/` |
| Email OTP | `modules/auth/otp.service.js`, `workers/email.worker.js` | `features/auth/presentation/verify_email_page.dart`, `widgets/otp_code_field.dart` |
| API docs | `src/docs/openapi.yaml` → `/api-docs` | `lib/features/*/*.md` |
| Containers | `Dockerfile`, `compose.yaml` | n/a |
| Environments | `.env` / `env.js` | `core/config/flavor.dart` + `--dart-define` |
| Invitations | `modules/invitations/`, `migrations/20261222120000-create-trip-invitations.js` | `features/trips/presentation/widgets/invitation_widgets.dart`, `invite_users_sheet.dart`, `trip_detail_page.dart` |
| Partial unique index | `create-trip-invitations` migration | n/a |
| Notification types / recipients | `workers/notification.worker.js` | `features/notifications/presentation/notifications_page.dart` (icon per type) |
| Per-user cached state | n/a | `features/notifications/presentation/riverpod/notification_providers.dart` |
| Third-party APIs + location | n/a | `features/weather/data/weather_repository.dart`, `weather_providers.dart` |
| Custom painting + animation | n/a | `features/weather/presentation/widgets/weather_mood.dart` |
| Onboarding / first run | n/a | `features/onboarding/`, `features/splash/`, router `authRedirect` |
| Branding | n/a | `assets/branding/`, `core/theme/app_assets.dart`, platform manifests |
