# NOW: fut-assistant

_Updated 2026-12-06. Rewrite this file; don't append to it. Git keeps the history. Each section holds at most 5 items. Update it in the same commit as the work. This repo is public: never put account, login or personal details here. Hard rules and verified Web App facts are in `CLAUDE.md`._

## Now
- Nothing in progress. `main` is the only branch, and 37 tests pass.

## Next
- Verify on the real Web App: brick SBCs (fewer than 11 spots), the "Rare" requirement, loan skipping, favourites.
- The solver is a randomized search and can miss a valid squad by a chemistry point or two (seen on "3 Leagues & 2 Nations"). Try more restarts or an exact pass for small cases.

## Recent (last 5 landed on `main`)
- 2026-11-22 `075c249`: PR #7, clearer panel (says what's open, answers "can I finish this?" first).
- 2026-11-21 `67ab5fb`: names the SBC whose draft holds kept-out cards; plurals; footer; docs.
- 2026-11-21 `ca8e03e`: panel fixes from the first live look.
- 2026-11-21 `627237e`: CLAUDE.md cleanup after the PR #4 merge.
- 2026-11-15 `6666c06`: PR #6, active-squad setting.
