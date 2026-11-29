# Data model

Firestore collections for v1. Example records use fake data only.

## Entities

| Collection         | Document id                                     | Owner        | Notes                                                    |
| ------------------ | ----------------------------------------------- | ------------ | -------------------------------------------------------- |
| `users/{uid}`      | Firebase Auth uid                               | the user     | Profile: `displayName`, `phone` (optional), `createdAt`. |
| `orders/{orderId}` | client-generated id `GB-` + random 8 characters | `customerId` | One order from one kitchen.                              |
| `kitchens`         | bundled JSON, not Firestore in v1               | none         | Demo catalogue (D-05).                                   |

## Order document (example)

```json
{
  "orderId": "GB-7KQ2M9XA",
  "customerId": "uid_example_123",
  "kitchenId": "demo-nami",
  "kitchenLabel": "Demo kitchen",
  "items": [
    {
      "dishId": "demo-nami-ramen",
      "name": "Ramen",
      "qty": 2,
      "unitPrice": 450,
      "choice": "Shoyu",
      "extras": ["Egg"],
      "note": ""
    }
  ],
  "subtotal": 900,
  "deliveryFee": 60,
  "serviceFee": 45,
  "tax": 135,
  "total": 1140,
  "pricingVerified": false,
  "deliveryAddressText": "Example Street 1, Addis Ababa",
  "deliveryNote": "Leave at the door",
  "paymentMethod": "simulated",
  "status": "placed",
  "placedAt": "2026-01-01T10:00:00Z",
  "clientCreatedAt": "2026-01-01T10:00:00Z",
  "canceledAt": null,
  "schemaVersion": 1
}
```

Note: all values are fake. Addresses must be free text the customer types; no real person's address appears in seed data.

## Status transitions

```mermaid
stateDiagram-v2
  [*] --> placed
  placed --> accepted: simulated timer
  accepted --> preparing: simulated timer
  preparing --> ready: simulated timer
  ready --> delivered: simulated timer
  placed --> canceled: customer, first 12 s only
```

| From                              | To        | Who                      | Rule                                                     |
| --------------------------------- | --------- | ------------------------ | -------------------------------------------------------- |
| (new)                             | placed    | customer app             | Created with `status: placed`.                           |
| placed                            | accepted  | simulated timer (client) | Labelled "Simulated" in UI.                              |
| accepted                          | preparing | simulated timer          | Same.                                                    |
| preparing                         | ready     | simulated timer          | Same. Cancel not allowed after stage 0 (D-13, approved). |
| ready                             | delivered | simulated timer          | Triggers local notification.                             |
| placed (stage 0 only, first 12 s) | canceled  | customer                 | Sets `canceledAt`. Rule enforces the 12 s window.        |

Approved (D-24): the stored `status` is only `placed` or `canceled`. Cancel is allowed only while the order is in stage 0 ("Order confirmed"), which the security rule enforces as `request.time < placedAt + 12 s` (the demo stage length). Stages `accepted`, `preparing`, `ready` and `delivered` are computed on every device from `placedAt` and the demo timer, and are labelled "Simulated". Nothing else is written. The diagram above describes the displayed stage, not a stored field. Stage names should match the prototype's five stages (confirmed, preparing, on the way, nearly there, delivered) or the design is updated in the UX spec; this is an open copy decision.

## Validation rules

| Field                 | Rule                                                                                                   |
| --------------------- | ------------------------------------------------------------------------------------------------------ |
| `items`               | 1 to 30 lines, each `qty` 1–20, `unitPrice` ≥ 0.                                                       |
| `total`               | Equals subtotal + fees + tax, rounded to 2 decimals (checked by client; not verified by server, D-21). |
| `deliveryAddressText` | 5–200 characters.                                                                                      |
| `deliveryNote`        | 0–200 characters.                                                                                      |
| `paymentMethod`       | Must be `simulated` in v1.                                                                             |
| `orderId`             | Matches `^GB-[A-Z0-9]{8}$`.                                                                            |
| `users.phone`         | Optional; if set, 9–15 digits and optional leading `+`.                                                |
| Password              | At least 8 characters (Firebase Auth enforces 6 minimum; app enforces 8).                              |

## Retention

- Orders kept for the demo period and deleted by the developer after the course ends. **Retention: DEFAULT 30 days after grading (D-29, open).**
- Account deletion: the app offers "Delete my data" as a later task; not required for v1 demo but tracked in [security-and-privacy.md](security-and-privacy.md).

## Ownership

Each order belongs to one `customerId`. No shared documents.

## Migration from current local state

Prototype data (`localStorage` key `gebeta.state.v1`, with legacy key `morsel.state.v1`):

| Field                                                    | Action                                                         |
| -------------------------------------------------------- | -------------------------------------------------------------- |
| Seed orders (`GB-2902`, `GB-2841`, `LT-1839`, `FF-1544`) | Discarded. Fake history must not become real.                  |
| Addresses, favourites, notices                           | Discarded (D-16, approved).                                    |
| Cart                                                     | Discarded at first sign-in, or kept for one session if simple. |
| Language                                                 | Kept as UI preference in `localStorage`.                       |
| Profile defaults                                         | Discarded; replaced by the user's own profile.                 |

Migration step, once: at sign-in, if the old key exists, delete it. Document this in the release notes.
