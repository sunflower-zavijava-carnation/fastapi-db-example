# Worked example

## Before

The draft skill found both races, but flagged the unfinished workflow (marked TODO) as a Major, cited positions in the diff as file line numbers, and missed that the install step fails because it pipes the installer to sh instead of bash.

## Changes to the skill

- Added a concurrency pass that checks for check-then-act, lock order and long-held locks, and describes every race as an interleaving.
- Made silent lost updates and deadlocks on money, inventory or quota paths Blockers.
- Added a CI mode: no praise or nits, TODO-marked code is a Question.
- Required real file:line citations and checking that commands work.
- Added a reference checklist for Dockerfiles and CI configs, used whenever a change touches them.

## After

Same diff, same model. Before: 7 findings (1 Blocker, 4 Major, 1 Minor, 1 Question). After the revision: 5 findings (2 Blocker, 1 Major, 2 Minor).

Findings from the revised skill:

- [Blocker] Quota consumption is a lost update and over-accepts under concurrency
- [Blocker] Transfer deadlocks on opposite-direction concurrency
- [Major] CI workflow has supply-chain and token-scope risks
- [Minor] Money integrity is enforced only at the schema layer; `int` can overflow
- [Minor] No automated regression test for the concurrency invariants
