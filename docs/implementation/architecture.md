# Architecture

Scope: v1 customer app in [prd.md](prd.md). Decisions D-02, D-12, D-19, D-21 in [decisions.md](decisions.md).

## Components

```mermaid
flowchart LR
  subgraph Device[Phone or browser]
    UI[React screens] --> Store[Store hook useGebeta]
    Store --> Repo[Repositories]
    Repo --> Cache[(Firestore IndexedDB cache)]
    Store --> Local[(localStorage: UI prefs only)]
    Store --> Notif[Local notifications]
    Caps[Capacitor plugins] --- UI
  end
  Repo -->|HTTPS, Firebase SDK| Auth[Firebase Auth]
  Repo -->|HTTPS, Firebase SDK| FS[(Cloud Firestore)]
  Seed[Bundled demo kitchens JSON] --> UI
```

| Component                       | Responsibility                                                                                     |
| ------------------------------- | -------------------------------------------------------------------------------------------------- |
| React screens (`src/screens`)   | Render and collect input. No direct Firebase calls.                                                |
| Store (`src/store.ts`)          | Holds session, cart, orders in view; calls repositories. Split later to reduce its 1188-line size. |
| Domain (`src/domain`)           | Pure cart math, validation, order stage logic. Already tested.                                     |
| Auth repository                 | Wraps Firebase Auth.                                                                               |
| Order repository                | Writes orders with idempotency key; reads orders; cancels. Wraps Firestore.                        |
| Catalogue                       | Bundled seed kitchens and menus (demo). No network.                                                |
| Pending orders                  | Firestore offline cache only; UI reads `hasPendingWrites` (D-22 option 1). No custom queue.        |
| Native bridge (`src/native.ts`) | Haptics, notifications, back button, keyboard. Existing.                                           |

## Frontend and backend boundary

There is no custom backend. Firebase is the backend:

- The app calls only the Firebase SDK. No own server, no Cloud Functions (D-21).
- Security is enforced by Firestore security rules and Auth, not by app code. See [security-and-privacy.md](security-and-privacy.md).

## Data flow: place an order

```mermaid
sequenceDiagram
  participant U as Customer
  participant A as App
  participant C as Firestore cache
  participant S as Firestore server
  U->>A: Place order
  A->>A: Compute totals, create orderId and idempotencyKey
  A->>C: setDoc orders/{orderId} (pendingWrites)
  alt online
    C->>S: write
    S-->>A: ack, UI shows "Placed"
  else offline
    A-->>U: Shows "Pending, will send when online"
    C-->>S: write after reconnect
    S-->>A: ack, UI shows "Placed"
  end
```

Offline queue: Firestore's persistent local cache holds the write and retries it. Enable with `initializeFirestore(app, { localCache: persistentLocalCache({ tabManager: persistentMultipleTabManager() }) })` (checked against current Firebase JS SDK docs via Context7 on 2026-11-29). The app does not keep its own queue.

Idempotency: the order document id is generated on the device (`orderId`) and is the only write key, so a retried write overwrites the same document instead of creating a duplicate.

## Local storage

| Data                                | Where                                              | Why                                           |
| ----------------------------------- | -------------------------------------------------- | --------------------------------------------- |
| Orders, cart, addresses             | Firestore (with IndexedDB offline cache)           | Shared across devices; offline writes queued. |
| Session                             | Firebase Auth persistence (default local)          | Standard.                                     |
| UI preferences (language, last tab) | `localStorage`                                     | Small, not personal.                          |
| Prototype data `gebeta.state.v1`    | Read once for migration check, then ignored (D-16) | Discarded.                                    |

## Synchronisation

- Writes: Firestore SDK; retry is automatic.
- Reads: real-time listener on the signed-in customer's orders (`where customerId == uid`).
- Conflicts: only the customer writes their orders; cancel is a single field update allowed only while status is `placed` and within 12 seconds of `placedAt` (enforced in rules).

## Authentication

- Firebase Auth, email and password. Email verification is not required for the demo (default; confirm at T-11).
- Session restored on app start; signed-out users see the welcome and sign-in screens only.

## Authorization

- A signed-in user reads and writes only documents whose `customerId` equals their `uid`.
- Catalogue is public read-only (or bundled); no client writes to it.

## Notifications

- v1 uses local notifications only (existing `sendLocalNotification`), fired when the simulated status reaches "delivered".
- FCM push is **out of scope** for v1 (D-19 option allows it later).

## Maps

None in v1 (D-18). Address is free text.

## Payment boundary

Simulated only. The payment step is a UI component that writes `paymentMethod: "simulated"` and never receives card data. Card numbers are not sent or stored anywhere.

## Failure handling

| Failure                                  | Behaviour                                                         |
| ---------------------------------------- | ----------------------------------------------------------------- |
| No network at checkout                   | Order saved as pending in cache; UI shows pending.                |
| Firebase Auth error                      | Show error text; do not enter the app.                            |
| Firestore permission denied              | Show "Could not save order. Try again." and keep the cart.        |
| Simulated timer interrupted (app closed) | On next open, status recomputed from `placedAt` and elapsed time. |

## Deployment shape

- Web: static build (`vite build`) hosted on Firebase Hosting (D-28 default, free plan; limits **UNVERIFIED** until checked on the pricing page).
- Android: Capacitor wraps the same build; APK built from the `android/` folder added with `cap add android`.
- Firebase project: one project, dev and demo only. No production data.

## Diagram: screens to data

```mermaid
flowchart TD
  Sign[Sign in/up] --> Auth[Firebase Auth]
  Home[Kitchens and menu] --> Seed[Bundled seed]
  Cart[Cart] --> Local[Cart in memory + pending]
  Checkout[Checkout] --> Orders[(orders collection)]
  Track[Order status] --> Orders
  Profile[Profile] --> Users[(users/uid)]
```
