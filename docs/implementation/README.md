# Gebeta v1 implementation package

Plan for the next version of Gebeta, a course demo for InTe3114 (Hawassa University). Written from the `Gebeta-web` repository. All recommendations were approved on 2026-11-30. **This package is the plan only; no application code has been written.**

## Reading order

1. [decisions.md](decisions.md): every approved decision, and the three open items (none blocks the plan).
2. [evidence-and-current-state.md](evidence-and-current-state.md): what the prototype really does, with commands and exit codes.
3. [prd.md](prd.md): scope, requirements, acceptance criteria.
4. [ux-spec.md](ux-spec.md): the 12 approved screens, labels, states and visual direction.
5. [user-flows.md](user-flows.md): customer flows, including offline and cancel.
6. [architecture.md](architecture.md) and [data-model.md](data-model.md): how it fits together.
7. [api-contracts.md](api-contracts.md) and [security-and-privacy.md](security-and-privacy.md): Firebase operations, rules, privacy.
8. [design-audit.md](design-audit.md): screen-by-screen review of the prototype.
9. [tech-stack.md](tech-stack.md): what is kept, added and rejected.
10. [testing-and-verification.md](testing-and-verification.md): how each requirement is proven.
11. [implementation-tasks.md](implementation-tasks.md): 28 ordered tasks in five phases, with the code budget.
12. [migration-and-release.md](migration-and-release.md): prototype to v1, local data, release checklist, rollback.

## Approved design in one paragraph

Customers sign in with email and password (Firebase Auth). They browse seven demo kitchens, build a bag for one kitchen, and check out with a typed address and a simulated payment row. Orders are written to Cloud Firestore with an id made on the device. If the phone is offline, Firestore's built-in cache keeps the order and the screen shows Pending. Status is computed on each device from the order time, labelled Simulated. Customers can cancel during the first 12 seconds; the security rule enforces the same window. Prices are computed on the device and marked as not checked by a server. Only English and Amharic are complete.

## Status

| Item                | Status                                                                            |
| ------------------- | --------------------------------------------------------------------------------- |
| Baseline            | `Gebeta-web` (approved)                                                           |
| Course rule         | Hybrid app accepted in writing (your statement; document not seen)                |
| Scope               | Course project; customers only; no real payments                                  |
| Implementation      | **Not started.** Waiting for your go-ahead                                        |
| Open (non-blocking) | D-20 team size, due dates, format; D-27 stage names; D-28 hosting; D-29 retention |

## Code budget (estimate)

About 185 lines added in three modules, plus about 120 lines of rules and rules tests, and about 2,000 lines of cut screens and helpers removed. Estimates; the real numbers come from `git diff --stat` at the end (T-28).

## Notes

- Personal values from the prototype's seed data are redacted in the evidence document.
- The Flutter project in `C:\Dev\gebeta` and the copy `C:\Dev\Gebeta-stage` are not used.
- Diagrams are Mermaid and render on GitHub.
