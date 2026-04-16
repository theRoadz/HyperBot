# Story 9-3: Rebrand Error Messages and Auth Flow

Status: todo

## Story

As theRoad,
I want all error messages referencing Valiant Perps updated to reference Hyperliquid,
So that users get correct guidance for direct Hyperliquid API wallet setup.

## Problem

Four error resolution strings in `errors.ts` reference "Valiant Perps" browser extraction flow. Users trading directly on Hyperliquid need instructions for Hyperliquid's native API wallet generation instead.

## Acceptance Criteria

- [ ] AC-1: `sessionKeyExpiredError` message and resolution updated to reference Hyperliquid API wallet
- [ ] AC-2: `sessionKeyInvalidError` resolution updated to reference Hyperliquid
- [ ] AC-3: `walletAddressInvalidError` resolution updated — no Valiant reference
- [ ] AC-4: `walletAddressMissingError` resolution updated — no Valiant reference
- [ ] AC-5: Zero grep hits for `Valiant|valiant` in `src/server/lib/errors.ts`
- [ ] AC-6: All existing tests pass

## Tasks

- [ ] 1. Update `sessionKeyExpiredError` in `src/server/lib/errors.ts`
  - [ ] 1.1 Line 30 message: "re-extract from browser console" → "generate new API wallet from Hyperliquid"
  - [ ] 1.2 Line 32 resolution: Replace Valiant browser extraction with Hyperliquid API wallet steps
- [ ] 2. Update `sessionKeyInvalidError` resolution (line 43)
  - [ ] 2.1 "Re-extract from Valiant browser console" → "Re-generate from Hyperliquid API wallet settings"
- [ ] 3. Update `walletAddressInvalidError` resolution (line 195)
  - [ ] 3.1 "master wallet from Valiant" → "your Hyperliquid master wallet address"
- [ ] 4. Update `walletAddressMissingError` resolution (line 493)
  - [ ] 4.1 "master wallet address from Valiant" → "your master wallet address"
- [ ] 5. Run full test suite — all tests must pass

## Files

- `src/server/lib/errors.ts`

## Dev Agent Record

_To be filled during implementation._
