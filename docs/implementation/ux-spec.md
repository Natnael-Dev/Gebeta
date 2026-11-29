# UX specification (v1, approved)

Based on the visual review you approved (2026-11-30). Decisions referenced: [decisions.md](decisions.md).

## Navigation

Bottom tab bar with four tabs: **Home**, **Search**, **Orders**, **Profile**. The bag is a header icon with a count. Favourites is cut (D-17).

Full-screen flows: sign-in, sign-up, kitchen, checkout, order status. Sheets: the dish sheet and "Replace your bag?". Confirmation sheet: "Cancel this order?".

## Approved screen inventory (12 screens plus two sheets)

| #   | Screen            | Entry                         | Exits                                   | Data source                            |
| --- | ----------------- | ----------------------------- | --------------------------------------- | -------------------------------------- |
| 1   | Welcome           | first launch, signed out      | Sign up, Sign in                        | none                                   |
| 2   | Sign up           | Welcome                       | Home                                    | Firebase Auth; `users/{uid}`           |
| 3   | Sign in           | Welcome                       | Home                                    | Firebase Auth                          |
| 4   | Home              | tab; after sign-in            | Kitchen, Search, Bag                    | bundled menu                           |
| 5   | Search            | tab                           | Kitchen                                 | bundled menu                           |
| 6   | Kitchen           | Home, Search                  | Dish sheet, Bag                         | bundled menu                           |
| 7   | Bag               | header icon                   | Checkout, back                          | local state                            |
| 8   | Checkout          | Bag                           | Order status, back                      | local state; totals computed on device |
| 9   | Order status      | after Place order; Orders tab | Cancel (stage 0 only), back             | Firestore document, read live          |
| 10  | Orders            | tab                           | Order status                            | Firestore list (live), pending items   |
| 11  | Profile           | tab                           | Edit (inline), Language, Help, Sign out | `users/{uid}`                          |
| 12  | Help              | Profile                       | back                                    | bundled static text                    |
| S1  | Dish sheet        | Kitchen                       | Bag (added)                             | bundled menu                           |
| S2  | Replace your bag? | Kitchen (different kitchen)   | Replace, Keep                           | local state                            |

The approved simplification replaces about 18 prototype screens with these 12 screens and 2 sheets (D-17).

## Visual direction (D-25)

- Palette: warm paper background, dark ink, one accent (saffron). The accent is used for the primary button and the current stage. Colours are defined as tokens in one place.
- Type: Space Grotesk for headings and labels; the existing body face for running text; Noto Sans Ethiopic for Amharic. No third family.
- Decorative gradients and campaign imagery removed. Dish photos kept only if their licence is confirmed; otherwise a plain tile with the dish name.
- Touch targets at least 44 × 44 px.
- Text contrast at least 4.5:1 for body text.
- Respect reduced motion for tab and sheet animations.

## Labels (required wherever they apply)

| Label        | Where it appears                                        | Text (English)                           |
| ------------ | ------------------------------------------------------- | ---------------------------------------- |
| Simulated    | order status; payment row; help page footer             | "Simulated"                              |
| Demo kitchen | kitchen header; kitchen card; order card                | "Demo kitchen"                           |
| Demo prices  | checkout totals; order status totals                    | "Demo prices. Not checked by a server."  |
| Pending      | order in Orders list and on status screen while offline | "Pending: will send when you are online" |
| Not checked  | language picker for Oromo, Tigrinya, French, Arabic     | "Not checked yet"                        |

The Amharic text for each label is part of the key-parity check (T-24).

## Required states for every data screen

- **Loading:** a placeholder block of the same size as the content, within 300 ms. Never a blank screen.
- **Empty:** one sentence and one action. Orders: "No orders yet." with a button to browse kitchens.
- **Offline:** a banner "You are offline." Orders placed offline show Pending.
- **Error:** message from [api-contracts.md](api-contracts.md) with Try again.
- **Permission denied:** "Sign in again" action.
- **Success:** shown only after the server confirms, or after the simulated stage changes (with the Simulated label).

## Screen rules

**Sign up and sign in:** email and password fields; the error text appears under the field. No social buttons. "Forgot password" is not in v1.

**Home:** search field at the top; cuisine chips; kitchen cards. Each card shows the Demo kitchen label, delivery fee and typical time (from the bundled menu).

**Kitchen:** header with the Demo kitchen label; menu list. Tapping a dish opens the dish sheet with choice, extras, note and quantity.

**Bag:** one kitchen only. Adding from another kitchen opens "Replace your bag?". Shows subtotal and a Checkout button.

**Checkout:** one address text field (required, 5–200 characters); delivery note; payment row labelled Simulated with the text "No money is charged"; totals with "Demo prices"; Place order button.

**Order status:** order number; Simulated label; stage list (five names, D-27 default: the prototype's names, translated); a Pending line while offline; Cancel button shown only while in stage 0, with a confirmation sheet.

**Orders:** newest first; pending orders at the top with the Pending label; each row shows date, kitchen (Demo kitchen label), total and current stage.

**Profile:** name and phone fields (placeholders when empty; Save); Language (English, አማርኛ, and the other four marked Not checked yet); Help; Sign out with confirmation.

**Help:** static text: what the app does, that orders and payments are simulated, and how to contact the developer (text only; no links that rely on other apps).

## Content rules

- Write for the customer. Name things by what they are ("Your order", "Address"), not by the system ("Document", "Collection").
- Active voice on buttons: "Place order", "Cancel order", "Sign in".
- Errors say what went wrong and what to do next.
- Prices in ETB with the number. Fine print on checkout: "Prices in Ethiopian Birr. Demo prices, not checked by a server."
- Amharic copy must match the English meaning. No English fallback text inside an Amharic screen except brand names and the Demo label where no Amharic exists yet (flagged in T-24).

## What changed from the prototype

| Prototype                          | v1                                                 | Decision         |
| ---------------------------------- | -------------------------------------------------- | ---------------- |
| Any credentials sign in            | Firebase Auth                                      | D-08             |
| Social buttons, OTP, reset screens | removed                                            | D-08, D-09, D-17 |
| Seeded delivered orders            | removed                                            | D-16             |
| Campaign hero                      | removed or plain banner                            | D-25             |
| Address map and search             | one text field                                     | D-18             |
| Payments screen plus card form     | one simulated row in checkout                      | D-10             |
| Support chat and voice call        | static help                                        | D-17             |
| Gebeta Club, favourites, reviews   | removed                                            | D-17             |
| Six languages visible              | English and Amharic complete; others "not checked" | D-15             |

## Accessibility requirements

- Touch targets at least 44 × 44 px, including language chips.
- Contrast at least 4.5:1 for body text, 3:1 for large text; checked in devtools (T-22).
- Every icon-only button has an accessible name.
- Reduced motion honoured.
- Oromo, Tigrinya, French and Arabic can be selected but carry the "Not checked yet" label. Arabic's RTL layout is checked before release.
