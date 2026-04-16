# Story 9-7: Update Project Context & Cleanup

Status: todo

## Story

As theRoad,
I want planning docs and ancillary files updated to reflect the HypeBot/Hyperliquid identity,
So that AI agents and future development use correct project context.

## Acceptance Criteria

- [ ] AC-1: `project-context.md` references direct Hyperliquid (no Valiant/FOGO)
- [ ] AC-2: Epic 9 added to `epics.md`
- [ ] AC-3: `browser-script.js` deprecated or deleted
- [ ] AC-4: `.gitignore` has both `valbot.db` and `hypebot.db` patterns

## Tasks

- [ ] 1. Update `_bmad-output/project-context.md`
  - [ ] 1.1 Replace "Valiant Perps" references with "Hyperliquid"
  - [ ] 1.2 Remove FOGO blockchain references
  - [ ] 1.3 Update project name to HypeBot
  - [ ] 1.4 Remove builder fee from API/blockchain rules
- [ ] 2. Add Epic 9 entry to `_bmad-output/planning-artifacts/epics.md`
- [ ] 3. Handle `browser-script.js`
  - [ ] 3.1 Add deprecation header comment OR delete file
- [ ] 4. Verify `.gitignore` has both DB name patterns

**Do NOT modify:** `_bmad-output/implementation-artifacts/*.md` (historical records of previous stories)

## Files

- `_bmad-output/project-context.md`
- `_bmad-output/planning-artifacts/epics.md`
- `browser-script.js`
- `.gitignore`

## Dev Agent Record

_To be filled during implementation._
