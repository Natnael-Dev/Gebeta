# Testing and verification

Each acceptance criterion in [prd.md](prd.md) maps to a check here. A check counts as passed only with the stated evidence.

## Current baseline (verified 2026-11-29)

| Check        | Command                      | Result                        |
| ------------ | ---------------------------- | ----------------------------- |
| Format       | `pnpm run format:check`      | exit 0                        |
| Typecheck    | `pnpm run typecheck`         | exit 0                        |
| Unit tests   | `pnpm test`                  | exit 0, 24 pass               |
| Build        | `pnpm run build`             | exit 0                        |
| Android sync | `pnpm exec cap sync android` | exit 1 (no `android/` folder) |

CI runs the first four; it does not run Android or browser tests.

## Test layers

| Layer                  | Scope                                                                              | Tool                                                  | Where             |
| ---------------------- | ---------------------------------------------------------------------------------- | ----------------------------------------------------- | ----------------- |
| Unit                   | Domain: cart totals, promo (removed), order stages, validation, storage sanitising | node test (current)                                   | `tests/`          |
| Store and repositories | Place order, cancel, pending detection (`hasPendingWrites`), idempotent write      | Node test with Firebase emulator or mocked repository | `tests/` (new)    |
| Security rules         | Create, read, update, delete by owner and non-owner                                | Firebase emulator, rules unit tests                   | `firebase/` (new) |
| Component              | Not added in v1 (D-26). Forms are checked in the device run.                       | none                                                  | none              |
| Browser end-to-end     | Not added in v1. The device checklist below covers the same flows.                 | none                                                  | none              |
| Device                 | Android APK on emulator or phone                                                   | Manual with checklist, screenshots                    | notes in release  |
| Accessibility          | Touch target size, contrast, labels                                                | Manual check + browser devtools audit                 | notes in release  |
| Localisation           | EN and AM key parity, no missing keys on screen                                    | Unit test (key sets) + screenshot check               | `tests/`          |

## Acceptance scenarios

### AC-01: sign-up and sign-in

Steps: open app → Sign up with a new email and 8+ character password → app enters home. Sign out → Sign in with the same email → home. Sign in with wrong password → error, no entry.

Evidence: Firebase console shows the user; screenshot of the error; test log line.

### AC-02: order online

Steps: sign in → add a dish → checkout → payment step → Place order → confirmation.

Evidence: Firestore document with `pricingVerified: false`, `status: placed`; response time under 5 seconds on the test network.

### AC-03: order offline, then online

Steps: sign in → add dish → turn on airplane mode → checkout → Place order → see "Pending" (from `hasPendingWrites`) → close app → reopen (still offline) → see "Pending" → turn off airplane mode → wait → order shows "Placed" and exists in Firestore once.

Second case (rejected write): place an order that the rules reject (for example a bad `paymentMethod`, from a test build) → the order disappears from the list, the cart returns, and the message appears.

Evidence: screenshots at each step; Firestore document count is 1 for the `orderId`; no duplicate after restart.

Note: exact timing depends on the device; record the seconds taken.

### AC-04: simulated status

Steps: place an order → watch status stages → at delivered, local notification appears (if permission given).

Evidence: screen recording showing "Simulated" label on each status screen.

### AC-05: no fake success

Manual checklist: sign-in, sign-up, password reset (if present), payment, support, report issue. Each shows an error or a truthful "not sent in demo" message.

Evidence: checklist with screenshot per row.

### AC-06: no personal defaults

Code search for the old name, example email and phone number in `src/`. Expected: no matches.

Evidence: search command and empty output.

### AC-07: language parity

Unit test asserts EN and AM key sets are equal. Screenshot of Amharic home and checkout shows translated copy, no English strings except brand names.

### AC-08: Android build

Steps: `pnpm exec cap add android` (once), `pnpm run android:build`, install APK on emulator, run AC-01, AC-02, AC-04.

Evidence: build exit code, APK file, device log lines, screenshots.

### AC-09: CI

Evidence: CI run with exit codes for format, typecheck, tests, build.

## Security rule tests

- Owner can create, read and cancel own order.
- Non-owner read is denied.
- Create with another `customerId` is denied.
- Create with `pricingVerified: true` is denied.
- Create with `paymentMethod` other than `simulated` is denied.
- Status change to `delivered` by client is denied.
- Cancel within the first 12 seconds is allowed; cancel 13 seconds after `placedAt` is denied (emulator test with a set timestamp).
- Update that changes any field other than `status` and `canceledAt` is denied.

Evidence: emulator test output with pass counts.

## Mobile and desktop layout

- Test at 375 × 812 and 1280 × 800.
- No horizontal scroll at either width.
- Keyboard does not cover the focused input on Android (manual).

## Failure-path tests

- Sign-in with network off: error message, no crash.
- Write with network off: pending state, no lost cart.
- Permission denied on write: message, cart kept.

## What does not count as passed

- The README claim of a feature.
- A green build alone for a behaviour check.
- A screenshot without the command or test log beside it.
