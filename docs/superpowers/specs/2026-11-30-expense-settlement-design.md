# Expense & Settlement Design — Full Money Loop (Generic Slice)

**Date:** 2026-11-30  
**Repos:** `ek-shathe-backend`, `ek_shathe_mobile`  
**Status:** Approved (conversational); awaiting written-spec review  
**Depends on:** `docs/superpowers/specs/2026-11-25-trip-management-design.md`, `docs/superpowers/specs/2026-11-26-mobile-trip-journey-design.md`  
**Learning source:** Week 6 Backend Learning Summary (transactions, authz, expense create) — Redis / rate limits / BullMQ deferred

## Goal

Implement the trip money loop end-to-end: expenses + participants, adjustments, derived balances, settlement snapshot with suggested transfers, and mark-paid / confirm-received — on backend and mobile — without Redis, caching, rate limiting, BullMQ, jobs, or schedulers.

## Decisions (agreed)

| Topic | Choice |
|-------|--------|
| Scope | Full money loop (ledger + balances + adjustments + settlement + payments) |
| Trip gate | Expenses and adjustments only while trip status is `STARTED` |
| Create / edit / delete | Any active member can create; only creator or organizer can edit/delete |
| `paidBy` | Any active trip member (validated server-side) |
| Splits | Equal among **selected** participants + personal (single participant); no custom amounts |
| Adjustments | Linked to original expense; amount + reason; no silent overwrite |
| After settlement | Soft-lock ledger (no create/edit/delete expense or adjustment); payments continue |
| Snapshot | One active snapshot per trip in this slice (no regenerate/versioning yet) |
| Payments | Full amount only; `PENDING` → `MARKED_PAID` → `CONFIRMED` |
| Module shape | Nested under trips: `modules/expenses` + `modules/settlements` (Approach 1) |
| Mobile depth | Full journey from trip detail |
| Schema | Continue `sequelize.sync({ alter: true })` for this learning slice |
| Deferred | Redis, rate limits, BullMQ, notifications, receipt uploads, custom splits, partials |

## Architecture

### Backend (`ek-shathe-backend`)

```
src/models/
  expense.model.js
  expenseParticipant.model.js
  expenseAdjustment.model.js
  settlementSnapshot.model.js
  settlement.model.js
  settlementPayment.model.js
  index.js                    # associations

src/modules/expenses/         # ledger, adjustments, balances
  expense.routes.js
  expense.validation.js
  expense.controller.js
  expense.service.js

src/modules/settlements/      # snapshot, transfers, mark/confirm
  settlement.routes.js
  settlement.validation.js
  settlement.controller.js
  settlement.service.js

src/common/ or utils/         # money helpers (equal split / remainder)
src/middlewares/              # requireActiveTripMember (shared)
```

Mount under trips (same auth style as Phase 1):

| Prefix | Module |
|--------|--------|
| `/api/v1/trips/:tripId/expenses` | expenses |
| `/api/v1/trips/:tripId/balances` | expenses (read) |
| `/api/v1/trips/:tripId/settlements` | settlements |

**Request flow**

```
HTTP → authenticate → trip-member authz → Joi validate → controller → service
  → managed Sequelize transaction where multi-row writes occur
  → models → success / AppError envelope
```

Controllers stay HTTP-thin; services own business rules, locking checks, and transactions.

### Mobile (`ek_shathe_mobile`)

```
lib/features/expenses/       # list, create, detail, adjustments
lib/features/settlements/    # balances, generate, mark/confirm
```

Entry from existing trip detail when the user is an active member and trip status is `STARTED`.  
Pattern: Retrofit API → DTOs → repository (`Either`/`Failure`) → Riverpod → screens.  
UI fidelity: functional screens with existing navy/orange theme (not a visual redesign).

## Data model

Money: PostgreSQL `BIGINT` (integer poisha). Never use floating-point for financial math; use integer/`BigInt` safely and serialize as strings or numbers that preserve integers in JSON.

### Expense

| Field | Type | Notes |
|-------|------|-------|
| `id` | INTEGER PK | |
| `tripId` | INTEGER | Required; DB `trip_id` |
| `createdBy` | INTEGER | Authenticated creator; DB `created_by` |
| `paidBy` | INTEGER | Active member who paid; DB `paid_by` |
| `title` | STRING(200) | Required |
| `amount` | BIGINT | Required; > 0; poisha |
| `type` | STRING(30) | `SHARED` \| `PERSONAL` |
| `category` | STRING(80) | Optional |
| `status` | STRING(30) | `ACTIVE` for this slice |
| `createdAt` / `updatedAt` | DATE | |

### ExpenseParticipant

| Field | Type | Notes |
|-------|------|-------|
| `id` | INTEGER PK | |
| `expenseId` | INTEGER | Required; DB `expense_id` |
| `userId` | INTEGER | Required; DB `user_id` |
| `shareAmount` | BIGINT | Required; ≥ 0; poisha |
| timestamps | DATE | |

**Constraint:** unique `(expenseId, userId)`.  
**Invariant:** sum of `shareAmount` for an expense equals `expense.amount`.

### ExpenseAdjustment

| Field | Type | Notes |
|-------|------|-------|
| `id` | INTEGER PK | |
| `expenseId` | INTEGER | Required |
| `tripId` | INTEGER | Denormalized for trip-scoped queries |
| `createdBy` | INTEGER | Creator or organizer |
| `amount` | BIGINT | Non-zero signed poisha; positive = extra cost, negative = refund/credit |
| `reason` | STRING(500) | Required |
| timestamps | DATE | |

Adjustments never mutate the original expense amount or participant rows.

### SettlementSnapshot

| Field | Type | Notes |
|-------|------|-------|
| `id` | INTEGER PK | |
| `tripId` | INTEGER | Required |
| `generatedBy` | INTEGER | Organizer |
| `status` | STRING(30) | `ACTIVE` |
| `balancesJson` | TEXT/JSONB | Frozen per-member nets at generation time |
| `generatedAt` | DATE | |
| timestamps | DATE | |

**This slice:** at most one `ACTIVE` snapshot per trip. Presence of an active snapshot soft-locks the ledger.

### Settlement

| Field | Type | Notes |
|-------|------|-------|
| `id` | INTEGER PK | |
| `snapshotId` | INTEGER | Required |
| `tripId` | INTEGER | Required |
| `fromUserId` | INTEGER | Payer (debtor) |
| `toUserId` | INTEGER | Receiver (creditor) |
| `amount` | BIGINT | Suggested transfer; > 0 |
| timestamps | DATE | |

### SettlementPayment

| Field | Type | Notes |
|-------|------|-------|
| `id` | INTEGER PK | |
| `settlementId` | INTEGER | Required; unique 1:1 with settlement in this slice |
| `amount` | BIGINT | Full settlement amount (no partials) |
| `status` | STRING(30) | `PENDING` \| `MARKED_PAID` \| `CONFIRMED` |
| `markedPaidAt` | DATE | Nullable |
| `confirmedAt` | DATE | Nullable |
| timestamps | DATE | |

## Money & balance rules

1. **SHARED create:** client sends `participantUserIds[]` (subset of active members, ≥ 1). Server equal-splits `amount` across them. Remainder poisha distributed deterministically: sort `userId` ascending; first `(amount % n)` participants get +1.
2. **PERSONAL create:** single participant = `paidBy`; `shareAmount` = full `amount`.
3. **Balance for member M:**  
   `net = totalPaid(M) − totalOwed(M)`  
   - `totalPaid(M)` = sum of `Expense.amount` where `paidBy = M` and status `ACTIVE`, plus sum of `ExpenseAdjustment.amount` where the linked expense’s `paidBy = M`  
   - `totalOwed(M)` = sum of `ExpenseParticipant.shareAmount` for M’s rows on ACTIVE expenses, plus M’s equal share of each linked adjustment’s `amount` (same deterministic remainder rule as expense create, over that expense’s participant set)  
   Positive = should receive; negative = owes. Trip nets sum to zero.
4. **Adjustment meaning:** `amount` is non-zero signed poisha on the same expense. Positive = additional cost (payer paid more / participants owe more); negative = refund/credit (payer paid less net / participants owe less). Original expense and participant rows are never overwritten. Example: expense 400000 with 4 participants; adjustment `-40000` → payer `totalPaid` −40000 and each participant’s owed share of that −40000 is distributed equally (−10000 each).
5. **Soft-lock:** if an `ACTIVE` snapshot exists for `tripId`, reject expense create/update/delete and adjustment create with 409.

## API contract

Base: `/api/v1/trips/:tripId/...` · Auth: `Authorization: Bearer <accessToken>`  
Envelope: `{ success, data, message?, errors? }`

| Action | Method | Path | Authorization |
|--------|--------|------|----------------|
| List expenses | `GET` | `/expenses` | Active member |
| Create expense | `POST` | `/expenses` | Active member; trip `STARTED`; unlocked |
| Get expense | `GET` | `/expenses/:expenseId` | Active member |
| Update expense | `PATCH` | `/expenses/:expenseId` | Creator or organizer; unlocked |
| Delete expense | `DELETE` | `/expenses/:expenseId` | Creator or organizer; unlocked |
| List adjustments | `GET` | `/expenses/:expenseId/adjustments` | Active member |
| Add adjustment | `POST` | `/expenses/:expenseId/adjustments` | Creator or organizer; unlocked |
| Balances | `GET` | `/balances` | Active member |
| Generate settlement | `POST` | `/settlements` | Organizer; unlocked |
| Get settlement | `GET` | `/settlements` | Active member |
| Mark paid | `POST` | `/settlements/:settlementId/mark-paid` | `fromUserId` |
| Confirm | `POST` | `/settlements/:settlementId/confirm` | `toUserId`; status must be `MARKED_PAID` |

### Create expense body

**SHARED**

```json
{
  "title": "Hotel",
  "amount": 400000,
  "paidBy": 10,
  "type": "SHARED",
  "participantUserIds": [10, 11, 12],
  "category": "lodging"
}
```

**PERSONAL**

```json
{
  "title": "Snacks",
  "amount": 5000,
  "paidBy": 10,
  "type": "PERSONAL"
}
```

Amounts are integer poisha. Server rejects non-integers / floats.

### Settlement generation

In one managed transaction:

1. Assert requester is organizer, trip status is `STARTED`, and no `ACTIVE` snapshot exists.
2. Compute balances from ACTIVE expenses + adjustments.
3. Greedy settle: repeatedly match largest debtor to largest creditor until cleared (or residual 0).
4. Create `SettlementSnapshot`, `Settlement` rows, `SettlementPayment` rows (`PENDING`).
5. Commit → ledger soft-locked.

### HTTP status usage

| Status | When |
|--------|------|
| 401 | Missing/invalid token |
| 403 | Not member / not organizer / not payer/receiver |
| 404 | Trip/expense/settlement not found (or not visible) |
| 409 | Trip not `STARTED`; ledger locked; duplicate snapshot; invalid payment transition |
| 400 | Validation (shares, members, amount) |

## Mobile UX

| Screen | Notes |
|--------|-------|
| Trip detail entry | If active member + `STARTED`: **Expenses**, **Balances / Settle** |
| Expense list | List + FAB create when unlocked |
| Create expense | Title, amount (BDT UI → poisha API), paidBy, SHARED/PERSONAL, multi-select participants |
| Expense detail | Shares, adjustments; edit/delete/adjust if allowed |
| Balances | Per-member net; organizer **Generate settlement** when unlocked |
| Settlement | Transfers + status; Mark paid / Confirm for the current user |

When locked: show banner; hide create/edit/adjust. Surface backend `message` on errors.

Routes (illustrative): `/trips/:tripId/expenses`, `/trips/:tripId/expenses/create`, `/trips/:tripId/expenses/:expenseId`, `/trips/:tripId/balances`, `/trips/:tripId/settlements`.

## Success criteria

- Active member on `STARTED` trip creates SHARED (subset of members) and PERSONAL expenses; shares sum to amount in poisha
- Creator/organizer can update/delete/adjust until settlement; others receive 403
- Non-`STARTED` or locked trip rejects mutating ledger ops with clear 409
- `GET balances` matches ledger math and sums to ~0
- Organizer generates settlement once; subsequent generate returns 409; ledger locked
- Payer marks paid; receiver confirms; wrong actor gets 403
- Mobile completes the full journey from trip detail
- No Redis, rate limiting, or BullMQ introduced

## Manual test plan (Postman + mobile)

| Area | Scenario | Expected |
|------|----------|----------|
| Transaction | Force participant write to fail | Expense row not persisted |
| Authz | Non-member reads expenses | 403 |
| Authz | Member edits another’s expense | 403 unless organizer |
| Gate | Create expense on `OPEN` trip | 409 |
| Lock | Create expense after settlement | 409 |
| Split | 3 of 4 members, amount not divisible | Remainder deterministic; sum = amount |
| Settlement | Organizer generate twice | Second → 409 |
| Payment | Receiver confirms before mark | 409 |
| Payment | Non-payer marks paid | 403 |
| IDOR | Expense id from another trip | 404/403 |

## Out of scope

- Redis, caching, rate limiting, BullMQ, workers, cron, notifications
- Custom share amounts, multi-currency, receipt/file uploads
- Partial payments, payment cancel, snapshot regenerate/versioning
- Formal migrations / automated test suite
- Leave-trip effects on historical expenses (treat members as frozen at expense time via participant rows)

## Implementation notes

- Ask once per session before first write to `ek-shathe-backend` and once before first write to `ek_shathe_mobile`
- Read each sibling’s own rules/`CLAUDE.md` before writing
- Ask before every git operation in sibling repos
- Extend OpenAPI + Postman for new endpoints
- Run Flutter `build_runner` after Retrofit/Freezed/Riverpod annotations

## Next step after written-spec approval

Invoke writing-plans to produce `docs/superpowers/plans/2026-11-30-expense-settlement.md`, then implement backend then mobile (or interleaved by vertical slices: expense CRUD → adjustments/balances → settlement/payments → mobile screens).
