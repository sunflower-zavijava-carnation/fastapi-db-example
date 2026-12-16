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

Same diff, same model. Before: 5 findings (2 Blocker, 2 Major, 1 Minor). After the revision: 4 findings (2 Blocker, 2 Major).

Findings from the revised skill:

- [Blocker] Quota consume is a non-atomic read-modify-write (lost updates)
- [Blocker] Transfer locks accounts in caller order (deadlock on money path)
- [Major] New code-review workflow executes an unpinned remote installer with default permissions
- [Major] No automated tests for new account/quota behavior
