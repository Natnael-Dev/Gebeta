# Decision log

Status key: **APPROVED** (binding), **OPEN** (no answer; does not block the plan unless marked), **DEFAULT** (a working assumption used in the documents, to be replaced if you say so).

Date of latest update: 2026-11-30. You approved all recommendations on that date. Evidence references are in [evidence-and-current-state.md](evidence-and-current-state.md).

## Approved decisions (binding)

| ID | Decision | Source |
|---|---|---|
| D-00 | Baseline repository: `Gebeta-web` (React 19, TypeScript, Vite, Capacitor 8). The Flutter app in `C:\Dev\gebeta` and the copy `Gebeta-stage` are out of scope. | Your answer 2026-11-29 |
| D-01 | Course rule: a hybrid app (Capacitor) is accepted by the lecturer in writing. You stated this; I have not seen the document. Keep it with the project files. | Your answer 2026-11-29 |
| D-02 | Platform: React + Capacitor app with Firebase as the backend. | Approved recommendation |
| D-03 | Purpose: course project only (InTe3114, group project + demo). Simulations allowed if labelled. No real payments, no real users. | Your answer 2026-11-29 |
| D-04 | Users in v1: customer only. | Your answer 2026-11-29 |
| D-05 | Restaurants: seven demo kitchens, each labelled "Demo kitchen". | Your answer 2026-11-29 |
| D-06 | Order status: computed on each device from the order time, using a labelled demo timer. Every status screen shows "Simulated". No seeded history. | Approved recommendation (D-24 applied) |
| D-07 | Offline checkout: order is accepted while offline and sent later. Implemented with Firestore's built-in offline cache only (see D-22). | Your answer 2026-11-29 |
| D-08 | Login: email and password through Firebase Auth. Google and Apple buttons removed in v1. | Your answer 2026-11-29 |
| D-09 | No phone OTP in v1. | Consequence of D-08, approved |
| D-10 | Payments: simulated, clearly labelled. No money is charged. Card number is never stored. | Your answer 2026-11-29 |
| D-11 | No courier location; order status is text and the demo timer. | Approved recommendation |
| D-12 | Hosting and cost: Firebase free (Spark) plan. No Cloud Functions, no SMS, no maps billing. | Approved recommendation |
| D-13 | Demo business values kept from the prototype and labelled as demo: delivery fee per kitchen (0–60 ETB), free delivery at 1000 ETB subtotal, service fee 5% capped at 150 ETB, VAT 15% shown as demo. BITE20 promo removed. Cancel only before the "preparing" stage. No refunds. One fixed list of delivery areas. Opening hours not modelled. | Approved recommendation |
| D-14 | Seeded personal profile data removed; profile starts empty with placeholders. | Approved recommendation |
| D-15 | Languages: English and Amharic complete. Oromo, Tigrinya, French and Arabic are labelled "not checked". | Your answer 2026-11-29 |
| D-16 | Prototype local data discarded at first sign-in. Seed orders never migrated. Language preference kept. | Approved recommendation |
| D-17 | Cut list for v1: onboarding slides, OTP, password reset screens, address map and search, saved address list, saved cards list, promo codes, favourites, Gebeta Club, reviews, support chat, voice call, report-issue, scheduling, notification toggles beyond one, separate payment screen. | Approved recommendation |
| D-18 | No map in v1. Address is typed as text. | Approved recommendation |
| D-19 | Backend: Firebase Auth (email and password), Cloud Firestore with offline persistence. Local notifications only. No FCM in v1. | Your answer 2026-11-29 |
| D-21 | Pricing: client-computed totals, stored with `pricingVerified: false`. Not verified by a server. Superseded in detail by D-23. | Your answer 2026-11-29 |
| D-22 | Offline submission option A: built-in Firestore cache only. Order uses a fixed id created on the device. UI reads `hasPendingWrites` to show "Pending". If the server rejects the write later, the order is removed and the cart restored with a message. No custom queue. | Your approval 2026-11-30 |
| D-23 | Price model option A: prices from the bundled menu on the device. Order stores lines, totals and `pricingVerified: false`. Rules check ownership, fixed status, payment label and bounds. Checkout says "Demo prices. Not checked by a server." | Your approval 2026-11-30 |
| D-24 | Simulated status stored only as `placedAt` and `canceledAt`. Stage computed on device. Only cancel is written. | Your approval 2026-11-30 |
| D-25 | Visual direction: keep the current warm paper palette, dark ink, single accent, and editorial headings. Remove decorative gradients and campaign imagery. Limit to two typefaces (Space Grotesk for headings and body labels, Noto Sans Ethiopic for Amharic). | Approved recommendation (visual page) |
| D-26 | Scope rule for code: reuse existing components, domain code and tests. Add only three new modules (Firebase setup, auth, orders). Delete cut screens rather than hiding them. No new libraries beyond Firebase. | Your instruction 2026-11-30 (minimum code) |

## Open (does not block the plan)

| ID | Question | Effect until answered |
|---|---|---|
| D-20 | Team size, due dates and submission format for the group project. | Planning is unaffected. Needed before the demo is booked and before the report is due. |
| D-27 | Stage names shown to the customer. Options: the prototype's names (Order confirmed, Preparing your food, On the way, Around the corner, Delivered) or the plan's names (Placed, Accepted, Preparing, Ready, Delivered). | DEFAULT: the prototype's five names, because they are already translated in all six languages. Change in one place if you pick differently. |
| D-28 | Hosting of the web build. | DEFAULT: Firebase Hosting on the same free plan. Confirm or name another static host. |
| D-29 | Retention of demo orders after grading. | DEFAULT: deleted 30 days after the grading date. Confirm the date when known. |

## Consequences in the documents

- Team size, due date and format are not planned around. They appear only in [migration-and-release.md](migration-and-release.md) as a pre-booking check.
- The minimum-code budget and task order are in [implementation-tasks.md](implementation-tasks.md).
- The review page you approved (visual screen review) is the basis for [ux-spec.md](ux-spec.md).

## Blocking summary

Nothing blocks the plan. Implementation waits only on your go-ahead, and the three open items above can be answered at any time.
