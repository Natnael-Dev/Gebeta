# Product requirements: Gebeta v1 (course demo)

Status: approved 2026-11-30. Decisions are in [decisions.md](decisions.md); open items are listed at the end.

## Goal

Deliver a working customer-side food ordering demo for the InTe3114 group project. It must run as a React + Capacitor app on the web and on Android, use Firebase for accounts and order data, and be honest about what is simulated.

## Users (v1)

- **Customer** (only role). Signs up or signs in with email and password, orders from demo kitchens, sees a simulated order status.

Not in v1: restaurant staff, courier, administrator.

## Problems solved

1. A customer can choose food from several kitchens and place one order from a single kitchen.
2. Orders are saved to the cloud, so the customer sees them on another device after signing in.
3. Orders placed offline are not lost; they are sent when the connection returns.

## Version-one scope (must ship)

| ID   | Requirement                                                                                                | Notes                                                                                            |
| ---- | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| R-01 | Email and password sign-up and sign-in (Firebase Auth)                                                     | Replaces the simulated login (D-08).                                                             |
| R-02 | Sign out                                                                                                   | Clears session and local cart.                                                                   |
| R-03 | Browse seven demo kitchens (list, search, cuisine filter)                                                  | Each kitchen labelled "Demo kitchen" (D-05).                                                     |
| R-04 | Kitchen detail with menu                                                                                   | Read from a seeded list shipped with the app.                                                    |
| R-05 | Dish detail: choice, extras, note, quantity                                                                | Reuses existing customisation logic.                                                             |
| R-06 | Cart for one kitchen at a time                                                                             | Adding from another kitchen asks to replace the cart.                                            |
| R-07 | Checkout: delivery address (text), delivery note, totals                                                   | Totals computed on the device, flagged `pricingVerified: false` (D-21).                          |
| R-08 | Simulated payment step with visible label                                                                  | No money is charged. Card number never stored (D-10).                                            |
| R-09 | Place order with a fixed id from the device; offline orders kept by Firestore's cache and shown as Pending | D-07, D-22 (no custom queue). Rejected orders are removed and the cart restored.                 |
| R-10 | Order list and order detail                                                                                | From the backend, plus pending local orders.                                                     |
| R-11 | Simulated status timer, labelled "Simulated"                                                               | Stages advance on a timer (D-06). No seeded history.                                             |
| R-12 | Cancel an order in stage 0 only (the first 12 seconds)                                                     | Sets status to canceled in the backend. The security rule enforces the same window (D-13, D-24). |
| R-13 | Local notification when a simulated order is delivered                                                     | Existing behaviour; requires permission.                                                         |
| R-14 | Profile: edit name and phone; sign out                                                                     | Defaults are neutral placeholders (D-14, approved).                                              |
| R-15 | English and Amharic complete; other languages labelled "not checked"                                       | D-15.                                                                                            |
| R-16 | Works on phone width (375 px) and desktop width                                                            | No horizontal scroll.                                                                            |
| R-17 | Android build from Capacitor (APK)                                                                         | Requires adding the Android project (not in repo today).                                         |

## Out of scope for v1

- Restaurant and courier apps; admin console.
- OTP, social login (Google, Apple).
- Real payments, wallets, refunds, promo codes (BITE20 removed).
- Maps, live courier location, address map (D-11, D-18).
- Reviews, loyalty points ("Gebeta Club"), favourites sync, support chat, voice call (D-17, approved cut list).
- Scheduled delivery.
- Server-verified pricing (D-21).

## Business rules (demo values, approved 2026-11-30, D-13)

- Delivery fee per kitchen (0–60 ETB as in prototype); free delivery when subtotal is 1000 ETB or more.
- Service fee 5% of subtotal, capped at 150 ETB.
- VAT line 15% of subtotal, displayed as demo.
- Cancel allowed only in stage 0 (the first 12 seconds after `placedAt`).
- A cart holds items from one kitchen only.
- Minimum password length 8 characters (matches current validation).

## Measurable acceptance criteria

| ID    | Criterion                                                                                                                                                          | Evidence                                                                              |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| AC-01 | Sign-up with a new email creates a Firebase user; wrong password on sign-in shows an error and does not enter the app                                              | Test run log, Firebase console screenshot                                             |
| AC-02 | An order placed online appears in Firestore within 5 seconds with `pricingVerified: false`                                                                         | Firestore screenshot, test log                                                        |
| AC-03 | An order placed in airplane mode is stored locally as pending and appears in Firestore within 30 seconds after reconnect, without duplicates when the app restarts | Scripted device test (see [testing-and-verification.md](testing-and-verification.md)) |
| AC-04 | Simulated status reaches "delivered" after the configured demo duration and shows "Simulated" label on every status screen                                         | Screen recording                                                                      |
| AC-05 | No screen shows a fake success for login, OTP, social login or payment                                                                                             | Manual checklist                                                                      |
| AC-06 | Seeded profile contains no real personal name, email or phone                                                                                                      | Code search result                                                                    |
| AC-07 | English and Amharic have identical key sets; no visible key names on screen                                                                                        | Unit test + screenshot                                                                |
| AC-08 | Android APK installs and completes AC-01, AC-02, AC-04 on a device or emulator                                                                                     | Device log, screenshot                                                                |
| AC-09 | Lint, typecheck, unit tests and build pass in CI                                                                                                                   | CI run exit codes                                                                     |

## Open items (none blocks the plan)

- D-20: team size, due dates, submission format.
- D-27: stage names (default: the prototype's five names, translated).
- D-28: web hosting (default: Firebase Hosting).
- D-29: order retention after grading (default: 30 days).
