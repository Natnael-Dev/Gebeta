# Migration and release

Approved plan (2026-11-30). No feature flags (D-26): this is a demo build, and rollback is a git revert.

## From prototype to v1

| Step | Change                                                                                                                   | Data impact                                                    | Rollback                                                                                                   |
| ---- | ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| 1    | Phase 0 (T-01 to T-06): empty profile, no seed orders, cut screens removed, simulated labels, social and OTP removed     | Prototype local data is discarded at first sign-in (see below) | git revert of the phase commit                                                                             |
| 2    | Phase 1 (T-07 to T-11): Firebase project, `firebase.ts`, rules and rules tests, auth module wired to sign-in and sign-up | Accounts created in Firebase; no prototype data copied         | git revert; disable sign-in by reverting the auth commit                                                   |
| 3    | Phase 2 (T-12 to T-20): orders module, checkout, status screen, Orders tab, notification                                 | Orders written only to Firestore; none to local storage        | git revert of the phase commit; orders already written stay in Firestore and can be deleted in the console |
| 4    | Phase 3 (T-21 to T-24): profile, polish, Tailwind removal if unused, tests                                               | None                                                           | git revert                                                                                                 |
| 5    | Phase 4 (T-25 to T-28): Android project, APK, device run, demo checklist                                                 | None                                                           | Delete `android/` if the build breaks; the web build still works                                           |

## Local data handling (D-16)

- On the first signed-in launch, the app deletes `gebeta.state.v1` and `morsel.state.v1` from `localStorage`. This runs once; the code is removed in the next phase.
- The language preference is kept.
- Nothing is copied from the prototype to Firebase.

## Release checklist

- [ ] Phase 0 to 4 committed; each commit message lists its check results.
- [ ] Rules tests pass (emulator run, exit 0, counts recorded).
- [ ] `pnpm run format:check`, `typecheck`, `test`, `build` all exit 0.
- [ ] Android APK installed; AC-01, AC-02, AC-03, AC-04 and the notification pass on a device or emulator.
- [ ] Every simulated item carries its label (T-04 checklist).
- [ ] Demo kitchen labels visible.
- [ ] Privacy notice text (in Help) approved by you.
- [ ] Firebase project is a dev or demo project; no production data.
- [ ] `git diff --stat` recorded for the code-budget comparison.

## Before booking the demo (D-20)

Team size, due dates and submission format are needed before the demo is booked. They are not needed to build or verify the app.

## Feature rollout

- Demo build only. No public release.
- Sharing the APK with classmates or the lecturer is a separate action that needs your go-ahead.

## Rollback options

| Situation                       | Action                                                                               |
| ------------------------------- | ------------------------------------------------------------------------------------ |
| Firebase outage during the demo | Show the Pending state; explain the outage; the simulated timer still works offline. |
| Rules reject valid writes       | Revert `firebase/firestore.rules` to the last tested version (kept in git).          |
| Android build fails             | Demo in the browser; document the failure in the release notes.                      |
| Free-tier limit reached         | Stop writes in the console; demo the offline flow; say so on screen.                 |

## Known release blockers

1. Android project is not in the repository (T-25).
2. The lecturer's written approval for the hybrid app has been stated but not seen in the repository.
3. Firebase free-tier limits and current prices are **UNVERIFIED** (check before the demo).
4. Dish photos: licence **UNVERIFIED** (remove or confirm before the demo).
5. Amharic copy has not had a native-speaker review (**UNVERIFIED**).
6. Prices are not checked by a server (D-23). Labelled in the app; acceptable for the demo only.
7. Accessibility measurements (touch targets, contrast) are planned in T-22 but not yet measured.
