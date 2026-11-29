# Tech stack

## Current stack (verified in repo)

| Part         | Version                                                                                         | Purpose                          | Keep?                                   |
| ------------ | ----------------------------------------------------------------------------------------------- | -------------------------------- | --------------------------------------- |
| React        | 19                                                                                              | UI                               | Keep                                    |
| TypeScript   | 5.7 strict                                                                                      | Types                            | Keep                                    |
| Vite         | 8                                                                                               | Build and dev server             | Keep                                    |
| Tailwind CSS | 4 (`@tailwindcss/vite`)                                                                         | Installed; screens use plain CSS | Review: either use it or remove it (P3) |
| Capacitor    | 8 (core, app, geolocation, haptics, keyboard, local-notifications, splash-screen, android, cli) | Native shell                     | Keep                                    |
| @fontsource  | Syne, Space Grotesk, IBM Plex Mono, Noto Sans Ethiopic                                          | Self-hosted fonts                | Keep, drop Plex Mono unless needed      |
| oxfmt        | 0.76                                                                                            | Formatting                       | Keep                                    |
| pnpm         | 12.21                                                                                           | Package manager                  | Keep                                    |
| Node         | 24                                                                                              | Runtime                          | Keep                                    |

## Recommended additions

| Part                                                                    | Purpose                        | Why                                                              | Cost                                     |
| ----------------------------------------------------------------------- | ------------------------------ | ---------------------------------------------------------------- | ---------------------------------------- |
| Firebase JS SDK (`firebase/app`, `firebase/auth`, `firebase/firestore`) | Auth, Firestore, offline cache | Decision D-19; verified API for offline persistence via Context7 | Free plan (Spark); limits **UNVERIFIED** |
| Firebase Emulator (dev tool, via `firebase-tools`)                      | Rules tests (T-10)             | The only way to test rules locally; no app dependency            | Dev only, not shipped                    |

Not added (D-26, minimum code): Vitest, Playwright, Testing Library, a state library, a router. The existing `node --test` runner covers the domain code; the emulator covers rules; the device checklist covers the rest.

## Rejected or deferred

| Option                            | Decision        | Reason                                                                                                                                |
| --------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Native Java/XML Android app       | Rejected for v1 | D-01: lecturer accepts hybrid in writing (user statement). Would discard the existing UI.                                             |
| Flutter app in `C:\Dev\gebeta`    | Rejected        | Different codebase; no storage; not the baseline (D-00).                                                                              |
| Own REST API (Spring or Node)     | Rejected for v1 | Firebase covers auth and data; no course-required HTTP endpoint beyond the Firestore SDK. Revisit if the course insists on HTTP/JSON. |
| Cloud Functions                   | Rejected        | Needs Blaze billing (D-21).                                                                                                           |
| Google Maps SDK                   | Rejected for v1 | Billing and key setup; no map in scope (D-18).                                                                                        |
| Phone OTP provider                | Rejected for v1 | Cost per SMS; D-08.                                                                                                                   |
| Redux or Zustand                  | Rejected        | One store hook is enough for the scope; refactor the existing hook into services instead.                                             |
| Firebase Cloud Messaging          | Deferred        | Local notifications suffice for the simulated status (D-19).                                                                          |
| Payment SDKs (Telebirr, CBE Birr) | Rejected for v1 | D-10 simulated payments.                                                                                                              |

## Cost and maintenance

- Firebase free plan: no monthly fee within limits. Exceeding limits stops writes; check the pricing page before the demo (**UNVERIFIED**).
- Capacitor: one more platform to maintain (Android Gradle project appears after `cap add android`).
- Keeping the React stack means the course demo runs in the browser as well as on Android: a strength for grading.

## Course alignment

| Course topic (outline)                          | Covered by                                                                                                          |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| UI design, components                           | React screens; Capacitor shell                                                                                      |
| Data storage (SharedPreferences, files, SQLite) | Firestore offline cache (IndexedDB); localStorage for UI preferences. SQLite is **not** used; say so in the report. |
| Integrating with cloud services                 | Firebase Auth and Firestore                                                                                         |
| HTTP/JSON, web services                         | Firestore SDK (HTTPS). Not a hand-written HTTP client.                                                              |
| Notifications                                   | Local notifications (Capacitor)                                                                                     |
| Maps, GPS                                       | GPS not needed in v1; Capacitor Geolocation exists but unused in v1 (may remove)                                    |
| Services                                        | Not used in v1 (foreground service not needed)                                                                      |
| Testing                                         | Unit (node test), rules (emulator), device checklist                                                                |
| Publishing                                      | Capacitor Android build (APK)                                                                                       |

Gaps against the outline, to report honestly: SQLite, foreground service, and hand-written HTTP/JSON are not in v1. Add one of them only if the lecturer requires it.

## Required versus optional

- **Required:** React, TypeScript, Vite, Capacitor (Android build), Firebase Auth and Firestore (D-19).
- **Removed if unused:** Tailwind (T-23 checks by grep).
- **Not in v1:** FCM, Playwright, Vitest.
