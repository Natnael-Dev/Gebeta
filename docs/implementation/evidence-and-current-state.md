# Evidence and current state

Status: Phase 1 reconnaissance, written from code, command output and a browser walk on 2026-11-29.
Every claim below has a file reference or a command result. Anything else is marked **UNVERIFIED**.

## 1. Which codebase is "Gebeta"?

Two different projects share the name. This package uses the first one. Decision D-00 in [decisions.md](decisions.md) confirms it.

| Location                                        | What it is                                                                                                                                                                                                                   | Evidence                                     |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| `C:\Dev\Gebeta-web`                             | **React 19 + TypeScript + Vite 8 + Capacitor 8** food-delivery prototype. Git repo, branch `main`, HEAD `7deb56c`, working tree clean, origin `https://github.com/Natnael-Dev/Gebeta.git`. Matches the README and the brief. | `git remote -v`, `git log`, `package.json`   |
| `C:\Dev\Gebeta-stage`                           | Copy of `Gebeta-web` without `.git`. `diff -rq src` against `Gebeta-web/src` returned no differences. Duplicate state.                                                                                                       | `diff -rq` output empty                      |
| `C:\Dev\gebeta` (the session working directory) | **Flutter** app (`pubspec.yaml` name `gebeta`, `lib/`, `android/`, `ios/`, `web/`). Not a git repo. Not React, not Capacitor.                                                                                                | `pubspec.yaml`, `lib/main.dart`, `.metadata` |

Recommendation: treat `Gebeta-web` as the repository of record. The Flutter app is a separate prototype with a different stack and different seed content. See D-00.

## 2. Commands run and results

Working directory for all commands: `C:\Dev\Gebeta-web` unless stated.

| Command                                          | Exit          | Result                                                                                         |
| ------------------------------------------------ | ------------- | ---------------------------------------------------------------------------------------------- |
| `node -v`                                        | 0             | `v24.15.0` (matches `.mise.toml` node 24)                                                      |
| `pnpm -v`                                        | 0             | `12.21.0` (matches `packageManager`)                                                           |
| `pnpm run format:check` (`oxfmt --check .`)      | **0**         | "All matched files use the correct format", 52 files                                           |
| `pnpm run typecheck` (`tsc --noEmit`)            | **0**         | no output                                                                                      |
| `pnpm test` (`node --test tests/domain.test.ts`) | **0**         | 24 tests, 6 suites, 24 pass, 0 fail                                                            |
| `pnpm run build` (`vite build`)                  | **0**         | built in 811 ms; main chunk `index-*.js` 319.03 kB (gzip 104.98 kB); one chunk per locale      |
| `pnpm exec cap sync android`                     | **1**         | `[error] android platform has not been added yet.` The repo has no `android/` folder (see §6). |
| `pnpm exec vite preview --port 4173`             | 0 (server up) | HTTP 200 on `/`. Used for the browser walk in §5.                                              |
| `flutter analyze` in `C:\Dev\gebeta`             | **0**         | "No issues found! (ran in 79.5s)"                                                              |
| `flutter test` in `C:\Dev\gebeta`                | **0**         | "All tests passed!" (6 tests)                                                                  |

Not present in the repo, so not run: lint (no ESLint or equivalent script), end-to-end tests, UI component tests, Android build (`pnpm run android:build`), iOS build, accessibility audit tooling.

CI (`.github/workflows/ci.yml`) runs exactly: `format:check`, `typecheck`, `pnpm test`, `build`. It does not run `cap sync`, an Android build, or any browser test.

## 3. What the app does today

Screen types are defined in `src/domain/types.ts` (`Screen`, `TabId`). Routing is local state in `src/store.ts` (`useGebeta`), not a URL router.

Screens (from `Screen` type and `src/screens/*.tsx`):

- **Onboarding:** `splash`, `welcome`, `onboarding` (intro slides), `location` (address setup).
- **Auth (simulated):** `signup`, `login`, `forgot`, `otp`, `reset-password`.
- **Tabs:** `home`, `explore`, `orders`, `favorites`, `profile`.
- **Discovery and ordering:** `restaurant`, `food` (customisation), `cart`, `addresses`, `delivery`, `payments`, `checkout`, `confirmation`.
- **Tracking and history:** `tracking`, `completed`, `history`, `order-detail`.
- **Account:** `saved-addresses`, `saved-payments`, `notifications`, `settings`, `language`, `address-search`, `address-map`, `address-edit`, help, support chat, report-issue.
- **Sheets (bottom dialogs) in `src/screens/SheetHost.tsx`:** `filters`, `promo`, `instructions`, `contact`, `edit-profile`, `add-card`, and others.

## 4. Real, simulated, hard-coded, or broken

Legend: **Real** = works on-device or in the browser without a fake server. **Simulated** = the prototype fakes the outcome and says so in code or copy, or does not say so. **Hard-coded** = fixed content in code. **Broken** = behaves wrongly in a way I observed.

| #   | Area                                           | Status                                                                                                                                                                                                        | Evidence                                                                                                                                                                                                   |
| --- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Login                                          | **Simulated.** Any well-formed email and any password of 8+ characters signs in after a 160 ms delay. Greeting name is the stored default profile name, not the typed account.                                | `src/screens/AuthScreens.tsx:263-306`. Browser test (§5): `nobody@example.com` + 10-char password → "Welcome back, [default name]".                                                                        |
| 2   | Sign up                                        | **Simulated.** Creates no account. Stores name and email in local profile, then goes to OTP.                                                                                                                  | `AuthScreens.tsx:284-289`.                                                                                                                                                                                 |
| 3   | OTP verification                               | **Simulated.** Any 4 digits pass. Copy says so.                                                                                                                                                               | `AuthScreens.tsx:265-266`; `src/i18n.ts:509` ("Quick demo verify — enter any 4 digits.").                                                                                                                  |
| 4   | Forgot password / reset                        | **Simulated.** Shows success toast; no email, no change of credential.                                                                                                                                        | `AuthScreens.tsx:267-300`.                                                                                                                                                                                 |
| 5   | "Continue with Google" / "Continue with Apple" | **Fake success.** Button calls `handleSocial`, which only navigates. No OAuth.                                                                                                                                | `AuthScreens.tsx:335-341`, `:467-480`.                                                                                                                                                                     |
| 6   | Location / address                             | **Real** when the user grants GPS on native (Capacitor Geolocation) or the browser (`navigator.geolocation`). Address search and map use local data.                                                          | `src/native.ts` `getCurrentPosition`; `src/data.ts` `places` (9 fixed Addis Ababa addresses).                                                                                                              |
| 7   | Restaurants and dishes                         | **Hard-coded.** 7 kitchens and their menus in code. No partner onboarding.                                                                                                                                    | `src/data.ts:117-600` (`restaurants`: gursha, nami, luna, forno, field, smoke, petit).                                                                                                                     |
| 8   | Search, filters, sort                          | **Real** on local data.                                                                                                                                                                                       | `filterRestaurants` in `src/store.ts:185`.                                                                                                                                                                 |
| 9   | Cart                                           | **Real** on the client. Single-restaurant rule enforced.                                                                                                                                                      | `src/domain/cart.ts` `isCrossRestaurantCart`, `calculateTotals`; unit tests in `tests/domain.test.ts`.                                                                                                     |
| 10  | Pricing                                        | **Client-side only.** Delivery fee (restaurant fee, free over 1000 ETB), priority fee 60 ETB, service fee 5% capped at 150 ETB, VAT 15% on subtotal, promo `BITE20` = 20% capped at 300 ETB.                  | `src/domain/cart.ts:6-14`, `:60-100`. Nothing is verified by a server.                                                                                                                                     |
| 11  | Promo codes                                    | **Hard-coded.** Only `BITE20` exists.                                                                                                                                                                         | `src/domain/cart.ts` (`normalizedPromo === 'BITE20'`).                                                                                                                                                     |
| 12  | Place order                                    | **Local only.** Order id is `GB-` plus a random 4-digit number, checked for collision only against local orders. Total is computed in the browser and stored. No server, no payment.                          | `src/store.ts:792-833`.                                                                                                                                                                                    |
| 13  | Order status / tracking                        | **Simulated.** Each of 5 stages lasts 12 seconds (`STAGE_MS = 12000`). A 48-second order becomes "Delivered" automatically. Courier named "Dawit" in copy.                                                    | `src/domain/orders.ts:4` (`STAGE_MS`), `:11-18` (stage text), `:96-106` (`reconcileActiveOrders`); README line 53 and 178 state the same.                                                                  |
| 14  | Cancel order                                   | **Local only.** Cancel sets status to `canceled` in state; no restaurant or courier is informed. Hold-to-cancel gesture on tracking screen. Server-side rules do not exist.                                   | `src/store.ts:835-839`; `src/screens/TrackingScreens.tsx:193-304`.                                                                                                                                         |
| 15  | Reviews and rating                             | **Local only.** Rating saved on the order object. Average computed locally.                                                                                                                                   | `src/store.ts:850-868`; `src/domain/orders.ts:159` `computeAverageRating`.                                                                                                                                 |
| 16  | Loyalty ("Gebeta Club")                        | **Derived locally** from delivered-order count and a per-restaurant fee table. Tiers Silver/Gold/Platinum. No points ledger, no expiry, no server.                                                            | `src/domain/orders.ts:112-158`; `src/store.ts:131` (`RESTAURANT_FEE_BY_ID`).                                                                                                                               |
| 17  | Payment methods                                | **Simulated.** Card entry validates format, expiry and Luhn checksum locally (`isValidLuhn`). Only brand and last 4 are stored. Wallet entries (for example CBE Birr) are static defaults. No charge is made. | `src/domain/validation.ts:81-113`; `src/screens/SheetHost.tsx:87-109` (`addCard` stores label, detail, logo; not the number); `src/i18n.ts:250` ("Saved on this device only — no real charges are made."). |
| 18  | Checkout payment step                          | **Simulated.** Confirmation copy says "Prices in Ethiopian Birr; 15% VAT added at checkout." Nothing is charged.                                                                                              | `src/screens/OrderingScreens.tsx:477`; `src/i18n.ts:226`.                                                                                                                                                  |
| 19  | Live courier location                          | **Not implemented.** The "route" is an animated SVG driven by the stage timer.                                                                                                                                | `src/i18n.ts:524` ("Live delivery simulation — stages advance automatically."); `TrackingScreens.tsx`.                                                                                                     |
| 20  | Support chat                                   | **Simulated.** Canned replies by keyword after a fixed 1300 ms typing delay. Copy says "Simulated courier & support replies".                                                                                 | `src/store.ts:1004-1054` (`sendMessage`); `src/i18n.ts:414`.                                                                                                                                               |
| 21  | Voice call button                              | **Fake.** Toast says "Private voice relay simulated in this demo".                                                                                                                                            | `src/i18n.ts:518-519`.                                                                                                                                                                                     |
| 22  | Notifications                                  | **Local only.** Browser or native local notification when a tracked order reaches "delivered". No push server, no push token, no notifications from restaurants. Permission requested on first use.           | `src/store.ts:440-460`; `src/native.ts` `sendLocalNotification`.                                                                                                                                           |
| 23  | Favorites                                      | **Real** on device only. Defaults are two restaurants and two dishes.                                                                                                                                         | `src/store.ts` (`favR`, `favD` defaults `['luna','field']`, `['nami-ramen','forno-margherita']`).                                                                                                          |
| 24  | Language switch                                | **Real.** Six languages, lazy-loaded, RTL for Arabic.                                                                                                                                                         | `src/i18n.ts:10-17` (languages), `:633-680` (`loadLocale`); `src/store.ts:337-342`.                                                                                                                        |
| 25  | Profile and settings                           | **Real on device.** Profile is pre-filled with the developer's own personal data, an `example.com` address and a phone number (see §7).                                                                       | `src/domain/storage.ts:15-19` (`DEFAULT_PROFILE`).                                                                                                                                                         |
| 26  | Sign out                                       | **Local only.** Clears cart and onboarding flag. Orders and addresses remain in storage.                                                                                                                      | `src/store.ts:1056-1068`.                                                                                                                                                                                  |
| 27  | Back button (Android)                          | **Real** in native code: `backButton` listener routes to in-app history, else minimises.                                                                                                                      | `src/native.ts` `initNativeShell`.                                                                                                                                                                         |
| 28  | Haptics                                        | **Real** on native (Capacitor Haptics) and vibrate fallback on web.                                                                                                                                           | `src/native.ts` `triggerHaptic`.                                                                                                                                                                           |

Broken or misleading items observed:

- **"Welcome back, [default name]" on any login** (row 1). A returning user never sees their own name or data. This is a misleading success state.
- **Seeded orders look real.** Four "delivered" orders with fixed dates (`June 22`, `June 21`, `June 18`, `May 28`) are inserted for every new user, with ratings. `src/data.ts:667-705`. This is fake order history presented as real.
- **Seeded "live" data.** Default addresses are "Bole Atlas, Building 14" and "Kazanchis Business District" (`src/store.ts:78-95`). A new user can order to these without choosing a location.
- **Vague copy.** Several copy lines describe demo behaviour in English only: "Quick demo verify", "simulated here". Other languages were not checked for the same caveat (**UNVERIFIED**).
- **Persistence is per-device.** Data stays in one browser. A second device starts from seed data. This is expected for a prototype but must be stated to users if the app is shipped as is.

## 5. Browser walk (built app, `vite preview`, 375×812 mobile emulation)

Steps performed:

1. Opened `http://localhost:4173/`. The welcome screen rendered: language chips (EN, AM, OM, TI, FR, AR), hero image, "Get started", "I already have an account". Screenshot visible in the pane (not saved).
2. Clicked "I already have an account". Login form rendered with email, password, "Forgot password?", "Sign in", "Continue with Google", "Create account".
3. Entered `nobody@example.com` and a 10-character password (`wrongpass1`), clicked "Sign in". Result: toast "Welcome back, [default name]" and the Home screen with "Deliver to Bole Atlas, Building 14", a search field, cuisine chips, and "The Gursha Edit" hero card. No validation error appeared.
4. Network log after the walk: 22 requests, all to `http://localhost:4173/` (HTML, JS chunks, CSS, WOFF2 fonts, WEBP images). **No request left the origin.** There is no API, no auth server and no analytics call in the built app.

Not walked (**UNVERIFIED** in this pass): add-to-cart, checkout, placing an order, the 48-second tracking progression, cancellation, reviews, support chat, address search, card entry, and the five non-English locales. These were checked by code reading only. Next step: a scripted walk before the design audit is finalised.

## 6. Android / Capacitor

- `capacitor.config.ts`: `appId: app.gebeta.delivery`, `appName: Gebeta`, `webDir: dist`, optional `CAP_ANDROID_PATH`, Splash and SystemBars config.
- Installed Capacitor plugins (`package.json`): app, core, geolocation, haptics, keyboard, local-notifications, splash-screen. Also `@capacitor/android` and `@capacitor/cli` as dev dependencies.
- **There is no `android/` directory in the repository.** `cap sync android` fails with exit 1 (§2). README step `pnpm exec cap add android` must run first. The generated folder is not committed and `.gitignore` only excludes its build outputs.
- Local tooling exists on this machine: JDK 21 (`C:\Program Files\Eclipse Adoptium\jdk-21.0.12.101-hotspot`), Android SDK (`ANDROID_HOME=C:\Users\HP\AppData\Local\Android\Sdk`), `adb`. Not used in this pass.
- **UNVERIFIED:** whether `cap add android` + Gradle build succeeds, and whether the app runs on a device or emulator. This is the next verification to run.

## 7. Data and storage

- Storage key: `gebeta.state.v1` in `localStorage` (`src/domain/storage.ts:12`). Legacy key `morsel.state.v1` is migrated once (`storage.ts:472-490`).
- Write path: `useGebeta` debounces a full-state save by 250 ms and flushes on `pagehide` (`src/store.ts:385-402`).
- Read path: `loadPersistedState` → `sanitizePersistedState` (`storage.ts:383`). Unknown or malformed fields are dropped or defaulted. Good hygiene for a prototype.
- Persisted fields: onboarding flag, cart, favourites, promo, delivery note, addresses, payments, orders, profile (name, email, phone, avatar), notices, language.
- Not persisted: the card number, CVC and expiry typed into the add-card sheet (only brand, last 4 and expiry text are kept, `SheetHost.tsx:94-107`).
- **Personal data in defaults:** `DEFAULT_PROFILE` = name `[developer name]`, email `[developer email]`, phone `[developer phone]` (`storage.ts:15-19`). The default wallet detail shows a masked phone number (`store.ts:97-103`). These must be replaced with neutral placeholders before any release. Decision D-14.
- Image URLs from storage are checked by `sanitizeMediaUrl` (`storage.ts:126`). Good.
- No server storage, no IndexedDB, no secure storage. Nothing is encrypted at rest on the device.

## 8. Architecture and dependencies

- Frontend: React 19, `react-dom`, Vite 8, `@vitejs/plugin-react` 6, Tailwind CSS 4 (`@tailwindcss/vite`), TypeScript 5.7 (strict), `oxfmt` formatter.
- Fonts from `@fontsource`: Syne, Space Grotesk, IBM Plex Mono, Noto Sans Ethiopic.
- State: one custom hook `useGebeta` (`src/store.ts`, 1188 lines) exported through a context and read by every screen. No Redux or Zustand. This is the largest single maintenance risk in the repo.
- Screens: `src/screens/*.tsx` (about 4,560 lines in total). Shared UI: `src/ui.tsx` (944 lines), `src/icons.tsx`.
- Styles: `src/styles/*.css` (about 5,200 lines; `screens.css` 3,004 lines). Plain CSS with tokens in `tokens.css`. No CSS-in-JS.
- Lazy-loaded screen chunks (`AccountScreens`, `AuthScreens`, `HomeScreen`, ...) and lazy locales (Vite build output).
- Service worker: `public/sw.js`. README says it handles install and notification click, and does not cache assets offline (README line 179). **UNVERIFIED**: I did not read `sw.js` line by line.
- No backend, no environment variables required to run, no secrets in the repo (checked file list; `.env*` is git-ignored).
- Dependencies that matter for backend work: none of the libraries is an API client. Adding a backend means a new data layer behind `useGebeta`.

Test coverage: `tests/domain.test.ts` (768 lines, 24 tests) covers cart math, promo validation, cross-restaurant rule, order stage timing and similar pure functions in `src/domain/`. **No test covers any screen, the store's actions, the auth flow, persistence round-trips, or the 6 locales.** Coverage is good for pricing and poor for everything a user touches.

## 9. Assets, icons, fonts and translations

Inventory (from `find` on `src/assets`, `public`, `docs/assets`):

- **Dish and restaurant images:** 20 `dishes/*.webp` plus 20 `thumbs/*.webp` and 7 root `eth-*.webp` and `gebeta-campaign.webp`. Thumbnails are duplicated in both `dishes/` and `thumbs/` for the same dish IDs. `src/utils/image.ts` picks thumbs. Verify before cleanup (**UNVERIFIED**: no automatic check of which copy is used).
- **Brand logos:** 5 SVG (`cbe`, `google`, `mastercard`, `telebirr`, `visa`) in `src/assets/brands/`. Used by payment and sign-in UI (`src/data.ts` `brands`, `store.ts` `DEFAULT_PAYMENTS`). Apple sign-in uses the `apple` icon from `src/icons.tsx` (`SheetHost`/`AuthScreens`). Which logos appear on which screen: **UNVERIFIED** beyond the code references.
- **Icons:** hand-written SVG set in `src/icons.tsx` (319 lines). No icon font.
- **Public:** `favicon.png`, `icon-192.png`, `icon-512.png`, `manifest.webmanifest`, `robots.txt`, `llms.txt`.
- **Docs images:** `docs/assets/` holds 4 WEBP showcase images for the README (`hero-banner`, `showcase-*`). These are repo documentation, not app assets.
- **Fonts:** 4 families loaded from `src/styles/fonts.css` (132 lines) as self-hosted WOFF2 under `@fontsource`. Several weights are downloaded on the welcome screen (Space Grotesk 400/500/600/700, Syne 700/800, IBM Plex Mono 600, Noto Sans Ethiopic 600/800) (browser network log, §5).
- **Translations:** 6 languages, 484 keys each (`src/i18n.ts` English; `src/locales/am.ts`, `ar.ts`, `fr.ts`, `om.ts`, `ti.ts`). Key counts match, so no key is missing. **UNVERIFIED**: translation quality, grammar, and whether untranslated English leaks into screens. Arabic RTL layout not yet inspected.
- **Notable:** the seeded `Gursha House` hero uses a campaign image named `eth-campaign.webp`. Images of named dishes are stock-style photos. Rights for these images are **UNVERIFIED** and must be confirmed before a public release.

Flutter project (`C:\Dev\gebeta`) for comparison: 15 image assets under `assets/images/` (including `avatar_naty.png`, `driver_dawit.png`), fonts from `google_fonts`, MaterialIcons. Not compared file by file.

## 10. Flutter project (`C:\Dev\gebeta`), summary only

- `pubspec.yaml`: Flutter SDK `^3.13.7`, `google_fonts ^9`, `go_router ^18`, `cupertino_icons`. No storage, HTTP, or auth packages.
- `lib/` (about 11,700 lines in total with tests): `app/`, `core/` (state, theme, widgets), `data/` (models, seed), `features/` (auth, checkout, discovery, orders, profile, support, system).
- State is in memory (`lib/core/state/gebeta_state.dart`). A seed cart item is added at launch (lines 18-23). Restarting the app loses all data.
- Simulated behaviour in code: `placeSimulatedOrder()` labels orders "Just now (Simulated)" (`gebeta_state.dart:453-476`); the OTP screen says "simulated code: 4821" (`lib/features/auth/auth_screens.dart:707`); social buttons are labelled "(Demo)" (`auth_screens.dart:574-581`).
- Checks: `flutter analyze` exit 0, `flutter test` exit 0 (6 tests).
- Not reviewed screen by screen. Not run on device.

## 11. Course evidence (read from PDFs supplied in `C:\Users\HP\Downloads\38833FF26BA1D.UnigramPreview_g9c9v27vpyspw!App\`)

- **Course outline** (`Mobile Application Development - Course Outline.pdf`): Hawassa University, Institute of Technology, Faculty of Informatics, Department of Computer Science, 2019/2026 Academic Year Semester I, course **InTe3114 Mobile Application Development**, 3 CrHr / 5 ECTS. Description: "introduces mobile application development for the Android platform … using the Java programming language." Chapters: 1 Introduction (activities, UI components), 2 Notifications, menus, dialogs, localisation, 3 Google Maps and GPS, 4 Shared Preferences, files and SQLite, 5 Content Providers, 6 Web services, HTTP client, XML and JSON, 7 Services and foreground services, 8 Publishing. Assessment: Lab/participation 10%, Group assignment 10%, **Project 20%**, plus practical exam if any. The outline does not mention Capacitor, React, Flutter or any web-to-native wrapper.
- **Lecture 1** (`CH01_Mobile Application Development.pdf`, 100 pages): teaches Java and XML for Android (keyword counts: Java 18, XML 36, Activity 75). Lists the common mobile languages (Java/Kotlin, Swift, C#, Dart with Flutter, JavaScript/TypeScript with React Native) and hybrid frameworks ("Flutter, Ionic, React Native, Xamarin"). Capacitor is not named.
- **Lectures 2, 4, 5, 7** (`CH02`, `CH04`, `CH05`, `CH07`): notifications and intents, SQLite (keyword count 25), content providers, services. Text read; slides not viewed visually.
- **Lecture videos:** none found in the folder. The lecture content above is from PDF text. Spoken content of any video is **UNVERIFIED** (none supplied).
- **Demo:** the folder contains `MainActivity (G11_Demo).rar`. I did not open it because it is an untrusted archive and not needed for this phase. Its contents are **UNVERIFIED**.
- **Course relevance:** the course requires Android with Java and XML, SQLite, notifications, maps and GPS, HTTP/JSON, and a foreground service. The current web/Capacitor prototype does not meet "Java/XML" if the lecturer enforces it. See D-01 in [decisions.md](decisions.md). Lecturer's rules are **UNVERIFIED** until confirmed.

## 12. Findings that change the plan

1. The product is a **front-end prototype with no server**. Auth, orders, payments, tracking, notifications and chat are all local simulations (§4).
2. The prototype shows **fake success** in several places (login, social login, OTP, order history, "Delivered" after 48 s). These must not ship to real users.
3. There is **no Android project in the repo**. Building the Android app is not yet reproducible from the repo as it stands.
4. **Test coverage is domain-only.** Screens, store actions and persistence are untested.
5. The course requires **Java + Android XML** per the outline and Lecture 1. The React/Capacitor path may not satisfy the course. Decision needed.
6. The store is one 1188-line hook. Any backend integration will touch it first.
7. Defaults contain a **personal name, email and phone**. Replace before any sharing.
8. Duplicate project copies (`Gebeta-stage`, and a separate Flutter `gebeta`) raise the risk of working on the wrong code.

## 13. UNVERIFIED list

- Android build and run on device or emulator (not attempted; `cap add android` would create a new folder).
- Browser walk of checkout, tracking progression timing, cancel, reviews, chat, address map, card entry, favourites.
- Rendering of AM, OM, TI, FR and AR screens and RTL layout; translation quality.
- Behaviour of `public/sw.js`.
- Source and licence of images and logos.
- Accessibility (no screen-reader or contrast tool run).
- Lecturer's acceptance rules for Capacitor or other stacks.
- Contents of `MainActivity (G11_Demo).rar` and the supplied PDF slides' visual content.
- Lecture videos (none supplied).
