# Story 9-2: Remove Vault Address from Blockchain Layer

Status: todo

## Story

As theRoad,
I want all vaultAddress parameters removed from the blockchain layer,
So that orders execute directly on my account without any vault routing.

## Problem

The contracts layer still has optional `vaultAddress` params in all 3 order function interfaces and destructuring, even though they're unused (Story 8-21 made them optional and removed them from call sites). This dead code should be cleaned out for clarity.

## Acceptance Criteria

- [ ] AC-1: `vaultAddress?` removed from `OpenPositionParams`, `ClosePositionParams`, `SetStopLossParams` interfaces
- [ ] AC-2: `vaultAddress` removed from destructuring in all 3 functions
- [ ] AC-3: `{ vaultAddress }` options object removed from all 3 `exchange.order()` calls
- [ ] AC-4: Vault-related comments removed from `client.ts` BlockchainClient interface
- [ ] AC-5: Any `vaultAddress` in test params cleaned up
- [ ] AC-6: All existing tests pass

## Tasks

- [ ] 1. Remove `vaultAddress?` from 3 interfaces in `src/server/blockchain/contracts.ts`
  - [ ] 1.1 `OpenPositionParams` (line 113)
  - [ ] 1.2 `ClosePositionParams` (line 132)
  - [ ] 1.3 `SetStopLossParams` (line 149)
- [ ] 2. Remove `vaultAddress` from destructuring in 3 functions
  - [ ] 2.1 `openPosition` (line 202)
  - [ ] 2.2 `closePosition` (line 284)
  - [ ] 2.3 `setStopLoss` (line 350)
- [ ] 3. Remove `{ vaultAddress }` options from 3 `exchange.order()` calls
  - [ ] 3.1 `openPosition`: change `}, { vaultAddress })` → `})`  (line 237)
  - [ ] 3.2 `closePosition`: same pattern (line 311)
  - [ ] 3.3 `setStopLoss`: same pattern (line 379)
- [ ] 4. Remove vault comment from `src/server/blockchain/client.ts` BlockchainClient interface
- [ ] 5. Clean up any `vaultAddress` in `src/server/blockchain/contracts.test.ts`
- [ ] 6. Run full test suite — all tests must pass

## Files

- `src/server/blockchain/contracts.ts`
- `src/server/blockchain/client.ts`
- `src/server/blockchain/contracts.test.ts`

## Dev Agent Record

_To be filled during implementation._
