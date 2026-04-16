# Story 9-6: Rewrite README for Direct Hyperliquid

Status: todo

## Story

As theRoad,
I want the README rewritten to reflect direct Hyperliquid trading,
So that new users get correct setup instructions without Valiant/FOGO references.

## Dependencies

Stories 9-1 through 9-5 should be completed first so references are consistent.

## Acceptance Criteria

- [ ] AC-1: Title is "HypeBot"
- [ ] AC-2: Subtitle references Hyperliquid directly (no Valiant/FOGO)
- [ ] AC-3: Prerequisites reference Hyperliquid account (not Valiant)
- [ ] AC-4: Auth section describes Hyperliquid native API wallet generation
- [ ] AC-5: No builder fee env vars in documentation
- [ ] AC-6: Deployment section uses `hypebot` naming
- [ ] AC-7: Zero occurrences of "Valiant", "FOGO", "ValBot", "valbot", "BUILDER" in README
- [ ] AC-8: Browser extraction script reference removed

## Tasks

- [ ] 1. Update title and subtitle
  - [ ] 1.1 "ValBot" → "HypeBot"
  - [ ] 1.2 Remove Valiant Perps / FOGOChain from subtitle
- [ ] 2. Update prerequisites
  - [ ] 2.1 "Valiant Perps account" → "Hyperliquid account"
- [ ] 3. Rewrite auth section
  - [ ] 3.1 Replace Valiant browser extraction with Hyperliquid API wallet instructions
  - [ ] 3.2 Steps: app.hyperliquid.xyz → Settings → API → Generate API wallet
  - [ ] 3.3 Copy private key → SESSION_KEY, master wallet → WALLET
- [ ] 4. Update env var table
  - [ ] 4.1 Remove BUILDER_ADDRESS and BUILDER_FEE_RATE rows
  - [ ] 4.2 Update VALBOT_DB_PATH → HYPEBOT_DB_PATH
  - [ ] 4.3 Update SESSION_KEY description
- [ ] 5. Update deployment section
  - [ ] 5.1 `valbot` → `hypebot` in service names, paths, user accounts
  - [ ] 5.2 Remove builder env vars from example .env
- [ ] 6. Remove browser-script.js reference
- [ ] 7. Review entire file for any remaining Valiant/FOGO/ValBot references

## Files

- `README.md`

## Dev Agent Record

_To be filled during implementation._
