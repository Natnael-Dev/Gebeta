# Implementation tasks

Approved on 2026-11-30 (see [decisions.md](decisions.md), D-22 to D-26). This page is the plan only. **No code is written until you give the go-ahead.**

## Minimum-code rule (D-26)

1. Delete before adding. Cut screens and their routes are removed, not hidden.
2. Reuse what works: `src/domain/*` (cart math, validation, stage logic), `src/i18n.ts`, the screen components that stay, `src/native.ts`, the existing tests.
3. Add only three new modules:
   - `src/firebase.ts`: app and Firestore setup (about 25 lines).
   - `src/data/auth.ts`: sign up, sign in, sign out, auth state (about 50 lines).
   - `src/data/orders.ts`: place, list, cancel, pending detection (about 110 lines).
     Plus `firebase/firestore.rules` (about 40 lines) and rules tests (about 80 lines).
4. No new libraries except `firebase`. No state library, no router, no test framework.
5. Keep `useGebeta` as the single store. Its order and auth parts are replaced by calls to the two data modules; do not split the store further unless a task needs it.

### Code budget (estimate; measured with `git diff --stat` at the end)

| Change                                                                                               | Estimate                              |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------- |
| Deleted: cut screens, routes, helpers, seed orders, OTP, social buttons, map, chat, loyalty, reviews | about 2,000 lines removed             |
| Added: `firebase.ts`, `auth.ts`, `orders.ts`                                                         | about 185 lines                       |
| Added: `firestore.rules` and rules tests                                                             | about 120 lines                       |
| Changed: `store.ts` order and auth parts, checkout, status, profile                                  | about 250 lines changed, net negative |
| Tests changed: domain tests (promo removed), new order-stage and i18n parity tests                   | about 80 lines                        |

Estimates, not promises. The real numbers come from the diff at the end.

## Phases and tasks

Columns: **Trace** = requirement or decision; **Done when** = acceptance; **Check** = evidence that proves it.

### Phase 0: cut and label (no new modules)

| ID   | Task                                                                                                                                                                                                                              | Trace                  | Done when                                                | Check                                              |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- | -------------------------------------------------------- | -------------------------------------------------- |
| T-01 | Empty profile: remove the seeded name, email, phone, and the masked wallet phone                                                                                                                                                  | D-14, AC-06            | New install shows empty profile fields with placeholders | Search for the old values returns nothing          |
| T-02 | Remove seeded order history from new installs                                                                                                                                                                                     | D-16, AC-04            | Orders tab empty on fresh install                        | Screen check                                       |
| T-03 | Delete cut screens and routes: onboarding slides, OTP, reset password, address map and search, saved addresses and cards lists, favourites, Gebeta Club, reviews, support chat, voice call, report issue, scheduling, promo entry | D-17                   | Routes and files gone; no dead buttons                   | `pnpm run typecheck` exit 0; grep for removed keys |
| T-04 | Add "Simulated" labels (status, payment, help), "Demo kitchen" labels, "Demo prices" text                                                                                                                                         | D-05, D-06, D-10, D-13 | Labels visible in English and Amharic                    | Key parity test; screenshot                        |
| T-05 | Language picker: English and Amharic enabled; other four show "not checked"                                                                                                                                                       | D-15, AC-07            | Picker shows the labels                                  | Screenshot                                         |
| T-06 | Remove the Google and Apple buttons and the OTP path from sign-in and sign-up                                                                                                                                                     | D-08, D-09             | No social or OTP control anywhere                        | Screen check                                       |

### Phase 1: Firebase foundation

| ID   | Task                                                                                                                                                                                       | Trace           | Done when                                                                             | Check                                 |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- | ------------------------------------------------------------------------------------- | ------------------------------------- |
| T-07 | Create a dev Firebase project; enable Auth (email and password); create Firestore in the chosen region                                                                                     | D-19, D-12      | Project exists; console shows provider enabled                                        | Console screenshot                    |
| T-08 | `src/firebase.ts`: initialise app and Firestore with `persistentLocalCache({ tabManager: persistentMultipleTabManager() })` (API checked against current Firebase JS SDK docs, 2026-11-29) | D-22            | Firestore starts; offline cache enabled                                               | Build exit 0; console shows no errors |
| T-09 | Write `firebase/firestore.rules` from [security-and-privacy.md](security-and-privacy.md)                                                                                                   | D-23, D-24      | Rules deploy to the emulator                                                          | Emulator starts                       |
| T-10 | Rules tests: owner read and create, non-owner denied, wrong price flag denied, client `delivered` denied, cancel after preparing denied                                                    | AC-02, security | All rule tests pass                                                                   | Emulator test run exit 0 with counts  |
| T-11 | `src/data/auth.ts`: sign up, sign in, sign out, auth-state listener. Wire to the sign-in and sign-up screens. Restore session on start                                                     | D-08, AC-01     | Wrong password shows an error; right password enters the app; restart stays signed in | AC-01 steps                           |

### Phase 2: ordering (vertical slice)

| ID   | Task                                                                                                                                                                                            | Trace                  | Done when                                                       | Check                            |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- | --------------------------------------------------------------- | -------------------------------- |
| T-12 | Totals: keep `src/domain/cart.ts`; remove the BITE20 promo; keep VAT as demo                                                                                                                    | D-13, D-23             | Tests updated and pass                                          | `pnpm test` exit 0               |
| T-13 | `orderId`: `GB-` plus 8 characters from `crypto.getRandomValues` over A–Z and 0–9, created on the device once per checkout                                                                      | D-22                   | Every order has a unique id; retries reuse the id               | Unit test on format; rules regex |
| T-14 | `src/data/orders.ts`: `placeOrder` (`setDoc` with the fixed id), `watchOrders` (`onSnapshot` on `customerId`, newest first), `cancelOrder` (update `status` to `canceled` and set `canceledAt`) | D-22, D-24             | Order appears in Firestore; cancel writes only those two fields | AC-02; rules tests               |
| T-15 | Pending detection: a listed order whose `metadata.hasPendingWrites` is true shows "Pending"                                                                                                     | D-22, AC-03            | Offline order shows Pending; online order shows Placed          | AC-03 device run                 |
| T-16 | Rejected write: when the write promise fails, remove the order from the list, restore the cart, show "We could not place this order. Try again."                                                | D-22                   | Rule-rejected order does not stay in the list                   | Test with a rule-rejected order  |
| T-17 | Checkout: one address text field, delivery note, simulated payment row with label, totals with "Demo prices" text, Place order                                                                  | D-10, D-13, R-07, R-08 | Empty address blocked; payment row shows "Simulation"           | Screen check                     |
| T-18 | Status screen: stage computed from `placedAt` (the prototype's `resolveOrderStage`), "Simulated" label, cancel only while stage 0 (before "Preparing")                                          | D-06, D-13, D-24       | Stage correct after reopen; cancel hidden after stage 0         | Unit test on stage math; manual  |
| T-19 | Orders tab: list, empty state, pending badge; tapping opens the status screen (which also shows items)                                                                                          | R-10, D-17             | Empty state shows "No orders yet" with a button                 | Screen check                     |
| T-20 | Local notification once when the computed stage reaches "Delivered"; remember notified ids in `localStorage`                                                                                    | R-13                   | One notification per order                                      | Device run                       |

### Phase 3: profile and polish

| ID   | Task                                                                                             | Trace        | Done when                            | Check                        |
| ---- | ------------------------------------------------------------------------------------------------ | ------------ | ------------------------------------ | ---------------------------- |
| T-21 | Profile: edit name and phone (writes `users/{uid}`), language, help page (static text), sign out | R-14, D-14   | Edits persist across restart         | Manual                       |
| T-22 | Touch targets at least 44 px; contrast check on the yellow button; reduced-motion respected      | UX spec      | Measured in browser devtools         | Devtools check, noted        |
| T-23 | Remove Tailwind if no utility class is used (grep first; remove the dependency only if unused)   | Minimum code | `package.json` smaller; build exit 0 | `pnpm run build` exit 0      |
| T-24 | Tests: order stage math, cart totals, i18n key parity (English and Amharic), rules tests         | AC-07, AC-09 | All pass                             | `pnpm test` and emulator run |

### Phase 4: Android and demo

| ID   | Task                                                                                   | Trace        | Done when                          | Check                                  |
| ---- | -------------------------------------------------------------------------------------- | ------------ | ---------------------------------- | -------------------------------------- |
| T-25 | `pnpm exec cap add android` (once); `pnpm run android:build`; APK produced             | R-17, AC-08  | Build exit 0; APK file present     | Build log and exit code                |
| T-26 | Device run: AC-01, AC-02, AC-03 (offline then online), AC-04, notification             | AC-08        | All pass on one device or emulator | Screenshots and short log per step     |
| T-27 | Demo checklist with screenshots; privacy notice text approved by you                   | AC-05, AC-06 | Checklist complete                 | Document in the release notes          |
| T-28 | Final format, typecheck, test, build exit codes; `git diff --stat` for the code budget | AC-09        | All exit 0                         | Command output pasted in release notes |

## Vertical slice first

Order: T-07 → T-08 → T-09 → T-10 → T-11 → T-13 → T-14 → T-17 → T-18. At the end of that sequence a customer signs in, places an order that reaches Firestore, and sees a simulated status with the Simulated label.

## Dependencies and blockers

- Phase 0 needs no Firebase and can start the moment you give the go-ahead.
- T-25 onwards needs the Android project to be added and needs a device or emulator.
- Team size, due date and format (D-20) block nothing in this list.

## Rollout notes

- One working branch; each phase lands as its own commit with the check results in the message body.
- No feature flags. The app is a demo build. Rollback is a git revert of the phase commit.
