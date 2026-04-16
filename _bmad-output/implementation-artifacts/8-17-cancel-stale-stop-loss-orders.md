# Story 8.17: Cancel Stale Stop-Loss Orders on Trailing Stop Update

Status: ready-for-dev

## Story

As theRoad,
I want old stop-loss orders to be cancelled before a new trailing stop is placed,
So that stale SL orders don't accumulate on Hyperliquid and trigger unexpectedly.

## Problem

The Momentum strategy updates its trailing stop every 30 seconds when price moves favorably. Each `updateStopLoss` call in `position-manager.ts` places a **new** stop-loss trigger order on Hyperliquid via `setStopLoss()` in `contracts.ts` without cancelling the previous one. After ~22 minutes, 45+ stop-loss orders accumulate on the exchange. All are live and could trigger independently, causing unexpected position closes.

### Root Cause

- `setStopLoss()` calls `exchange.order()` with `grouping: "positionTpsl"` — this **adds** a new trigger order, it does NOT replace existing ones
- `updateStopLoss()` in position-manager only updates in-memory/DB stop price, never cancels the old exchange order
- The Hyperliquid SDK provides `exchange.cancel({ cancels: [{ a: assetIndex, o: orderId }] })` and `info.frontendOpenOrders({ user })` but neither is used

### Real-world incident (2026-04-09)

Momentum strategy with SOL + BTC accumulated ~45 open stop-loss orders on Hyperliquid within ~22 minutes of running.

## Background

### Current flow (broken)

1. Momentum iteration detects price moved up → calls `positionManager.updateStopLoss(id, newPrice)`
2. `updateStopLoss` calls `contractSetStopLoss()` → places NEW trigger order on exchange
3. Updates in-memory + DB stop price
4. Old trigger order remains active on exchange
5. Repeat every 30 seconds → orders accumulate

### Correct flow

1. Momentum iteration detects price moved up → calls `positionManager.updateStopLoss(id, newPrice)`
2. `updateStopLoss` queries `info.frontendOpenOrders()` for existing SL orders on the coin
3. Cancels found SL orders via `exchange.cancel()`
4. Places new SL order via `contractSetStopLoss()`
5. Updates in-memory + DB stop price
6. Only 1 SL order exists on exchange at any time

## Acceptance Criteria

1. **Given** a trailing stop update is triggered, **When** `updateStopLoss` is called, **Then** existing stop-loss orders for that coin are cancelled before the new one is placed.
2. **Given** cancellation of old SL orders fails, **When** the new SL is placed, **Then** it proceeds anyway (cancel failure is a warning, not a blocker).
3. **Given** the strategy runs for 30+ minutes with frequent trailing stop updates, **When** checking open orders on Hyperliquid, **Then** only 1 SL order per position exists (not accumulating).
4. **Given** all changes are made, **When** running `pnpm test`, **Then** all tests pass.

## Tasks / Subtasks

- [ ] Task 1: Add `cancelStopLossOrders` function to contracts.ts
  - [ ] 1.1 Add function that calls `info.frontendOpenOrders({ user: vaultAddress })`, filters for SL trigger orders on the target coin, and cancels them via `exchange.cancel()`
  - [ ] 1.2 Wrap in try/catch — cancellation failure logs warning but doesn't throw

- [ ] Task 2: Integrate cancel-before-set in position-manager.ts
  - [ ] 2.1 In `updateStopLoss` (line ~841), call `cancelStopLossOrders` before `contractSetStopLoss`
  - [ ] 2.2 In `openPosition` initial SL set (line ~164), add cancel-before-set for safety (handles reopened positions with lingering SL orders)
  - [ ] 2.3 Run `pnpm test` — all tests pass

## Dev Notes

### Key Files

- `src/server/blockchain/contracts.ts` — Add `cancelStopLossOrders` function using `info.frontendOpenOrders` + `exchange.cancel`
- `src/server/engine/position-manager.ts` — Call cancel before set in `updateStopLoss` (line ~841) and optionally in `openPosition` (line ~164)

### SDK APIs Available

- `info.frontendOpenOrders({ user: vaultAddress })` — returns all open orders including trigger orders
- `exchange.cancel({ cancels: [{ a: assetIndex, o: orderId }], vaultAddress })` — cancels specific orders by asset index + order ID

### Do NOT

- Do NOT skip the new SL placement if cancel fails — the new SL is more important than cleaning up old ones
- Do NOT change the trailing stop logic in momentum.ts — only the exchange order management needs fixing
- Do NOT change `setStopLoss` itself — it correctly places new orders, the issue is lack of cleanup
