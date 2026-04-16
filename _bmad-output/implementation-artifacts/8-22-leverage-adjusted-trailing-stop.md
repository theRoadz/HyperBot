# Story 8.22: Leverage-Adjusted Trailing Stop for Momentum Strategy

Status: done

## Story

As theRoad,
I want the momentum strategy's trailing stop to account for leverage,
So that the stop-loss distance is proportional to my margin risk, not just the raw price percentage.

## Problem

The trailing stop uses a fixed 3% price distance regardless of leverage. At 20x leverage, 3% price move = 60% margin swing. With BTC entry at 72,217 and price at 73,013 (+1.1%), the stop sits at 70,947 — $1,270 below entry. The stop can't reach breakeven until BTC hits ~$74,451 (+3.1% from entry).

### Root Cause

- `momentum.ts` calculates trailing stop as `peakPrice * (1 - trailingStopPct)` with `trailingStopPct = 0.03`
- No `leverage` parameter exists anywhere in the system — the entire codebase assumes 1x
- The 3% distance is hardcoded without accounting for the leverage multiplier set on Hyperliquid

### Real-world incident (2026-04-10)

BTC 20x Long: entry 72,217, current 73,013, stop at 70,947. Position is +19.8% on margin but stop would trigger a -34.8% margin loss. Stop never reached breakeven despite profitable position.

## Background

### Current formula (broken at leverage > 1x)

```
stopPrice = peakPrice * (1 - 0.03)    // 3% from peak, always
```

At 20x: 3% price move = 60% margin risk. Stop is meaninglessly far from current price.

### Corrected formula

```
effectiveTrailPct = trailingStopPct / leverage
stopPrice = peakPrice * (1 - effectiveTrailPct)
```

At 20x with 3% base: `0.03 / 20 = 0.15%`. At BTC $73,000, stop is ~$109 below peak (~3% margin risk).

## Acceptance Criteria

1. **Given** momentum mode starts with `leverage: 20` (default), **When** the trailing stop is calculated, **Then** the effective trailing distance is `trailingStopPct / leverage` (e.g., 0.03 / 20 = 0.15%).
2. **Given** momentum mode starts with `leverage: 1`, **When** the trailing stop is calculated, **Then** the effective trailing distance equals `trailingStopPct` unchanged (backward compatible).
3. **Given** a Long position with peak price 73,000 at 20x leverage, **When** the stop is calculated with 3% base trail, **Then** stop = `Math.floor(73000 * (1 - 0.0015))` = 72,890.
4. **Given** a position is opened at 20x leverage, **When** the initial stop-loss is set, **Then** it also uses the leverage-adjusted trailing percentage.
5. **Given** `leverage: 0` or `leverage: -1` is passed in config, **When** the constructor validates, **Then** it throws `invalidStrategyConfigError`.
6. **Given** no `leverage` is passed in config, **When** momentum starts, **Then** it defaults to 20.
7. **Given** all changes are made, **When** running `pnpm test`, **Then** all tests pass.

## Tasks / Subtasks

- [x] Task 1: Add `leverage` to `MomentumConfig` and constructor
  - [x] 1.1 Add `leverage: number` to `MomentumConfig` interface in `momentum.ts`
  - [x] 1.2 Add `const DEFAULT_LEVERAGE = 20` constant
  - [x] 1.3 Add validation in constructor: `leverage < 1` throws error
  - [x] 1.4 Store `leverage` in `this.config`

- [x] Task 2: Add `effectiveTrailPct` getter and apply to stop calculations
  - [x] 2.1 Add private getter: `get effectiveTrailPct() { return this.config.trailingStopPct / this.config.leverage; }`
  - [x] 2.2 Replace `this.config.trailingStopPct` with `this.effectiveTrailPct` in trailing stop update
  - [x] 2.3 Replace `this.config.trailingStopPct` with `this.effectiveTrailPct` in initial stop at entry

- [x] Task 3: Thread `leverage` through the config chain
  - [x] 3.1 Add `leverage?: number` to `StrategyDeps.config` in `strategy-registry.ts`
  - [x] 3.2 Pass `leverage: deps.config.leverage` in momentum factory (`momentum.ts`)
  - [x] 3.3 Add `leverage?: number` to `startMode` config param type in `engine/index.ts`
  - [x] 3.4 Pass `leverage: config.leverage` through in `engine/index.ts`

- [x] Task 4: Add `leverage` to the API layer
  - [x] 4.1 Add `leverage?: number` to start endpoint body type and schema in `api/mode.ts` (min: 1, max: 200)
  - [x] 4.2 Pass `leverage: request.body?.leverage` to `startMode()` call

- [x] Task 5: Add `leverage` to shared types
  - [x] 5.1 Add `leverage?: number` to `ModeConfig` in `shared/types.ts`

- [x] Task 6: Update tests
  - [x] 6.1 Add constructor test: rejects `leverage < 1`
  - [x] 6.2 Add constructor test: defaults to 20 when not provided
  - [x] 6.3 Update trailing stop tests to verify stop distance uses `trailingStopPct / leverage`
  - [x] 6.5 Add test: `leverage: 1` produces same behavior as original 3% trail

- [x] Task 7: Verify
  - [x] 7.1 `pnpm tsc --noEmit` — no type errors
  - [x] 7.2 `pnpm vitest run` — 816 tests pass across 39 files, 0 failures

## Dev Agent Record

### Changes Made
- Added `leverage: number` to `MomentumConfig` with `DEFAULT_LEVERAGE = 20`
- Added `effectiveTrailPct` private getter: `trailingStopPct / leverage`
- Replaced raw `trailingStopPct` with `effectiveTrailPct` in both trailing stop update and initial stop-loss calculation
- Threaded `leverage?` through `StrategyDeps` → `startMode()` → API endpoint
- Added `leverage?` to `ModeConfig` shared type
- Added 3 new tests (leverage validation, default, leverage=1 backward compat)
- Updated 2 existing trailing stop tests to use leverage-adjusted expected values

### Files Changed
- `src/server/engine/strategies/momentum.ts` — add leverage config, effectiveTrailPct getter, adjust stop calculations
- `src/server/engine/strategies/momentum.test.ts` — new leverage tests, update trailing stop tests
- `src/server/engine/strategy-registry.ts` — add leverage to StrategyDeps config type
- `src/server/engine/index.ts` — thread leverage through startMode
- `src/server/api/mode.ts` — add leverage to start endpoint
- `src/shared/types.ts` — add leverage to ModeConfig
