# Story 9-1: Remove Builder Fee from Blockchain Layer

Status: todo

## Story

As theRoad,
I want all builder fee code removed from the blockchain layer,
So that trades execute directly on Hyperliquid with only the standard taker fee (0.045%), saving ~0.038% per trade.

## Problem

The bot currently includes a Valiant builder parameter (`builder: { b: "0x751d...", f: 38 }`) on every order call, which attributes volume to Valiant and charges an extra 0.038% fee. Since we're switching to direct Hyperliquid trading, this needs to be stripped out entirely.

## Acceptance Criteria

- [ ] AC-1: All builder fee config code removed from `contracts.ts` (env var loading, validation, constants)
- [ ] AC-2: `builder: BUILDER_FEE` removed from all 3 order calls (`openPosition`, `closePosition`, `setStopLoss`)
- [ ] AC-3: Fee estimation in `closePosition` uses only `TAKER_FEE_RATE` (no `BUILDER_FEE_DECIMAL`)
- [ ] AC-4: Fill subscription fee calc in `client.ts` uses only `fill.fee` (no `builderFee` addition)
- [ ] AC-5: Builder fee tests deleted from `contracts.test.ts`
- [ ] AC-6: `BUILDER_ADDRESS` and `BUILDER_FEE_RATE` removed from `.env.example`
- [ ] AC-7: `TAKER_FEE_RATE` remains at 0.00045 (correct Hyperliquid base tier rate)
- [ ] AC-8: All existing tests pass

## Tasks

- [ ] 1. Remove builder fee config block from `src/server/blockchain/contracts.ts` (lines 22-46)
  - [ ] 1.1 Delete `BUILDER_ADDRESS`, `BUILDER_FEE_RATE_RAW`, `BUILDER_FEE_RATE_UNITS` constants
  - [ ] 1.2 Delete validation warning `if` blocks
  - [ ] 1.3 Delete `BUILDER_FEE` and `BUILDER_FEE_DECIMAL` constants
  - [ ] 1.4 Delete builder fee info log
- [ ] 2. Remove `builder: BUILDER_FEE` from 3 order calls in `contracts.ts`
  - [ ] 2.1 `openPosition` (line 236)
  - [ ] 2.2 `closePosition` (line 310)
  - [ ] 2.3 `setStopLoss` (line 378)
- [ ] 3. Fix fee estimation in `closePosition` (line 335)
  - [ ] 3.1 Change `(TAKER_FEE_RATE + BUILDER_FEE_DECIMAL)` to `TAKER_FEE_RATE`
  - [ ] 3.2 Update comment on line 333 to remove builder fee reference
- [ ] 4. Simplify fill fee calc in `src/server/blockchain/client.ts` (line 407)
  - [ ] 4.1 Change to `const totalFee = Math.abs(parseFloat(fill.fee));`
  - [ ] 4.2 Update comment on line 406
- [ ] 5. Delete builder fee test block from `src/server/blockchain/contracts.test.ts` (lines 359-528)
- [ ] 6. Remove builder config from `.env.example` (lines 6-9)
- [ ] 7. Run full test suite — all tests must pass

## Files

- `src/server/blockchain/contracts.ts`
- `src/server/blockchain/client.ts`
- `src/server/blockchain/contracts.test.ts`
- `.env.example`

## Dev Agent Record

_To be filled during implementation._
