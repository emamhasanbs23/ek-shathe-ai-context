# Expense & Settlement Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement the full trip money loop on `ek-shathe-backend` and `ek_shathe_mobile`: expenses + participants, adjustments, derived balances, settlement snapshot with transfers, and mark-paid / confirm — without Redis, rate limits, or BullMQ.

**Architecture:** Nested trip-scoped modules (`expenses`, `settlements`) with managed Sequelize transactions for multi-row writes; shared trip-member/lock helpers; Flutter features `expenses` + `settlements` entered from trip detail when status is `STARTED`.

**Tech Stack:** Node.js CommonJS, Express 5, Sequelize 6, PostgreSQL, Joi; Flutter, Riverpod, GoRouter, Dio, Retrofit, Freezed, fpdart

**Spec:** `docs/superpowers/specs/2026-11-30-expense-settlement-design.md` (in `ek-shathe-ai-context`)

## Global Constraints

- Sibling repos: `/Users/bs1100/Documents/Ek-Shathe All/ek-shathe-backend` and `/Users/bs1100/Documents/Ek-Shathe All/ek_shathe_mobile` (ask once per session before first write to each; ask every time before git ops)
- Money: integer poisha via PostgreSQL `BIGINT`; no floating-point math; serialize amounts as strings in JSON DTOs when needed to preserve precision
- Trip gate: mutate expenses/adjustments only when trip `STARTED` and no `ACTIVE` settlement snapshot
- Authz: active member for reads/create; creator or organizer for edit/delete/adjust; organizer for generate; payer mark-paid; receiver confirm
- Splits: equal among selected participants + PERSONAL; deterministic remainder by sorted `userId`
- Schema: keep `sequelize.sync({ alter: true })`; no Redis/BullMQ/rate-limit in this plan
- Verification: curl / Postman + manual Flutter (no Jest)
- Do not push remotes or commit sibling repos without explicit user permission

## File map

### Backend

| Path | Responsibility |
|------|----------------|
| `src/utils/money.util.js` | Equal split + remainder; bigint helpers |
| `src/utils/tripAccess.util.js` | Load trip; assert active member; assert unlocked; assert STARTED |
| `src/models/expense.model.js` | Expense |
| `src/models/expenseParticipant.model.js` | Shares |
| `src/models/expenseAdjustment.model.js` | Adjustments |
| `src/models/settlementSnapshot.model.js` | Snapshot |
| `src/models/settlement.model.js` | Suggested transfer |
| `src/models/settlementPayment.model.js` | Payment status |
| `src/models/index.js` | Register + associations |
| `src/modules/expenses/*` | Validation, service, controller, routes |
| `src/modules/settlements/*` | Validation, service, controller, routes |
| `src/app.js` | Mount nested routers under `/api/v1/trips` |
| `src/docs/openapi.yaml` | New paths/schemas |
| `postman/Ek-Shathe-API.postman_collection.json` | New requests |

### Mobile

| Path | Responsibility |
|------|----------------|
| `lib/core/network/api/expense_api.dart` (+ endpoints) | Expense/adjustment/balance HTTP |
| `lib/core/network/api/settlement_api.dart` | Settlement HTTP |
| `lib/features/expenses/**` | Models, repo, providers, list/create/detail screens |
| `lib/features/settlements/**` | Models, repo, providers, balances + settlement screens |
| `lib/features/trips/presentation/trip_detail_page.dart` | Entry actions when `STARTED` |
| `lib/core/router/app_routes.dart` / `app_router.dart` | New routes |
| `lib/l10n/app_en.arb` (+ es) | New strings |

---

### Task 1: Sequelize models + associations

**Files:**
- Create: six model files listed in file map
- Modify: `src/models/index.js`

**Interfaces:**
- Consumes: `sequelize` from `src/config/database`
- Produces: `Expense`, `ExpenseParticipant`, `ExpenseAdjustment`, `SettlementSnapshot`, `Settlement`, `SettlementPayment` exported from `index.js`

- [ ] **Step 1: Create Expense model** (`tableName: "expenses"`)

Fields: `id`, `tripId` (`trip_id`), `createdBy` (`created_by`), `paidBy` (`paid_by`), `title` STRING(200), `amount` BIGINT, `type` STRING(30), `category` STRING(80) nullable, `status` STRING(30) default `ACTIVE`, timestamps. Use `field` snake_case like TripMember.

- [ ] **Step 2: Create ExpenseParticipant** (`expense_participants`)

Fields: `expenseId`, `userId`, `shareAmount` BIGINT; unique index on `["expense_id","user_id"]`.

- [ ] **Step 3: Create ExpenseAdjustment** (`expense_adjustments`)

Fields: `expenseId`, `tripId`, `createdBy`, `amount` BIGINT, `reason` STRING(500).

- [ ] **Step 4: Create SettlementSnapshot** (`settlement_snapshots`)

Fields: `tripId`, `generatedBy`, `status` default `ACTIVE`, `balancesJson` TEXT (`balances_json`), `generatedAt`.

- [ ] **Step 5: Create Settlement** (`settlements`)

Fields: `snapshotId`, `tripId`, `fromUserId`, `toUserId`, `amount` BIGINT.

- [ ] **Step 6: Create SettlementPayment** (`settlement_payments`)

Fields: `settlementId` unique, `amount` BIGINT, `status` default `PENDING`, `markedPaidAt`, `confirmedAt`.

- [ ] **Step 7: Wire associations in `index.js`**

```js
Trip.hasMany(Expense, { foreignKey: "tripId", as: "expenses" });
Expense.belongsTo(Trip, { foreignKey: "tripId", as: "trip" });
Expense.hasMany(ExpenseParticipant, { foreignKey: "expenseId", as: "participants", onDelete: "CASCADE" });
ExpenseParticipant.belongsTo(Expense, { foreignKey: "expenseId", as: "expense" });
Expense.hasMany(ExpenseAdjustment, { foreignKey: "expenseId", as: "adjustments" });
ExpenseAdjustment.belongsTo(Expense, { foreignKey: "expenseId", as: "expense" });
Trip.hasMany(SettlementSnapshot, { foreignKey: "tripId", as: "settlementSnapshots" });
SettlementSnapshot.hasMany(Settlement, { foreignKey: "snapshotId", as: "settlements" });
Settlement.belongsTo(SettlementSnapshot, { foreignKey: "snapshotId", as: "snapshot" });
Settlement.hasOne(SettlementPayment, { foreignKey: "settlementId", as: "payment" });
SettlementPayment.belongsTo(Settlement, { foreignKey: "settlementId", as: "settlement" });
```

Export all new models from `index.js`.

- [ ] **Step 8: Restart server once and confirm sync**

```bash
cd "/Users/bs1100/Documents/Ek-Shathe All/ek-shathe-backend"
npm run start:dev
```

Expected: no Sequelize sync errors; new tables appear.

- [ ] **Step 9: Commit** (only if user explicitly allows git in backend)

```bash
git add src/models/
git commit -m "Add expense and settlement Sequelize models."
```

---

### Task 2: Money + trip-access helpers (backend)

**Files:**
- Create: `src/utils/money.util.js`
- Create: `src/utils/tripAccess.util.js`

**Interfaces:**
- Consumes: `Trip`, `TripMember`, `SettlementSnapshot` from models (Task 1)
- Produces: `assertPositiveIntegerAmount(value)`, `equalSplitShares(totalAmount, userIds)`, `toAmountString(bigintLike)`
- Produces: `getTripOrThrow(tripId, options?)`, `assertActiveMember(tripId, userId, transaction?)`, `assertTripStarted(trip)`, `assertLedgerUnlocked(tripId, transaction?)`, `assertCreatorOrOrganizer(expense, trip, userId)`

- [ ] **Step 1: Create money util**

```js
// src/utils/money.util.js
const AppError = require("../common/AppError");

const assertPositiveIntegerAmount = (value) => {
  const n = typeof value === "bigint" ? value : BigInt(String(value));
  if (n <= 0n) {
    throw new AppError("Amount must be a positive integer (poisha)", 400);
  }
  return n;
};

/** @returns {{ userId: number, shareAmount: string }[]} */
const equalSplitShares = (totalAmount, userIds) => {
  const total = assertPositiveIntegerAmount(totalAmount);
  const ids = [...new Set(userIds.map(Number))].filter((id) => Number.isInteger(id) && id > 0);
  if (ids.length === 0) {
    throw new AppError("At least one participant is required", 400);
  }
  ids.sort((a, b) => a - b);
  const n = BigInt(ids.length);
  const base = total / n;
  let rem = total % n;
  return ids.map((userId) => {
    const share = base + (rem > 0n ? 1n : 0n);
    if (rem > 0n) rem -= 1n;
    return { userId, shareAmount: share.toString() };
  });
};

const toAmountString = (value) => {
  if (value === null || value === undefined) return null;
  return String(value);
};

module.exports = {
  assertPositiveIntegerAmount,
  equalSplitShares,
  toAmountString,
};
```

- [ ] **Step 2: Create trip access util**

```js
// src/utils/tripAccess.util.js
const { Trip, TripMember, SettlementSnapshot } = require("../models");
const AppError = require("../common/AppError");

const getTripOrThrow = async (tripId, options = {}) => {
  const trip = await Trip.findByPk(tripId, options);
  if (!trip) throw new AppError("Trip not found", 404);
  return trip;
};

const assertActiveMember = async (tripId, userId, transaction) => {
  const membership = await TripMember.findOne({
    where: { tripId, userId, status: "ACTIVE" },
    transaction,
  });
  if (!membership) {
    throw new AppError("You are not an active member of this trip", 403);
  }
  return membership;
};

const assertTripStarted = (trip) => {
  if (trip.status !== "STARTED") {
    throw new AppError("Expenses are only allowed while the trip is STARTED", 409);
  }
};

const assertLedgerUnlocked = async (tripId, transaction) => {
  const snapshot = await SettlementSnapshot.findOne({
    where: { tripId, status: "ACTIVE" },
    transaction,
  });
  if (snapshot) {
    throw new AppError("Trip ledger is locked after settlement", 409);
  }
};

const assertCreatorOrOrganizer = (expense, trip, userId) => {
  const uid = Number(userId);
  if (Number(expense.createdBy) === uid || Number(trip.organizerId) === uid) {
    return;
  }
  throw new AppError("Only the expense creator or trip organizer can perform this action", 403);
};

module.exports = {
  getTripOrThrow,
  assertActiveMember,
  assertTripStarted,
  assertLedgerUnlocked,
  assertCreatorOrOrganizer,
};
```

- [ ] **Step 3: Smoke require money util**

```bash
cd "/Users/bs1100/Documents/Ek-Shathe All/ek-shathe-backend"
node -e "const m=require('./src/utils/money.util'); console.log(m.equalSplitShares(100,{toString(){return '10'}}))"
```

Expected: throws or fails until fixed — use:

```bash
node -e "const m=require('./src/utils/money.util'); console.log(JSON.stringify(m.equalSplitShares('100001',[3,1,2])))"
```

Expected: shares for users 1,2,3 summing to 100001 (e.g. 33334, 33334, 33333).

- [ ] **Step 4: Commit** (only if user explicitly allows git in backend)

```bash
git add src/utils/money.util.js src/utils/tripAccess.util.js
git commit -m "Add money split and trip ledger access helpers."
```

---

### Task 3: Expense module — create, list, get

**Files:**
- Create: `src/modules/expenses/expense.validation.js`
- Create: `src/modules/expenses/expense.service.js`
- Create: `src/modules/expenses/expense.controller.js`
- Create: `src/modules/expenses/expense.routes.js`
- Modify: `src/modules/trips/trip.routes.js` OR `src/app.js` to nest routers

**Preferred mount** (keep trip routes file, nest from app):

```js
// src/app.js
const expenseRoutes = require("./modules/expenses/expense.routes");
const settlementRoutes = require("./modules/settlements/settlement.routes");
app.use("/api/v1/trips", tripRoutes);
app.use("/api/v1/trips/:tripId/expenses", expenseRoutes);
app.use("/api/v1/trips/:tripId/settlements", settlementRoutes);
// balances: include GET /balances on expense.routes mounted at /api/v1/trips/:tripId
```

Better: mount a small `tripFinance.routes.js` or put balances on expense router mounted at `/api/v1/trips/:tripId`:

```js
app.use("/api/v1/trips/:tripId", expenseRoutes); // defines /expenses, /balances
app.use("/api/v1/trips/:tripId", settlementRoutes); // defines /settlements...
```

Use `mergeParams: true` on nested routers:

```js
const router = express.Router({ mergeParams: true });
```

**Interfaces:**
- Produces: `createExpense`, `listExpenses`, `getExpense` returning DTOs with string amounts

- [ ] **Step 1: Validation schemas**

```js
const createExpenseSchema = Joi.object({
  title: Joi.string().trim().min(1).max(200).required(),
  amount: Joi.alternatives()
    .try(Joi.number().integer().positive(), Joi.string().pattern(/^[1-9]\d*$/))
    .required(),
  paidBy: Joi.number().integer().positive().required(),
  type: Joi.string().valid("SHARED", "PERSONAL").required(),
  participantUserIds: Joi.when("type", {
    is: "SHARED",
    then: Joi.array().items(Joi.number().integer().positive()).min(1).required(),
    otherwise: Joi.forbidden(),
  }),
  category: Joi.string().trim().max(80).allow("", null),
});
```

Also `tripIdParams`, `expenseIdParams`.

- [ ] **Step 2: Implement `createExpense` in service**

Logic inside `sequelize.transaction`:
1. `getTripOrThrow` with transaction
2. `assertActiveMember(tripId, userId, t)`
3. `assertTripStarted(trip)`
4. `assertLedgerUnlocked(tripId, t)`
5. Validate `paidBy` is active member
6. If SHARED: validate every `participantUserIds` is active member; `equalSplitShares`
7. If PERSONAL: participants = `[{ userId: paidBy, shareAmount: amountString }]`
8. `Expense.create` + `ExpenseParticipant.bulkCreate` with `{ transaction: t }`
9. Return expense DTO with participants

- [ ] **Step 3: Implement list + get**

- List: member check; include participants; order by `createdAt DESC`
- Get: member check; 404 if expense not on trip

- [ ] **Step 4: Controller + routes**

```js
router.post("/expenses", authenticate, validate({ params: tripIdParams, body: createExpenseSchema }), create);
router.get("/expenses", authenticate, validate({ params: tripIdParams }), list);
router.get("/expenses/:expenseId", authenticate, validate({ params: expenseIdParams }), getById);
```

Note: if `authenticate` already applied on parent, do not double — expense router should call `authenticate` itself for safety (like trips).

- [ ] **Step 5: Manual curl create**

Prereq: trip STARTED, two member tokens.

```bash
curl -s -X POST "http://localhost:PORT/api/v1/trips/TRIP_ID/expenses" \
  -H "Authorization: Bearer ACCESS" -H "Content-Type: application/json" \
  -d '{"title":"Hotel","amount":"400000","paidBy":USER_ID,"type":"SHARED","participantUserIds":[ID1,ID2]}'
```

Expected: `201`, participants shares sum to `400000`.

- [ ] **Step 6: Commit** (if user allows)

```bash
git add src/modules/expenses src/app.js
git commit -m "Add expense create, list, and detail APIs."
```

---

### Task 4: Expense update + delete

**Files:**
- Modify: `expense.validation.js`, `expense.service.js`, `expense.controller.js`, `expense.routes.js`

**Interfaces:**
- Produces: `updateExpense`, `deleteExpense`

- [ ] **Step 1: PATCH schema** — optional title/category; if amount/participants/paidBy/type change, require full SHARED/PERSONAL rules same as create (simplest: allow replacing title/category only OR full replace of split fields together). **Implement:** allow `title`, `category`; and optionally full re-split fields (`amount`, `paidBy`, `type`, `participantUserIds`) validated like create when any of those present.

- [ ] **Step 2: Update service** — transaction; member/STARTED/unlocked; creatorOrOrganizer; if re-split: destroy participants + bulkCreate new; update expense row.

- [ ] **Step 3: Delete service** — transaction; same authz; delete participants then expense (or CASCADE if association `onDelete: "CASCADE"`).

- [ ] **Step 4: curl PATCH/DELETE** — creator succeeds; other member 403; after later settlement 409.

- [ ] **Step 5: Commit** (if user allows)

```bash
git commit -am "Add expense update and delete with creator/organizer authz."
```

---

### Task 5: Adjustments + balances

**Files:**
- Modify: expense module files
- Add routes: `POST/GET .../expenses/:expenseId/adjustments`, `GET .../balances`

**Interfaces:**
- Produces: `addAdjustment`, `listAdjustments`, `getBalances`

Balance algorithm (spec):

```
totalPaid(M) = sum(expense.amount where paidBy=M)
             + sum(adjustment.amount where linked expense.paidBy=M)
totalOwed(M) = sum(participant.shareAmount for M)
             + sum(M's equal-split share of each adjustment.amount over that expense's participants)
net(M) = totalPaid(M) - totalOwed(M)
```

- [ ] **Step 1: Adjustment validation**

```js
const createAdjustmentSchema = Joi.object({
  amount: Joi.alternatives()
    .try(
      Joi.number().integer().invalid(0),
      Joi.string().pattern(/^-?[1-9]\d*$/)
    )
    .required(),
  reason: Joi.string().trim().min(1).max(500).required(),
});
```

- [ ] **Step 2: `addAdjustment`** — STARTED, unlocked, creatorOrOrganizer; create row; do not mutate expense.

- [ ] **Step 3: `getBalances`** — active member; load all ACTIVE expenses+participants+adjustments for trip; compute nets as strings; include `userId`, `totalPaid`, `totalOwed`, `net`.

- [ ] **Step 4: curl** create adjustment `-40000` on 4-way expense; balances shift; trip nets sum to `"0"`.

- [ ] **Step 5: Commit** (if user allows)

```bash
git commit -am "Add expense adjustments and derived trip balances."
```

---

### Task 6: Settlement generate, get, mark-paid, confirm

**Files:**
- Create: `src/modules/settlements/settlement.validation.js`
- Create: `src/modules/settlements/settlement.service.js`
- Create: `src/modules/settlements/settlement.controller.js`
- Create: `src/modules/settlements/settlement.routes.js`
- Modify: `src/app.js` mount

**Interfaces:**
- Produces: `generateSettlement`, `getSettlement`, `markPaid`, `confirmPayment`
- Consumes: balance computation — **extract `computeTripBalances(tripId, transaction)`** into `expense.service.js` exports or `src/utils/balance.util.js` and reuse from settlements (DRY). Prefer `src/utils/balance.util.js` created in this task if not extracted in Task 5.

Greedy settle:

```js
const buildTransfers = (balances) => {
  // balances: [{ userId, net: bigint }]
  const debtors = balances.filter((b) => b.net < 0n).map((b) => ({ ...b, net: -b.net })).sort((a, b) => (a.net > b.net ? -1 : 1));
  const creditors = balances.filter((b) => b.net > 0n).sort((a, b) => (a.net > b.net ? -1 : 1));
  const transfers = [];
  let i = 0;
  let j = 0;
  while (i < debtors.length && j < creditors.length) {
    const pay = debtors[i].net < creditors[j].net ? debtors[i].net : creditors[j].net;
    if (pay > 0n) {
      transfers.push({
        fromUserId: debtors[i].userId,
        toUserId: creditors[j].userId,
        amount: pay.toString(),
      });
    }
    debtors[i].net -= pay;
    creditors[j].net -= pay;
    if (debtors[i].net === 0n) i += 1;
    if (creditors[j].net === 0n) j += 1;
  }
  return transfers;
};
```

- [ ] **Step 1: `generateSettlement`** in transaction:
  1. Trip STARTED; requester === organizer
  2. `assertLedgerUnlocked` (no active snapshot)
  3. Compute balances; build transfers
  4. Create snapshot with `balancesJson: JSON.stringify(balancesDto)`, `generatedAt: new Date()`
  5. For each transfer: Settlement + SettlementPayment `PENDING`
  6. Return snapshot + settlements with payments

- [ ] **Step 2: `getSettlement`** — active member; return active snapshot or `data: null` / 404 — **use `200` with `data: null` and message `"No settlement yet"`** for easier mobile.

- [ ] **Step 3: `markPaid`** — find settlement on trip; `fromUserId === req.user.id`; status `PENDING` → `MARKED_PAID` + `markedPaidAt`

- [ ] **Step 4: `confirmPayment`** — `toUserId === req.user.id`; status must be `MARKED_PAID` → `CONFIRMED` + `confirmedAt`; else 409

- [ ] **Step 5: Routes**

```js
router.post("/settlements", authenticate, validate({ params: tripIdParams }), generate);
router.get("/settlements", authenticate, validate({ params: tripIdParams }), get);
router.post("/settlements/:settlementId/mark-paid", authenticate, validate({ params: settlementIdParams }), markPaid);
router.post("/settlements/:settlementId/confirm", authenticate, validate({ params: settlementIdParams }), confirm);
```

- [ ] **Step 6: Manual test matrix**
  - Generate as organizer → 201; second generate → 409
  - Create expense after generate → 409
  - Mark as non-payer → 403; mark as payer → 200; confirm as payer → 403; confirm as receiver → 200

- [ ] **Step 7: Commit** (if user allows)

```bash
git commit -am "Add settlement generation and payment mark/confirm APIs."
```

---

### Task 7: OpenAPI + Postman

**Files:**
- Modify: `src/docs/openapi.yaml`
- Modify: `postman/Ek-Shathe-API.postman_collection.json` (or create if missing)

- [ ] **Step 1: Document all expense/settlement paths + schemas** (amounts as string/integer poisha; auth bearer)

- [ ] **Step 2: Add Postman folder** with create SHARED (3 of 4), PERSONAL, adjust, balances, generate, mark, confirm

- [ ] **Step 3: Commit** (if user allows)

```bash
git commit -am "Document expense and settlement APIs in OpenAPI and Postman."
```

---

### Task 8: Mobile — expense API, models, repository

**Files:**
- Create under `lib/core/network/api/`: `expense_api.dart`
- Create under `lib/features/expenses/data/models/`: Freezed DTOs
- Create: domain repo interface + `expense_repository_impl.dart`
- Modify: Dio/provider wiring (mirror `tripApiProvider`)

- [ ] **Step 1: Ask user permission** to write in `ek_shathe_mobile` (once this session)

- [ ] **Step 2: Endpoints + Retrofit** for list/create/get/update/delete/adjustments/balances

- [ ] **Step 3: Freezed models** — amounts as `String` (poisha); `ExpenseDto`, `ExpenseParticipantDto`, `ExpenseAdjustmentDto`, `BalanceDto`, request bodies, envelope wrappers

- [ ] **Step 4: Repository** with `guardApi` / `Either` like trips

- [ ] **Step 5: `dart run build_runner build --delete-conflicting-outputs`**

- [ ] **Step 6: Commit** (if user allows)

```bash
git commit -am "Add expense API client and repository."
```

---

### Task 9: Mobile — expense UI + trip detail entry

**Files:**
- Create: expense list / create / detail pages + Riverpod providers
- Modify: `trip_detail_page.dart`, `app_routes.dart`, `app_router.dart`, l10n arbs

- [ ] **Step 1: Providers** for list, detail, create/update/delete/adjust mutations (invalidate on success)

- [ ] **Step 2: Screens**
  - List: tiles + FAB if unlocked (unlocked = no settlement yet — call GET settlements or balances flag; simplest: try create and show error, better: settlement provider `hasActiveSettlement`)
  - Create: SHARED multi-select members (from trip members API), amount in BDT with conversion `poisha = (bdt * 100).round()` as integer string — **UI collects BDT decimal; convert to poisha int before API**
  - Detail: shares, adjustments form, edit/delete if allowed

- [ ] **Step 3: Trip detail** — if `trip.status == 'STARTED'` and user is member: buttons navigate to expenses and balances/settlement routes

- [ ] **Step 4: Routes**

```dart
static const tripExpenses = '/trips/:tripId/expenses';
static const tripExpenseCreate = '/trips/:tripId/expenses/create';
static const tripExpenseDetail = '/trips/:tripId/expenses/:expenseId';
static const tripBalances = '/trips/:tripId/balances';
static const tripSettlements = '/trips/:tripId/settlements';
```

- [ ] **Step 5: Manual verify** create SHARED 3-of-4 on device/emulator against local API

- [ ] **Step 6: Commit** (if user allows)

```bash
git commit -am "Add expense screens and trip detail entry points."
```

---

### Task 10: Mobile — settlements UI

**Files:**
- Create: settlement API + models + repo + balances/settlement pages + providers

- [ ] **Step 1: Settlement Retrofit + Freezed + repository**

- [ ] **Step 2: Balances page** — list nets; organizer shows Generate button when no settlement

- [ ] **Step 3: Settlement page** — transfers with status; Mark paid / Confirm based on current user id vs from/to

- [ ] **Step 4: Lock UX** — if settlement exists, expense list hides FAB; detail hides edit/adjust; banner text

- [ ] **Step 5: End-to-end manual** two users: expenses → balances → generate → mark → confirm

- [ ] **Step 6: Commit** (if user allows)

```bash
git commit -am "Add balances and settlement payment screens."
```

---

## Spec coverage

| Spec requirement | Task |
|------------------|------|
| Models Expense…SettlementPayment | 1 |
| Money util / equal split + remainder | 2 |
| Create/list/get expense + STARTED + member | 3 |
| Update/delete creator/organizer | 4 |
| Adjustments + balances derivation | 5 |
| Soft-lock + generate + mark/confirm | 6 |
| OpenAPI/Postman | 7 |
| Mobile expense data layer | 8 |
| Mobile expense UI + trip entry | 9 |
| Mobile settlement journey | 10 |
| No Redis/BullMQ/rate limit | Global — not added |

## Self-review notes

- Adjustment balance math matches spec (paid + adj on payer; owed + equal-split adj shares)
- Nested routers use `mergeParams: true` so `:tripId` is available
- Amounts as strings in API JSON responses recommended to avoid JS number issues on large BIGINT
- Extract `computeTripBalances` shared by balances GET and settlement generate (Task 5/6)
- Mobile BDT↔poisha conversion must stay integer (avoid `double` drift; prefer fixed 2-decimal parse → poisha)

## Execution handoff

Plan complete and saved to `docs/superpowers/plans/2026-11-30-expense-settlement.md`.

**Two execution options:**

1. **Subagent-Driven (recommended)** — fresh subagent per task, review between tasks  
2. **Inline Execution** — execute tasks in this session with executing-plans checkpoints  

Which approach?
