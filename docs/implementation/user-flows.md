# User flows

Customer role only (D-04). Current prototype flows are marked **(prototype)**. Proposed v1 flows are marked **(v1)**.

## Flow 1: first launch and sign-up (v1)

```mermaid
flowchart LR
  S[Splash] --> W[Welcome]
  W --> Sign[Sign up]
  W --> Login[Sign in]
  Sign --> Verify{Valid email and password?}
  Verify -- no --> Sign
  Verify -- yes --> Create[Firebase creates account]
  Create --> Addr[Enter delivery address text]
  Login --> Auth{Firebase accepts?}
  Auth -- no --> Err[Show error, stay]
  Auth -- yes --> Home
  Addr --> Home[Home]
```

Prototype difference **(prototype)**: sign-in accepts any email and any 8+ character password; OTP accepts any 4 digits; social buttons only navigate. v1 removes OTP and social buttons (D-08, D-09).

## Flow 2: browse, customise, add to cart (v1)

Home → kitchen card → kitchen menu → dish detail (choice, extras, note, quantity) → Add to bag. If the bag holds another kitchen: dialog "Replace your bag?" with Cancel and Replace. Cart badge updates.

Prototype already has this flow **(prototype)**; the cross-kitchen dialog exists (`src/domain/cart.ts`, `isCrossRestaurantCart`).

## Flow 3: checkout and place order (v1)

```mermaid
flowchart TD
  Cart --> Checkout[Checkout: address text, note, totals]
  Checkout --> Pay[Payment step: labelled Simulation]
  Pay --> Confirm{Online?}
  Confirm -- yes --> Write[Write order]
  Confirm -- no --> Pending[Firestore cache holds the write; UI shows Pending]
  Pending --> Back[Connection returns]
  Back --> Write
  Write --> Placed[Confirmation screen]
  Placed --> Track[Order status, labelled Simulated]
```

Errors:

- Empty address: field error, no submit.
- Totals changed after cart edit: totals recomputed before submit.
- Permission denied on write: stays on checkout, cart kept, message shown.

## Flow 4: simulated status and cancel (v1)

Order placed → status screen shows stage list with "Simulated" label → timer advances stages → at "ready" then "delivered" a local notification appears (if permitted).

Cancel: available only in stage 0 ("Order confirmed"), that is, in the first 12 seconds. The security rule enforces the same limit. Confirmation dialog: "Cancel this order?" with Keep and Cancel order. After cancel the status shows "Canceled" and no further timer runs.

Prototype difference **(prototype)**: tracking uses a 12-second stage timer and seeded past orders look real. v1 keeps the timer, labels it, and removes seeded history (D-06).

## Flow 5: order history and detail (v1)

Orders tab → list (newest first, from Firestore, plus pending orders at the top with "Pending" badge) → order detail (items, totals, status, "Simulated" label, Cancel if allowed).

Empty state: "No orders yet. Find a kitchen to start." with a button to Home.

## Flow 6: profile and language (v1)

Profile → edit name and phone (validation, Save) → Sign out (confirmation). Language picker lists six languages; English and Amharic are marked complete; the other four show "Not checked yet" (D-15).

## Offline and recovery paths (v1)

| Situation                     | What the user sees                                         | Recovery                |
| ----------------------------- | ---------------------------------------------------------- | ----------------------- |
| Offline on home               | Catalogue still works (bundled). Banner "You are offline". | None needed.            |
| Offline at checkout           | Order shows "Pending, will send when online".              | Automatic on reconnect. |
| App killed with pending order | On next open, pending order listed with "Pending".         | Automatic on reconnect. |
| Sign-in fails offline         | "Check your connection and try again."                     | Retry.                  |
| Permission denied             | "Could not save. Sign in again."                           | Sign in.                |

## Notifications (v1)

- Permission requested the first time an order is placed (not at launch).
- If denied: order still works; Profile shows "Notifications off" with a link to settings.

## Removed flows (prototype only)

Voice call, support chat with canned replies, promo code entry, loyalty tiers, reviews with star rating on seeded orders, address map search, scheduled delivery. These are cut from v1 (D-17, proposed; confirm).
