# Trip Settlement Lifecycle Design — SETTLING / COMPLETED

**Date:** 2026-12-01  
**Repos:** `ek-shathe-backend`, `ek_shathe_mobile`  
**Status:** Implemented (curl verified; hot-restart mobile to pick up UI)  
**Depends on:** `docs/superpowers/specs/2026-11-30-expense-settlement-design.md`, trip management + mobile trip journey specs

## Goal

Extend trip status so organizers can end spending, settle transfers, and officially complete a trip after all settlement payments are confirmed — with clear UX for every member.

## Decisions (agreed)

| Topic | Choice |
|-------|--------|
| Cancel | Only while `OPEN`; never after `STARTED` |
| Expenses | Only while `STARTED` (and ledger unlocked) |
| End trip | One action: **End trip & settle** → create settlement snapshot + status `SETTLING` |
| Complete | Organizer **Complete** enabled only when every settlement payment is `CONFIRMED` |
| Member visibility | When all payments confirmed (still `SETTLING`), show banner that everything is settled; after Complete, show trip completed |
| New statuses | Add `SETTLING`, `COMPLETED` (keep `OPEN`, `STARTED`, `CANCELLED`) |

## Status machine

```
OPEN ──Start──► STARTED ──End trip & settle──► SETTLING ──Complete──► COMPLETED
  │
  └──Cancel──► CANCELLED
```

No other transitions in this slice (no reopen, no cancel from `STARTED`+).

| Status | Join | Expenses | Settlement payments | Organizer actions |
|--------|------|----------|---------------------|-------------------|
| `OPEN` | Yes | No | No | Start, Cancel |
| `STARTED` | No | Yes | No | End trip & settle |
| `SETTLING` | No | No (locked) | Mark paid / confirm | Complete (if all confirmed) |
| `COMPLETED` | No | No | Read-only | — |
| `CANCELLED` | No | No | No | — |

## Backend changes

### Trip status validation

- `PATCH /trips/:tripId/status` (or dedicated endpoints — prefer dedicated for clarity):
  - `STARTED` / `CANCELLED`: only from `OPEN` (existing Start; Cancel restricted to `OPEN` only — remove any path that cancels from `STARTED`)
  - New: `POST /trips/:tripId/end-and-settle` (organizer, trip `STARTED`, no active snapshot) → same transaction as today’s generate settlement **plus** `trip.status = SETTLING`
  - New: `POST /trips/:tripId/complete` (organizer, trip `SETTLING`) → 409 unless all `SettlementPayment` rows for the active snapshot are `CONFIRMED`; then `COMPLETED`

### Settlement generate + complete

**Locked approach:**

1. Enhance `POST /api/v1/trips/:tripId/settlements` (organizer): assert trip `STARTED`, no active snapshot; in one transaction generate snapshot/transfers/payments and set `trip.status = SETTLING`. Mobile labels this **End trip & settle**.
2. Add `POST /api/v1/trips/:tripId/complete` (organizer): assert `SETTLING`; require every payment on the active snapshot `CONFIRMED`; set `COMPLETED`.
3. Tighten status updates: `CANCELLED` only from `OPEN`; `STARTED` only from `OPEN`. Do not allow cancel from `STARTED`+.

### Complete endpoint

`POST /api/v1/trips/:tripId/complete`

- Auth: Bearer; organizer only
- Trip must be `SETTLING`
- Load active snapshot + payments; if none or any payment not `CONFIRMED` → 409
- Set `COMPLETED`; return trip DTO

### Expense gates

- Create/update/delete/adjust: require `STARTED` (unchanged) and unlocked
- After end-and-settle, status is `SETTLING` so expense mutations fail with 409 (status and/or lock)

### Response helpers

- Optional on settlement GET: `allPaymentsConfirmed: boolean` for mobile Complete enablement / banners (can also compute client-side from payment statuses)

## Mobile changes

| Screen | Behavior |
|--------|----------|
| Trip detail `OPEN` | Start + Cancel (organizer); no expenses entry |
| Trip detail `STARTED` | Expenses + Balances; organizer **End trip & settle** (calls generate/settlements); **no Cancel** |
| Trip detail / Balances `SETTLING` | Read-only expenses; transfers mark/confirm; if all confirmed → banner “All settled”; organizer **Complete** enabled only then |
| Trip detail `COMPLETED` | Banner “Trip completed”; no mutate actions |
| Trip detail `CANCELLED` | Existing empty/disabled join UX |

Lists (discover/mine): show new status strings as-is.

## Success criteria

- Cannot cancel a `STARTED` trip (403/409)
- Organizer end-and-settle from `STARTED` creates settlement and sets `SETTLING`; expenses blocked after
- Complete rejected until all payments `CONFIRMED`; then `COMPLETED`
- All members see settled banner before Complete; completed banner after
- Expenses still only while `STARTED`

## Out of scope

- Reopen / regenerate settlement / unlock ledger
- Auto-`COMPLETED` without organizer Complete
- Cancel after start
- Redis / jobs / notifications

## Next step after written-spec approval

Write implementation plan, then update backend status transitions + settlement generate, then mobile trip detail / balances UX.
