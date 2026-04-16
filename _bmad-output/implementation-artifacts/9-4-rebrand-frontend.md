# Story 9-4: Rebrand Frontend & Shared Code

Status: todo

## Story

As theRoad,
I want all "ValBot" references replaced with "HypeBot" in the frontend and shared code,
So that the app branding matches the new direct Hyperliquid identity.

## Acceptance Criteria

- [ ] AC-1: Browser tab title shows "HypeBot"
- [ ] AC-2: Dashboard header shows "HypeBot"
- [ ] AC-3: `ValBotStore` renamed to `HypeBotStore` in store code
- [ ] AC-4: All test assertions updated to match new branding
- [ ] AC-5: CSS and shared code comments updated
- [ ] AC-6: Zero grep hits for `ValBot|valbot` in `src/`
- [ ] AC-7: All existing tests pass

## Tasks

- [ ] 1. Update `index.html` line 6: `<title>ValBot</title>` → `<title>HypeBot</title>`
- [ ] 2. Update `src/client/components/top-bar.tsx` line 69: `"ValBot"` → `"HypeBot"`
- [ ] 3. Update test assertions
  - [ ] 3.1 `src/client/components/top-bar.test.tsx` lines 24, 26
  - [ ] 3.2 `src/client/app.test.tsx` line 57
- [ ] 4. Rename store interface in `src/client/store/index.ts`
  - [ ] 4.1 `ValBotStore` → `HypeBotStore` (lines 30, 62, 102)
- [ ] 5. Update `src/client/store/index.test.ts` line 13: describe block name
- [ ] 6. Update CSS comments in `src/client/index.css` lines 26, 68
- [ ] 7. Update shared code comments
  - [ ] 7.1 `src/shared/types.ts` line 1
  - [ ] 7.2 `src/shared/events.ts` line 1
- [ ] 8. Run full test suite — all tests must pass

## Files

- `index.html`
- `src/client/components/top-bar.tsx`
- `src/client/components/top-bar.test.tsx`
- `src/client/app.test.tsx`
- `src/client/store/index.ts`
- `src/client/store/index.test.ts`
- `src/client/index.css`
- `src/shared/types.ts`
- `src/shared/events.ts`

## Dev Agent Record

_To be filled during implementation._
