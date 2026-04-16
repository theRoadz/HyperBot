# Story 9-5: Rebrand Config, Env & Package

Status: todo

## Story

As theRoad,
I want the package name, env vars, and DB path renamed from ValBot to HypeBot,
So that the project identity is consistent throughout config and infrastructure.

## Acceptance Criteria

- [ ] AC-1: `package.json` name is `"hypebot"`
- [ ] AC-2: `.env.example` uses `HYPEBOT_DB_PATH`
- [ ] AC-3: DB module reads `HYPEBOT_DB_PATH` with fallback to `VALBOT_DB_PATH` for backward compat
- [ ] AC-4: Drizzle config uses same env var pattern
- [ ] AC-5: Vite config ignores both `hypebot.db*` and `valbot.db*`
- [ ] AC-6: `.gitignore` includes both DB name patterns
- [ ] AC-7: All test files use `HYPEBOT_DB_PATH`
- [ ] AC-8: Existing `.env` with `VALBOT_DB_PATH` still works
- [ ] AC-9: All existing tests pass

## Tasks

- [ ] 1. Update `package.json`: `"name": "valbot"` → `"name": "hypebot"`
- [ ] 2. Update `.env.example`: `VALBOT_DB_PATH=./valbot.db` → `HYPEBOT_DB_PATH=./hypebot.db`
- [ ] 3. Update `src/server/db/index.ts`
  - [ ] 3.1 Change env var to: `process.env.HYPEBOT_DB_PATH || process.env.VALBOT_DB_PATH || 'hypebot.db'`
  - [ ] 3.2 Update comment on line 7
- [ ] 4. Update `drizzle.config.ts` with same fallback pattern
- [ ] 5. Update `vite.config.ts`: add `hypebot.db*` to ignored patterns alongside `valbot.db*`
- [ ] 6. Update `.gitignore`: add `hypebot.db*` patterns
- [ ] 7. Update test files — change `process.env.VALBOT_DB_PATH` → `process.env.HYPEBOT_DB_PATH`
  - [ ] 7.1 `src/server/engine/fund-allocator.test.ts` line 19
  - [ ] 7.2 `src/server/engine/index.test.ts` line 59
  - [ ] 7.3 `src/server/engine/session-manager.test.ts` line 16
  - [ ] 7.4 `src/server/engine/position-manager.test.ts` line 47
  - [ ] 7.5 `src/server/api/trades.test.ts` line 18
  - [ ] 7.6 `src/server/db/index.test.ts` line 17
- [ ] 8. Run full test suite — all tests must pass
- [ ] 9. Run `pnpm build` — clean build

## Files

- `package.json`
- `.env.example`
- `src/server/db/index.ts`
- `drizzle.config.ts`
- `vite.config.ts`
- `.gitignore`
- `src/server/engine/fund-allocator.test.ts`
- `src/server/engine/index.test.ts`
- `src/server/engine/session-manager.test.ts`
- `src/server/engine/position-manager.test.ts`
- `src/server/api/trades.test.ts`
- `src/server/db/index.test.ts`

## Dev Agent Record

_To be filled during implementation._
