# Design audit

Status: this is the audit of the **current prototype**. The approved changes for each screen are in [ux-spec.md](ux-spec.md) (2026-11-30).

Audit of the current React prototype (`Gebeta-web`) against the v1 scope. Evidence is in [evidence-and-current-state.md](evidence-and-current-state.md). Screen-level visual review on device was **limited**: one walk on a 375 px emulation (welcome, sign-in, home). Other screens are audited from code and need a visual pass.

Priority: P1 = blocks the demo or misleads the user; P2 = noticeable quality issue; P3 = polish.

## Screen-by-screen

| Screen                   | Purpose                   | Current problems (evidence)                                                                                  | Recommendation                                                                                 | Priority |
| ------------------------ | ------------------------- | ------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- | -------- |
| Splash                   | Brand intro               | Auto-advances after 900 ms (`AuthScreens.tsx:37`). Fine on native.                                           | Keep, shorten.                                                                                 | P3       |
| Welcome                  | Entry and language choice | Six language chips at small size; chips are tiny tap targets (about 28 px tall, seen in walk).               | Keep; enlarge chips to 44 px; keep only EN and AM visible for demo.                            | P2       |
| Onboarding slides        | Intro                     | Multi-step with fixed copy; no skip for returning users except replay.                                       | Remove for v1 or merge into welcome.                                                           | P2       |
| Sign in                  | Email and password        | Accepts any credentials (fake success). Social buttons do nothing.                                           | Real Firebase check; remove social buttons; keep Forgot password only if reset is implemented. | P1       |
| Sign up                  | Create account            | Creates nothing; goes to OTP.                                                                                | Real account; remove OTP.                                                                      | P1       |
| OTP                      | Code entry                | Any 4 digits accepted; copy says "quick demo verify".                                                        | Remove from v1.                                                                                | P1       |
| Reset password           | Set new password          | Shows success, changes nothing.                                                                              | Remove or implement with Firebase reset email.                                                 | P1       |
| Location (address setup) | Choose address            | Map and search exist; GPS optional.                                                                          | Text address only (D-18); remove map.                                                          | P2       |
| Home                     | Discovery                 | Hero campaign, cuisine chips, "The Gursha Edit" card, search. Dense; header text overlaps toast in the walk. | Keep list and search; remove campaign hero or make it a plain banner labelled demo.            | P2       |
| Explore                  | Filters and sort          | Filter sheet, sort and price; works locally.                                                                 | Keep basic filter (cuisine); drop price slider if it adds little.                              | P3       |
| Kitchen (restaurant)     | Menu                      | Demo content without label.                                                                                  | Add "Demo kitchen" label.                                                                      | P1       |
| Dish detail              | Customise and add         | Choice, extras, note, quantity; works.                                                                       | Keep.                                                                                          | P3       |
| Bag (cart)               | Review items              | Single-kitchen rule works.                                                                                   | Keep; show subtotal only until checkout.                                                       | P3       |
| Addresses / delivery     | Choose address and timing | Scheduled delivery and saved list.                                                                           | Reduce to one address text field; remove scheduling.                                           | P2       |
| Payments                 | Choose payment            | Wallet logos, card add form.                                                                                 | Keep one "Simulated payment" option with label.                                                | P2       |
| Checkout                 | Confirm order             | Totals; fine print says prices are in ETB. "Prototype" wording.                                              | Keep totals; add pricing note "not server-verified" (D-21) and simulation label.               | P1       |
| Confirmation             | Order placed              | Works with fake success.                                                                                     | Show "Pending" when offline.                                                                   | P1       |
| Tracking                 | Status                    | Stage list with timer. Hold-to-cancel.                                                                       | Keep timer; add "Simulated" label on every status; keep cancel.                                | P1       |
| Orders history           | List                      | Seeded fake orders present.                                                                                  | Remove seed; show real and pending orders only.                                                | P1       |
| Order detail             | Detail                    | Shows seeded items and ratings.                                                                              | Keep fields; remove rating for v1.                                                             | P2       |
| Favourites               | Saved items               | Two defaults.                                                                                                | Postpone.                                                                                      | P3       |
| Profile                  | Account                   | Pre-filled personal name, email, phone.                                                                      | Replace defaults (D-14).                                                                       | P1       |
| Saved addresses / cards  | Manage                    | Multi-address and card list.                                                                                 | Reduce to one address; keep simulated card list only if payment shows it.                      | P2       |
| Gebeta Club              | Loyalty                   | Derived tiers; no real points.                                                                               | Remove for v1.                                                                                 | P2       |
| Notifications settings   | Toggles                   | Toggles store preferences only.                                                                              | Keep order notification toggle; remove others.                                                 | P3       |
| Help and support chat    | Help                      | Canned replies; "simulated" hint.                                                                            | Replace with a static help page and a note; remove chat.                                       | P1       |
| Report issue             | Feedback                  | Form only; sends nothing.                                                                                    | Remove or label "not sent in demo".                                                            | P2       |

## Interaction and feedback

- Buttons with no effect: "Continue with Google", "Continue with Apple", "Forgot password" (success only), voice call (toast says simulated). **P1**.
- Success toasts shown for actions that do not reach a backend (password reset, report issue). **P1**.
- Hold-to-cancel is a good pattern; keep it.
- Haptic feedback on add to cart and order placement is good.

## Accessibility (code-level only)

- Inputs have `aria-label` in several places (search fields). Good.
- Tap targets: language chips are small (seen in walk); some icon buttons likely below 44 px (**UNVERIFIED** without a measurement pass).
- Contrast: cream background with dark text looks adequate in the walk; the yellow CTA on dark hero needs a contrast check (**UNVERIFIED**).
- Motion: animations exist (`motion.css`, 463 lines). A reduced-motion check is **UNVERIFIED**.

## Localisation

- Six languages, 484 keys each (parity checked). Visible quality **UNVERIFIED**.
- For v1 only English and Amharic are complete. Other four must show "not checked" (D-15).
- Arabic RTL is set in code (`dir: 'rtl'`). Layout not inspected.
- Mixed scripts in headings (for example "Food worth showing up for.") need checking in Amharic and Tigrinya.

## Visual system

- Typography: four families (Syne, Space Grotesk, IBM Plex Mono, Noto Sans Ethiopic). Four families is heavy for a demo; keep Space Grotesk for body, Syne for headings, Noto Sans Ethiopic for Amharic. Drop IBM Plex Mono unless used for prices only. **P2**.
- Colour: warm cream surface, dark ink, yellow accent, red gradients in hero. Keep; check 60-30-10 proportions in the audit pass.
- Spacing and grid: tokens in `src/styles/tokens.css`. Keep.
- Imagery: dish photos are stock-like and rights are **UNVERIFIED**. Replace with fictional or licensed images before release (P1 for a public release, P2 for the course).
- Icons: custom SVG set in `src/icons.tsx`; consistent. Keep.
- Performance: main chunk 319 kB (105 kB gzip); locale chunks 24–30 kB each; fonts loaded eagerly on welcome. Fine for a demo; consider lazy fonts later (P3).

## Assets

- Dish images duplicated between `dishes/` and `thumbs/` for each id. Verify which is used, then keep one set (P3).
- Brand SVGs: cbe, telebirr, visa, mastercard, google. Keep only those used on v1 screens.
- Docs images in `docs/assets/` are for the README only.

## What to preserve

- Editorial typography and warm palette.
- Hold-to-cancel interaction.
- Single-kitchen cart rule and its dialog.
- Strict form validation for card number, expiry and CVC (format and Luhn).
- Sanitised storage and clean state reducers in `src/domain`.
