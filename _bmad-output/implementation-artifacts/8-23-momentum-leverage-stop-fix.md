# Story 8.23: Leverage-Adjusted Trailing Stop with Env-Configurable Base Percentage

Status: done

## Story

As theRoad,
I want the momentum strategy's trailing stop to divide by the 20x leverage factor, with the base percentage configurable via `.env`,
So that the stop-loss distance is proportional to my margin risk and tunable without code changes.

## Problem

The trailing stop uses a fixed 3% price distance regardless of leverage. At 20x leverage, 3% price move = 60% margin swing. With BTC entry at 72,217 and price at 73,013 (+1.1%), the stop sits at 70,947 — $1,270 below entry. The stop can't reach breakeven until BTC hits ~$74,451 (+3.1% from entry).

### Root Cause

- `momentum.ts` calculates trailing stop as `peakPrice * (1 - trailingStopPct)` with `trailingStopPct = 0.03`
- No leverage factor is applied — the 3% distance is used raw
- At 20x, the stop is meaninglessly far from current price relative to margin

### Real-world incident (2026-04-10)

BTC 20x Long: entry 72,217, current 73,013, stop at 70,947. Position is +19.8% on margin but stop would trigger a -34.8% margin loss. Stop never reached breakeven despite profitable position.

## Background

### Current formula (broken at leverage > 1x)

```
stopPrice = peakPrice * (1 - 0.03)    // 3% from peak, always
```

At 20x: 3% price move = 60% margin risk.

### Corrected formula

```
DEFAULT_MOMENTUM_TRAILING_STOP_PCT = parseFloat(process.env.MOMENTUM_TRAILING_STOP_PCT || "0.05")
effectiveTrailPct = trailingStopPct / DEFAULT_LEVERAGE  // 0.05 / 20 = 0.0025
stopPrice = peakPrice * (1 - effectiveTrailPct)
```

At 20x with 5% base: 0.25% price trail = 5% margin risk. At BTC $73,000: stop ~$182 below peak.

## Scope

- **Momentum strategy only** — other strategies (grid, arbitrage, profit-hunter, volume-max) are not changed
- **Hardcoded leverage constant** (`DEFAULT_LEVERAGE = 20`)
- **Trailing stop base percentage configurable via `MOMENTUM_TRAILING_STOP_PCT` env var** (default 0.05)
- Full leverage-as-config is deferred (was Story 8-22, reverted)

## Acceptance Criteria

1. **Given** momentum mode is running at 20x leverage, **When** the trailing stop is calculated, **Then** the effective trailing distance is `trailingStopPct / 20` (e.g., 0.05 / 20 = 0.0025).
2. **Given** a Long position with peak price 73,000, **When** the stop is calculated with 5% base trail and leverage 20, **Then** stop = `Math.floor(73000 * (1 - 0.0025))` = 72,817.
3. **Given** a position is opened, **When** the initial stop-loss is set, **Then** it also uses the leverage-adjusted trailing percentage.
4. **Given** `MOMENTUM_TRAILING_STOP_PCT=0.08` is set in `.env`, **When** momentum starts, **Then** the base trailing stop is 8% (effective 0.4% at 20x).
5. **Given** no `MOMENTUM_TRAILING_STOP_PCT` is set in `.env`, **When** momentum starts, **Then** the default 5% base is used.
6. **Given** all changes are made, **When** running `pnpm test`, **Then** all tests pass.

## Tasks / Subtasks

- [x] Task 1: Add leverage constant and apply to stop calculations
  - [x] 1.1 Add `const DEFAULT_LEVERAGE = 20` in `momentum.ts`
  - [x] 1.2 Change `DEFAULT_MOMENTUM_TRAILING_STOP_PCT` from hardcoded `0.03` to `parseFloat(process.env.MOMENTUM_TRAILING_STOP_PCT || "0.05")`
  - [x] 1.3 Compute `effectiveTrailPct = trailingStopPct / DEFAULT_LEVERAGE` in trailing stop update
  - [x] 1.4 Compute `effectiveTrailPct = trailingStopPct / DEFAULT_LEVERAGE` in initial stop at entry

- [x] Task 2: Update .env.example
  - [x] 2.1 Add `MOMENTUM_TRAILING_STOP_PCT=0.05` with comment explaining leverage division

- [x] Task 3: Update tests
  - [x] 3.1 Update existing trailing stop tests to expect leverage-adjusted stop distances (0.05/20)

- [x] Task 4: Verify
  - [x] 4.1 `pnpm tsc --noEmit` — 0 type errors
  - [x] 4.2 `pnpm vitest run` — 813 tests pass across 39 files, 0 failures

### Review Findings

- [x] [Review][Decision] 0.15% trailing stop too tight at 20x — resolved: changed base from 0.03 to 0.05 (0.25% effective), made configurable via `MOMENTUM_TRAILING_STOP_PCT` env var
- [x] [Review][Patch] DRY — extracted `effectiveTrailPct` to a private getter [momentum.ts:51]
- [x] [Review][Patch] Added 2 tests for initial stop-loss with leverage-adjusted percentage (Long + Short) [momentum.test.ts]
- [x] [Review][Defer] Hardcoded leverage (20) may diverge from actual per-asset leverage on Hyperliquid — deferred, pre-existing (full leverage-as-config is Story 8-22 scope)
- [x] [Review][Defer→Fixed] No upper-bound validation on trailingStopPct relative to leverage — resolved: added constructor guard `trailingStopPct / DEFAULT_LEVERAGE >= 1` throws error
- [x] [Review][Defer→Fixed] Trailing stop re-initialization after restart uses current price, not entry price — resolved: peak initializes from `Math.max/min(price, entryPrice)` depending on side

## Dev Agent Record

### Changes Made
- Added `const DEFAULT_LEVERAGE = 20` constant in `momentum.ts`
- Changed `DEFAULT_TRAILING_STOP_PCT` from hardcoded `0.03` to `parseFloat(process.env.MOMENTUM_TRAILING_STOP_PCT || "0.05")`
- Added private getter `effectiveTrailPct` = `trailingStopPct / DEFAULT_LEVERAGE` (single source of truth)
- Both stop-loss calculations use `this.effectiveTrailPct`
- Added constructor validation: `trailingStopPct / leverage >= 1` throws error (prevents negative stop prices)
- Fixed trailing stop re-initialization: peak now uses `Math.max(price, entryPrice)` for Long / `Math.min(price, entryPrice)` for Short (prevents stale peak after restart)
- Added `MOMENTUM_TRAILING_STOP_PCT=0.05` to `.env.example`
- Updated 2 trailing stop tests to expect `0.05 / 20`
- Added 2 tests for initial stop-loss leverage-adjusted percentage (Long + Short)
- Added 1 test for trailingStopPct >= leverage rejection
- Added 2 tests for trailing stop re-initialization from entryPrice (Long + Short)

### Files Changed
- `src/server/engine/strategies/momentum.ts` — add DEFAULT_LEVERAGE, effectiveTrailPct getter, env-based trailing stop, upper-bound validation, entryPrice-based peak init
- `src/server/engine/strategies/momentum.test.ts` — update 2 tests, add 5 new tests
- `.env.example` — add MOMENTUM_TRAILING_STOP_PCT with documentation
