# Corporate Pickleball League — Claude context

React 19 + Vite + Tailwind v4 + Convex site for the Cayman Corporate Pickleball
League (leaderboard + match results). Hosted on Cloudflare Workers at
www.corpleague.xyz; embedded as an iframe at pickleball.ky/corporate-league/leaderboard (iframe mode hides outer branding —
see `app/docs/iframe-integration.md`).

## Run / build

- App lives in `app/` — `cd app && npm install`, then `npx convex dev` (backend,
  keep running; writes `.env.local`) and `npm run dev` in another terminal.
- Tests: `npm test` (vitest; parser/aggregation/diff in `app/tests/`).
- **Gotcha:** another local project often holds `localhost:5173`. Running
  `npm run dev` by hand, open **http://127.0.0.1:5173**, not `localhost:5173`,
  or you may see a different app entirely. The Claude Code preview config
  (`.claude/launch.json`, `app-dev`) sidesteps this by using port **5174**.
- Build: `npm run build` (runs `tsc -b`; regenerates `public/version.json` —
  don't commit that churn). Lint: `npm run lint` (clean; keep it that way).

## Data model (Sep 2026 — migrated from Supabase to Convex)

- Every emailed results CSV is the complete season. Convex stores one
  `imports` document per sheet (`app/convex/schema.ts`); the public query
  `league.get` computes divisions, teams, standings, matches and upcoming
  fixtures from the latest one. No team/division tables — don't add any.
- Ingestion: `GoogleAppsScript.js` POSTs the raw CSV to
  `https://<deployment>.convex.site/ingest` (bearer `INGEST_SECRET` env var on
  the deployment). Parsing/validation live in `app/convex/lib/`. Rollback =
  `npx convex run ingest:rollback --prod`. Details: `app/docs/DOCS_INGESTION.md`.
- `LeagueData` types are defined in `app/convex/lib/aggregate.ts` and
  re-exported from `src/types.ts`. `LeagueProvider` (`src/context/LeagueContext.tsx`)
  is a live `useQuery` subscription (no polling); consumers use
  `src/hooks/useLeagueData.ts`. Keep the 500ms loading floor and 12s timeout.
- Season rollover = change the `SEASON` Script Property in the Apps Script.
  The safety gate/diff compare within a season; the header shows
  `data.season` (`SEASON_LABEL` in `lib/config.ts` is only the pre-data fallback).

## Hosting & deploys (Cloudflare since Dec 2026)

- Static-assets Worker `corporate-league` (`app/wrangler.jsonc`, headers in
  `app/public/_headers`) with Custom Domains `www.corpleague.xyz` (the embed
  URL) and `corpleague.xyz`. Vercel no longer serves traffic.
- **Deploys are manual and only when Daniel asks.** There's no GitHub/CI
  deploy. `npm run deploy` (in `app/`) does Convex + site; `npm run deploy:web`
  does the site only. Never run a bare `wrangler deploy`: it uploads whatever
  is in `dist/`, possibly a dev build. Details and rollback:
  `app/docs/cloudflare-hosting.md`.

## Current state (Sep 2026)

- Work directly on `main` (the `staging` branch was retired Sep 2026). Pushing
  deploys nothing (Vercel was disconnected from Git in Dec 2026; there is no
  CI deploy).
- A full site-review round is done (commits `29256f9`, `2045715`): caching
  headers fixed, a11y (team names are real buttons, aria on sort headers),
  AA-contrast tokens, fonts via `<link>`, shared `useActiveDivision` hook /
  `lib/format.ts` / `lib/config.ts` (season label), bfcache restore now
  background-refetches instead of hard reloading.
- **Visual design pass: done.** After comparing mockup directions, the user chose
  to keep the "Editorial Athlete" aesthetic but on a **pure-white ground** so the
  iframe embed blends seamlessly into the white pickleball.ky parent page (body
  gradients removed; a bolder "Court Paint" restyle was built and rolled back —
  user preferred the original). Aesthetic is documented in `app/docs/design.md`;
  design tokens live in `app/src/index.css` (`@theme` block **and** duplicated in
  `:root` — keep both in sync; `[data-theme="court"|"dark"]` variants exist but
  no theme switcher UI is wired up). Keep the ground white — no tints/gradients.

## Dependency upgrades (done Sep 2026)

All five major bumps landed on `main`, one commit per group: TypeScript 7,
Vite 8 + `@vitejs/plugin-react` 6, ESLint 10 + `@eslint/js` 10 + `globals` 17
+ `eslint-plugin-react-refresh` 0.5, framer-motion 13, lucide-react 1.x.
Non-obvious results, worth knowing before touching `package.json` again:

- **TypeScript is a dual install.** `tsc` (used by `npm run build` and by
  `npx convex deploy`'s typecheck) is TypeScript 7's native compiler,
  installed under the `@typescript/native` alias; the `typescript` package name
  resolves to `@typescript/typescript6` because TS 7.0 ships no compiler API
  and typescript-eslint needs the TS 6 one (`tsc6` is the TS 6 binary). The
  Convex CLI looks for `node_modules/@typescript/native/bin/tsc` first. Keep
  both until typescript-eslint supports the TS 7.1+ API, then collapse back to
  a plain `typescript` dependency.
- TS 6+ no longer auto-includes every `@types/*` package, so
  `convex/tsconfig.json` lists `"types": ["node"]` explicitly (`convex/http.ts`
  reads `process.env`). `npx convex codegen --typecheck enable` is the local
  equivalent of the deploy-time typecheck — run it after touching `convex/`.
- lucide 1.x removed brand icons (the old `InstagramIcon` shim was deleted with
  the share menu in Sep 2026; rebuild via `createLucideIcon` if one is needed
  again). `CheckCircle2` / `Loader2` still work as aliases.
- `vite.config.ts` uses `import.meta.dirname`; Vite 8 warns that `__dirname`
  won't work under the upcoming native config loader.
- `@types/node` stays on 24: `npm outdated` shows 22 as "latest" from a
  dist-tag quirk; local Node is 22.

## Non-obvious constraints

- The 500ms minimum loading time in `LeagueContext` is deliberate (makes the
  connection-error retry state visible instead of flickering) — keep it.
- `app/convex/_generated/` is committed; `npx convex dev` regenerates it. Never
  put test files under `app/convex/` (every file there is bundled as a function).
- `public/sw.js` / `service-worker.js` are intentional service-worker
  kill-switch stubs for old Safari clients — do not delete
  (see `app/docs/service-worker-removal-plan.md`).
- `og:image` URLs assume the public site is `https://pickleball.ky/corporate-league/`.
- Share images (Sep 2026): one button per page renders a dedicated
  off-screen 1080×1350 navy card (`src/components/share/`) and rasterises it
  with `modern-screenshot` (`src/lib/share.ts`, `src/hooks/useShareCard.tsx`).
  Cards use literal hex + px only (no theme tokens, no responsive classes) so
  the export is identical on every device. The Google Fonts `<link>` in
  `index.html` needs `crossorigin="anonymous"` or the capture cannot embed the
  fonts. Restyling the live table/cards no longer affects exports.
- Standings sort (`convex/lib/aggregate.ts`): win % desc → points for desc →
  points against asc → team name. `LeaderboardEntry.wins/losses` are *games*.
  Since the Nov 2026 "Sharpened" redesign the table also shows match record
  (W-D-L) and last-5 form, derived client-side in `src/lib/results.ts` from the
  division's matches (level on games → more points wins; level on both = draw).
  Design details: `app/docs/design.md`.
- Playoff placeholders (Dec 2026): the sheet lists bracket fixtures before the
  teams are known (`wsf1 v wsf2` final, `lsf1 v lsf2` 3rd place, also `wqf3`,
  `TBD`). `isPlaceholderTeam` in `convex/lib/aggregate.ts` keeps those names
  out of `teams`/standings unless a result was recorded under one; fixtures
  stay in `upcoming`. Extend the regex if the sheet adopts a new style. Open
  question: once real names fill the bracket, playoff results count as
  ordinary league matches in the standings.
