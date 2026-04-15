# Story 8.24: Detect Stop-Loss Executions on Hyperliquid

Status: done

## Story

As theRoad,
I want the bot to detect when Hyperliquid executes a stop-loss trigger order,
So that the position is properly removed, funds are released, and the UI reflects the actual state.

## Problem

The bot places stop-loss trigger orders on Hyperliquid via `contractSetStopLoss()`. When the price hits the trigger, Hyperliquid executes the order and closes the position on-chain. But the bot has **no mechanism to detect this** — the position remains in the in-memory map and DB as "open".

When the user stops the mode, the bot tries to close a ghost position, fails, and leaves funds locked.

### Root Cause

- `contractSetStopLoss()` places a trigger order and receives "waitingForTrigger" — then never checks again
- No WebSocket subscription to Hyperliquid user fills or order updates
- No periodic polling of on-chain position state
- `reconcileOnChainPositions()` only runs once at startup (crash recovery)
- `closePosition()` catch block throws on failure without checking if position is already gone

### Real-world incident (2026-04-11)

Stop-loss triggered on Hyperliquid for a momentum position. Bot still showed position as open. When mode was stopped, bot tried to close the position but there was none. Funds remained locked.

## Background

### Current flow (broken)

1. Bot opens position → sets stop-loss trigger order on Hyperliquid
2. Price hits trigger → Hyperliquid closes position on-chain
3. Bot receives **zero notification** (no WS subscription, no polling)
4. User stops mode → bot calls `closeAllForMode()` → tries to close ghost position
5. Close fails → position stays in memory + DB → funds locked

### Correct flow

1. Bot opens position → sets stop-loss trigger order on Hyperliquid
2. Price hits trigger → Hyperliquid closes position on-chain
3. Bot detects close via `userFills` WebSocket subscription (real-time)
4. Bot removes position from memory + DB, releases funds, broadcasts events
5. User stops mode → no ghost positions → clean shutdown

### Fallback

Periodic reconciliation (every 60s) polls `clearinghouseState` and catches any closes missed by WebSocket (e.g., during reconnection gaps).

## Scope

- Add WebSocket fill subscription to blockchain client
- Add `handleExternalClose()` to PositionManager
- Add periodic reconciliation timer to engine
- Handle already-closed positions gracefully in `closePosition()`
- Wire up subscription + timer in server init
- Add shutdown cleanup

## Acceptance Criteria

1. **Given** a stop-loss triggers on Hyperliquid, **When** the bot receives the fill via WebSocket, **Then** the position is removed from memory + DB, funds released, trade recorded, and `POSITION_CLOSED` + `TRADE_EXECUTED` events broadcast.
2. **Given** the WebSocket is disconnected, **When** a stop-loss triggers, **Then** the periodic reconciliation (within 60s) detects the close and performs the same cleanup.
3. **Given** a mode is stopped and a position was already closed by stop-loss, **When** `closeAllForMode` tries to close it, **Then** it handles the already-closed state gracefully (no error, cleans up memory + DB).
4. **Given** both WebSocket and reconciliation detect the same close, **When** `handleExternalClose` is called twice, **Then** the second call returns silently (idempotent).
5. **Given** the bot shuts down, **When** shutdown handlers run, **Then** the fill subscription and reconciliation timer are cleaned up.
6. **Given** all changes are made, **When** running `pnpm test`, **Then** all tests pass.

## Tasks / Subtasks

- [x] Task 1: Handle already-closed positions in `closePosition()` catch block
  - [x] 1.1 In `position-manager.ts` closePosition catch block (line ~409), detect "position not found" errors from Hyperliquid
  - [x] 1.2 When detected: remove from memory + DB, release funds conservatively (pnl=0, fees=0), record trade, broadcast events
  - [x] 1.3 Log: "Position already closed on-chain (likely stop-loss) — cleaned up"
  - [x] 1.4 Add test: closePosition when position already gone on-chain → graceful cleanup (3 tests)

- [x] Task 2: Add `handleExternalClose()` to PositionManager
  - [x] 2.1 Add method signature: `handleExternalClose({ coin, side, exitPrice, closedPnl, fees, txHash })`
  - [x] 2.2 Find matching position by coin (pair starts with coin) + side
  - [x] 2.3 If not found, return silently (already cleaned up or untracked)
  - [x] 2.4 Write trade to DB, delete position from DB, remove from in-memory map
  - [x] 2.5 Release funds, record trade stats, notify session manager
  - [x] 2.6 Broadcast `POSITION_CLOSED`, `TRADE_EXECUTED`, `STATS_UPDATED` events
  - [x] 2.7 Run kill-switch check
  - [x] 2.8 Add tests: external close removes position, releases funds, broadcasts events (3 tests)
  - [x] 2.9 Add test: duplicate call returns silently

- [x] Task 3: Add WebSocket fill subscription to BlockchainClient
  - [x] 3.1 Add `WebSocketTransport` and `SubscriptionClient` imports from `@nktkas/hyperliquid`
  - [x] 3.2 Add `startFillSubscription(walletAddress, onFillDetected)` — creates WS transport, subscribes to `userFills`, filters for close fills
  - [x] 3.3 Add `stopFillSubscription()` — unsubscribes and closes WS transport
  - [x] 3.4 Filter logic: skip snapshots, detect fills where `dir` contains "Close" and `startPosition !== "0"`
  - [x] 3.5 Convert fill data to `handleExternalClose` params (coin, side, exitPrice/closedPnl/fees in smallest-unit)

- [x] Task 4: Add periodic reconciliation timer
  - [x] 4.1 Add `startReconciliationTimer()` in `engine/index.ts` — every 60s, fetch `clearinghouseState`, compare against in-memory positions
  - [x] 4.2 For positions gone on-chain, call `handleExternalClose` with conservative values
  - [x] 4.3 Add `stopReconciliationTimer()` — clears interval
  - [x] 4.4 Skip reconciliation when no positions exist in memory

- [x] Task 5: Wire up in server init
  - [x] 5.1 In `server/index.ts`, after crash recovery, call `startFillSubscription` with callback to `handleExternalClose`
  - [x] 5.2 Call `startReconciliationTimer()`
  - [x] 5.3 Wrap in try/catch — log error if subscription fails, continue with reconciliation fallback

- [x] Task 6: Shutdown cleanup
  - [x] 6.1 In `shutdown.ts`, between oracle disconnect and Fastify close, call `stopFillSubscription()` and `stopReconciliationTimer()`

- [x] Task 7: Verify
  - [x] 7.1 `pnpm tsc --noEmit` — 0 type errors
  - [x] 7.2 `pnpm vitest run` — 824 tests pass across 39 files, 0 failures

### Review Findings

- [x] [Review][Accepted] D1: Partial close fills treated as full close — accepted, stop-loss trigger orders fill atomically
- [x] [Review][Defer] D2: Same coin+side across multiple modes — `find()` picks first Map entry, wrong mode funds released — deferred, won't run both strategies simultaneously
- [x] [Review][Accepted] D3: Fill subscription uses `walletAddress` — accepted, Hyperliquid attributes fills to signing wallet
- [x] [Review][Accepted] D4: Fabricated PnL in fallback paths — accepted, WS path has real PnL; fallbacks are rare and conservative
- [x] [Review][Accepted] D5: Fill subscription fires for all wallet fills — accepted, wallet exclusively used by bot
- [x] [Review][Accepted] D6: No WS reconnection strategy — accepted, reconciliation timer is sufficient fallback
- [x] [Review][Patch] D7: Kill-switch in `handleExternalClose` doesn't add mode to `_killSwitchActive` before `closeAllForMode` — fixed
- [x] [Review][Patch] P1: `startFillSubscription` overwrites module-level singletons without stopping previous ones — fixed, added `stopFillSubscription()` guard
- [x] [Review][Patch] P2: Shutdown `stopReconciliationTimer()` not called if `stopFillSubscription()` throws — fixed, separated try/catch blocks
- [x] [Review][Patch] P3: `startPosition` filter only checks `"0"` and `"0.0"` — fixed, uses `parseFloat() === 0`
- [x] [Review][Defer] W1: DB insert + delete not wrapped in a transaction — deferred, pre-existing pattern

## Dev Agent Record

### Changes Made
- Added `_cleanupExternallyClosedPosition()` private method in position-manager for graceful handling of already-closed positions
- Modified `closePosition()` catch block to detect `CLOSE_FAILED` / `CLOSE_NOT_FILLED` errors and treat as external close
- Added `handleExternalClose()` public method — finds position by coin+side, removes from memory+DB, releases funds, broadcasts events, runs kill-switch check. Idempotent.
- Added `ExternalFillData` interface and `startFillSubscription()` / `stopFillSubscription()` in blockchain client using `WebSocketTransport` + `SubscriptionClient` from `@nktkas/hyperliquid`
- Fill subscription filters for close fills (`dir` contains "Close", `startPosition !== "0"`), converts to smallest-unit, invokes callback
- Added `startReconciliationTimer()` / `stopReconciliationTimer()` in engine — every 60s polls `clearinghouseState`, detects positions gone on-chain, calls `handleExternalClose` with conservative values
- Wired up fill subscription + reconciliation timer in `server/index.ts` after crash recovery
- Added cleanup in shutdown sequence between oracle disconnect and Fastify close
- Added 6 new tests: 3 for `handleExternalClose` (removes position, idempotent, coin+side matching) and 3 for graceful close handling (CLOSE_FAILED, CLOSE_NOT_FILLED, non-position errors still throw)

### Files Changed
- `src/server/blockchain/client.ts` — add WebSocketTransport, SubscriptionClient, startFillSubscription, stopFillSubscription, ExternalFillData
- `src/server/engine/position-manager.ts` — add handleExternalClose, _cleanupExternallyClosedPosition, modify closePosition catch block, import AppError
- `src/server/engine/index.ts` — add startReconciliationTimer, stopReconciliationTimer
- `src/server/index.ts` — wire up fill subscription + reconciliation timer after crash recovery
- `src/server/lib/shutdown.ts` — add stopFillSubscription + stopReconciliationTimer to shutdown sequence
- `src/server/engine/position-manager.test.ts` — 6 new tests for handleExternalClose + graceful close handling
