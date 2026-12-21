# Code health plan — Wordle Clone

Date: 2026-12-21

Status: **planned**

Summary: Solid React/Vite/Convex app with real tests, ESLint (`js.recommended` includes `no-empty`), depcheck, and a CI gate that lints, tests and builds before deploy. Main gaps: ~45 catch blocks around localStorage/cache that silently ignore failures, `localStorage` helpers repeated in ~10 files despite a `useLocalStorage` hook, CI jobs only on push (PR previews only build), and a stale `@sito/ui ^0.4.1`. No TODOs, no flag-param functions. Repo is on branch `new-main` with foreign uncommitted changes (`CLAUDE.md`, `docs/sito-ui-migration.md`, `.claude/`): left untouched.

## Top gaps

1. Silent catches: `catch {}` that ignores or returns a default in `src/domain/wordle/daily.ts:102,129,143,174,201,248,262,293`, `storage.ts:83,105,117,146`, `challenges/tracker.ts:58,70,90`, `currentModeStorage.ts:16,28`, `api/dailyWord/DailyWordClient.ts:60,66`, `layouts/View/utils.ts` (10 catch blocks). Most are comment-only (`// Ignore ...`), which `no-empty` allows. A failed game-state save would not tell the player.
2. `.catch(() => undefined)` on async work: `providers/Player/PlayerProvider.tsx:777,799,842,850`, `hooks/useWordle/useWordle.ts:249`, `views/Profile/hooks/useProfileController/useProfileController.ts:61`. Player sync / profile refresh failures are invisible.
3. Repeated storage read/write/clear try-catch pattern in `domain/wordle/{storage,daily,currentModeStorage}.ts`, `domain/challenges/tracker.ts`, `utils/words.ts`, `i18n/index.ts`, `layouts/View/utils.ts`, `views/Play/hooks/*/utils.ts`, while `hooks/useLocalStorage/useLocalStorage.ts` exists. jscpd (no tests/i18n): 23 clones, 1.85% of lines; with tests 104 clones, 4.16%.
4. CI coverage uneven: `deploy-pages.yml` has lint/test/build jobs but only on `push`; `firebase-hosting-pull-request.yml:85` runs `npm ci && npm run build` only (no lint or tests on PRs). Actions pinned at `checkout@v4`, `setup-node@v4`, `upload-pages-artifact@v3`, `deploy-pages@v4`, `FirebaseExtended/action-hosting-deploy@v0` (older than checkout v7/setup-node v6 used in cast-nd-free; not deprecated).
5. Stale UI dep: `@sito/ui ^0.4.1` (`package.json:34`); migration notes in `docs/sito-ui-migration.md` (has foreign edits, not read).
6. No `engines` field in `package.json`; Node only in `.nvmrc` (22.12.0) and README. Agent docs duplicated: `CLAUDE.md` (73 lines) and `AGENTS.md` (59 lines) overlap; `README.md` is 277 lines with env vars listed in two places.

## Checklist

| #   | Check                      | Status  | Evidence                                                                                                                                                  | Fix                                                                                   |
| --- | -------------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| 1   | TODO/FIXME without ticket  | OK      | 0 real TODO/FIXME/HACK in `src`, `convex`, `scripts`; `XXXX` hits are test words in `utils/checker.test.ts`                                              | Add rule so it stays 0                                                                |
| 2   | Wrong abstraction (flags)  | OK      | No function with 2+ boolean params; no `true, false` call sites in `src`                                                                                  | None                                                                                  |
| 3   | Duplicated helpers         | Partial | Storage try/catch pattern in ~10 files (see gap 3); `useLocalStorage` hook exists; audio reuses `sito-sound-provider` (`providers/Sound/soundTemplate.ts:1`) | One `safeStorage` module (get/set/remove with JSON + report); keep hook for React use |
| 4   | Silent fake success        | Partial | Gaps 1-2; `?? []` only once, `views/Scoreboard/hooks/useScoreboardController.ts:30` (can look like "empty scoreboard" while loading/error). Mocks only in `src/test/utils.tsx` | Report storage failures via one helper (`console.warn` + optional toast); handle scoreboard error state |
| 5   | Lint guard                 | Partial | `eslint.config.js`: `js.configs.recommended` (`no-empty` on; comment-only blocks pass), tseslint recommended, react-hooks, i18n literal rules. No `--max-warnings 0` (`lint-eslint` = `eslint .`), no TODO rule | `eslint . --max-warnings 0`; `no-warning-comments` or ticket pattern; `no-empty` with `allowEmptyCatch: false` is default, add `no-restricted-syntax` for `.catch(() => undefined)` |
| 6   | One-command setup          | Partial | `package-lock.json`, `.nvmrc`, `.env.example` (tracked; `.env`, `.env.local` ignored). Quick Start has `npm install` + env copy; no `engines`; Convex step manual | Add `engines`; README: collapse env list to "copy `.env.example`"                     |
| 7   | CI                         | Partial | `deploy-pages.yml`: lint (typecheck, eslint, prettier, depcheck), test, build, convex deploy, pages; push only. PR workflow builds only. e2e not in CI    | Run lint+test on `pull_request`; bump actions; decide on Playwright in CI             |
| 8   | Agent docs                 | Partial | `CLAUDE.md` 73 lines (stack, commands, structure) + `AGENTS.md` 59 lines overlap; no "search before writing a helper"                                     | Trim to ~40 lines, one source of truth; add reuse line (`src/utils`, `src/hooks`, `@sito/*`, `sito-sound-provider`) |

## Steps

1. **PR1 (S)** Lint: `eslint . --max-warnings 0`, ticket-or-date rule for TODO, restrict `.catch(() => undefined)`; fix any new hits. Files: `eslint.config.js`, `package.json`.
2. **PR2 (M)** Storage helper: create `src/utils/safeStorage.ts` (read/write/remove, JSON parse with validation, `console.warn` on failure, returns result). Migrate `domain/wordle/{storage,daily,currentModeStorage}.ts`, `challenges/tracker.ts`, `utils/words.ts`, `layouts/View/utils.ts`, `views/Play/hooks/*/utils.ts`. Tests per module. Do not share more until 3+ callers are identical (they are).
3. **PR3 (S)** Async errors: replace the 6 `.catch(() => undefined)` with logged/handled errors (PlayerProvider, useWordle, useProfileController); show an error state in `useScoreboardController.ts:30`.
4. **PR4 (M)** CI: run lint + unit tests on `pull_request` (extract a reusable `ci.yml`), bump `actions/*` majors, keep Firebase preview build. Add `engines` to `package.json`.
5. **PR5 (S)** Docs: merge `AGENTS.md` into `CLAUDE.md` (or make one a pointer), shorten README env section. Coordinate with the uncommitted `CLAUDE.md` edit first.
6. **PR6 (M)** Upgrade `@sito/ui` per `docs/sito-ui-migration.md` (ask before installing).

## Not verified

`views/Play` hook internals beyond grep, whether the 104 test-inclusive clones matter, `convex/` functions (error handling, mocks), trigger conditions of the Pages workflow beyond `push`, e2e health, contents of the foreign-modified docs. No tests or builds run. Branch `new-main` vs `main`: plan written against the working tree.
