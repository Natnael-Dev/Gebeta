# Security and privacy

This is a course demo with simulated payments and no real users. The controls below are what v1 must have, plus the gaps that remain by decision. No legal compliance is claimed.

## Threats relevant to v1

| Threat                               | Where                   | v1 control                                                                              | Residual risk                                |
| ------------------------------------ | ----------------------- | --------------------------------------------------------------------------------------- | -------------------------------------------- |
| Account takeover by weak password    | Sign-in                 | Firebase Auth; app requires 8+ characters                                               | Medium; no MFA                               |
| Reading another customer's orders    | Firestore               | Rules: `customerId == request.auth.uid`                                                 | Low if rules are tested                      |
| Forged order totals                  | Order write             | `pricingVerified: false` flag; no server check (D-21)                                   | High for real money; accepted for demo       |
| Fake order history shown as real     | UI                      | Seed history removed; "Simulated" labels                                                | Low                                          |
| Simulated payment mistaken for real  | Payment step            | Visible label; no card data stored                                                      | Low                                          |
| Card data leak                       | Payment form            | Card number, CVC never stored or sent; only brand and last 4 kept (prototype behaviour) | Low; keep the form only if it stays this way |
| Personal data in seed defaults       | Profile                 | Replace with placeholders (D-14)                                                        | Removed after task 2                         |
| Secrets in repo                      | Firebase config         | Firebase web config is public by design; no service account keys in repo                | Low; never commit admin keys                 |
| Malicious image URL                  | Media                   | `sanitizeMediaUrl` exists in prototype                                                  | Low                                          |
| Local data exposure on shared device | localStorage, IndexedDB | Sign-out clears cart and cache; no card data                                            | Medium                                       |
| Abuse: account spam                  | Sign-up                 | Firebase Auth rate limit; no captcha                                                    | Medium                                       |

## Access rules (Firestore security rules, summary)

```text
users/{uid}: read, write if request.auth.uid == uid
orders/{orderId}:
  create if signed in
    and request.resource.data.customerId == request.auth.uid
    and request.resource.data.status == 'placed'
    and request.resource.data.pricingVerified == false
    and request.resource.data.paymentMethod == 'simulated'
  read if resource.data.customerId == request.auth.uid
  update if resource.data.customerId == request.auth.uid
    and request.resource.data.status == 'canceled'
    and resource.data.status == 'placed'
    and request.time < resource.data.placedAt + duration.value(12, 's')
    and request.resource.data.diff(resource.data).affectedKeys().hasOnly(['status', 'canceledAt'])
  delete: denied
```

Rules must be written and tested in the emulator before any manual testing on a real project (see [testing-and-verification.md](testing-and-verification.md)). The rule text above is a summary, not the final file.

## Pricing (D-21)

- The client computes totals and writes them to the order.
- The order carries `pricingVerified: false`.
- The app shows "Demo totals, not checked by a server."
- Not acceptable for real payments. Revisit only if the Blaze plan or an own API is chosen later.

## Personal and location data

- Address is free text typed by the customer. No GPS is stored in v1.
- Phone number optional; never shown to other users (there are none).
- Profile name and email: only the user reads them.
- No analytics SDK in v1. If one is added later, document it here first.
- Logs: do not log email, phone or address to the console in release builds.

## Payment boundary

- v1 payment is a label and a flag (`paymentMethod: 'simulated'`).
- No card data is entered into any field that is sent to Firebase.
- If a real provider is added later: tokenisation on the provider's side; the app never handles raw card numbers.

## Secrets handling

- Firebase web config in code is public; that is normal for Firebase.
- Service account keys, Admin SDK credentials and provider secrets must never be committed.
- `.env*` stays git-ignored (current `.gitignore`).
- Before every push: scan staged files for key patterns (developer tool of choice; **UNVERIFIED** for this repo).

## Abuse controls

- Firebase Auth built-in rate limits on sign-in.
- Order write limited by rules to the user's own documents; cap on order size: 30 lines (see [data-model.md](data-model.md)).
- No captcha in v1; acceptable for a closed demo.

## Privacy notice

A short in-app text stating: this is a course demo; orders are simulated; data is stored in a Firebase project run by the developers; delete your account by asking the developer (manual until a delete feature exists). Wording to be approved by you. No legal compliance is asserted.

## Open security items

- Confirm rules tests pass (task S-02).
- Account deletion: manual by the developer for the demo (default; not in v1 code).
- Firebase project region and retention: region chosen at T-07; retention is D-29 (default 30 days after grading).
