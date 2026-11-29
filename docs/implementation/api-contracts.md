# API contracts (Firebase equivalents)

Firebase replaces a REST API for v1 (D-19). Each operation below lists the SDK call the app makes, the document shape, the errors, and who may run it. A custom REST contract is not needed for v1; if the course later requires HTTP/JSON, the same fields map to these endpoints.

## Authentication

| Operation      | SDK call                                                                         | Request                     | Result   | Errors                                                                  | Who            |
| -------------- | -------------------------------------------------------------------------------- | --------------------------- | -------- | ----------------------------------------------------------------------- | -------------- |
| Sign up        | `createUserWithEmailAndPassword(auth, email, password)`                          | email, password (≥ 8 chars) | user uid | `auth/email-already-in-use`, `auth/weak-password`, `auth/invalid-email` | anyone         |
| Sign in        | `signInWithEmailAndPassword(auth, email, password)`                              | email, password             | user uid | `auth/invalid-credential`, `auth/too-many-requests`                     | anyone         |
| Sign out       | `signOut(auth)`                                                                  | none                        | none     | none                                                                    | signed-in user |
| Password reset | not in v1 (D-17). Would be `sendPasswordResetEmail(auth, email)` if added later. | —                           | —        | —                                                                       | —              |

Authentication required for everything except sign-up, sign-in and reset.

## Profile

| Operation      | SDK call                                           | Request                              | Result                            | Errors                                       | Who   |
| -------------- | -------------------------------------------------- | ------------------------------------ | --------------------------------- | -------------------------------------------- | ----- |
| Read profile   | `getDoc(doc(db, 'users', uid))`                    | none                                 | `{displayName, phone, createdAt}` | `permission-denied`                          | owner |
| Update profile | `setDoc(doc(db,'users',uid), {...}, {merge:true})` | displayName (1–80), phone (optional) | none                              | `permission-denied`, validation error in app | owner |

## Orders

| Operation                   | SDK call                                                                                               | Request                                         | Result            | Errors                                                        | Who                         |
| --------------------------- | ------------------------------------------------------------------------------------------------------ | ----------------------------------------------- | ----------------- | ------------------------------------------------------------- | --------------------------- |
| Place order                 | `setDoc(doc(db,'orders',orderId), order)`                                                              | full order (see [data-model.md](data-model.md)) | none; cache write | `permission-denied`, `unavailable` (offline → pending)        | owner (`customerId == uid`) |
| List my orders              | `onSnapshot(query(collection(db,'orders'), where('customerId','==',uid), orderBy('placedAt','desc')))` | none                                            | list of orders    | `permission-denied`                                           | owner                       |
| Read one order              | `getDoc(doc(db,'orders',orderId))`                                                                     | orderId                                         | order             | `permission-denied`, not found                                | owner                       |
| Cancel order                | `updateDoc(doc(db,'orders',orderId), {status:'canceled', canceledAt: serverTimestamp()})`              | orderId                                         | none              | `permission-denied` after the first 12 seconds (stage 0 only) | owner                       |
| ~~Simulated status change~~ | removed (D-24). Stage is computed on device from `placedAt`.                                           | none                                            | none              | none                                                          | none                        |

### Idempotency

- The client generates `orderId` before the first write and keeps it in memory and in the pending cache.
- Repeated writes to the same `orderId` overwrite the same document, so a retry after a dropped connection does not create a second order.
- The app must not generate a new id on retry.

### Order-placement rules enforced in security rules (summary; full rules in [security-and-privacy.md](security-and-privacy.md))

- `customerId` must equal the signed-in uid.
- `status` must be `placed` on create.
- `pricingVerified` must be `false` on create (honest flag, D-21).
- `paymentMethod` must be `simulated`.

## Catalogue

Bundled JSON in the app; no Firestore read. Shape:

```json
{
  "kitchens": [
    {
      "id": "demo-nami",
      "name": "Nami Kitchen",
      "label": "Demo kitchen",
      "cuisine": "Japanese",
      "deliveryFee": 0,
      "dishes": [
        {
          "id": "demo-nami-ramen",
          "name": "Ramen",
          "price": 450,
          "extras": [{ "name": "Egg", "price": 30 }]
        }
      ]
    }
  ]
}
```

## Errors shown to the user

| Code                     | Message key            | Action                           |
| ------------------------ | ---------------------- | -------------------------------- |
| network or `unavailable` | `error.offlinePending` | Keep order pending; show status. |
| `permission-denied`      | `error.notAllowed`     | Stop; ask to sign in again.      |
| validation (app)         | field-level text       | Block submit.                    |
| unknown                  | `error.generic`        | Keep cart; offer retry.          |

## Versioning

Each order has `schemaVersion: 1`. A future change increments the number; the app ignores unknown fields.
