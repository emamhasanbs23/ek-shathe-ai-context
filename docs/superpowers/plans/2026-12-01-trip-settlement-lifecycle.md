# Trip Settlement Lifecycle Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add `SETTLING` / `COMPLETED` trip lifecycle: cancel only from `OPEN`, end-and-settle sets `SETTLING`, complete when all payments confirmed; update mobile UX banners and buttons.

**Architecture:** Enhance settlement generate to flip trip to `SETTLING` in the same transaction; add `POST /trips/:tripId/complete`; tighten `updateTripStatus`; mobile trip detail + balances screens.

**Tech Stack:** Existing Express/Sequelize backend; Flutter Riverpod mobile

**Spec:** `docs/superpowers/specs/2026-12-01-trip-settlement-lifecycle-design.md`

## Global Constraints

- Sibling writes: ask once per session per repo; ask before every git op
- Cancel only from `OPEN`; expenses remain `STARTED`-only
- End-and-settle = existing `POST .../settlements` + set `SETTLING`
- Complete only when all active-snapshot payments are `CONFIRMED`
- Manual curl / hot-restart verify (no Jest)

## File map

| Path | Change |
|------|--------|
| `ek-shathe-backend/.../settlement.service.js` | Set `SETTLING` on generate; export payment-all-confirmed helper |
| `ek-shathe-backend/.../trip.service.js` | Restrict cancel; add `completeTrip` |
| `ek-shathe-backend/.../trip.routes.js` + validation + controller | Mount complete |
| `ek-shathe-backend/.../openapi.yaml` + Postman | Document |
| `ek_shathe_mobile` trip detail / balances / API / l10n | UX + complete call |

---

### Task 1: Backend — generate → SETTLING + complete

- [x] In `generateSettlement`: after snapshot create, `trip.update({ status: "SETTLING" }, { transaction: t })` (already asserts STARTED)
- [x] Add `completeTrip({ tripId, userId })`: organizer; status `SETTLING`; all payments CONFIRMED; set `COMPLETED`; return trip DTO
- [x] `updateTripStatus`: allow only `STARTED`|`CANCELLED` from `OPEN` (reject cancel if somehow not OPEN — already requires OPEN)
- [x] Route `POST /:tripId/complete` on trips router
- [x] Curl: start → settle → status SETTLING; complete before all confirm → 409; after → COMPLETED; cancel on STARTED → 409

### Task 2: OpenAPI + Postman

- [x] Document `SETTLING`/`COMPLETED`, complete endpoint, settlement generate sets SETTLING
- [x] Postman Complete Trip request

### Task 3: Mobile

- [x] Trip API: `completeTrip`
- [x] Trip detail: no Cancel when not OPEN; End trip & settle label on STARTED; COMPLETED/SETTLING banners
- [x] Balances: End trip & settle; Complete button when organizer + all confirmed; banners
- [x] l10n EN/ES strings
- [ ] Hot-restart verify

## Spec coverage

| Spec | Task |
|------|------|
| Cancel only OPEN | 1 |
| End-and-settle → SETTLING | 1 |
| Complete when all CONFIRMED | 1 |
| Docs | 2 |
| Mobile banners/buttons | 3 |
