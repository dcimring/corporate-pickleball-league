# Cloudflare hosting

Since 14 Dec 2026 the site is served by Cloudflare Workers (static assets only,
no Worker script). Vercel no longer serves traffic.

- Worker: `corporate-league` (Cloudflare account `daniel@blackhatmedia.com`)
- Production: https://www.corpleague.xyz (the URL the pickleball.ky leaderboard
  page iframes) and https://corpleague.xyz. Both are Worker Custom Domains in the
  `corpleague.xyz` zone, which is in the same account. Cloudflare manages their
  DNS records and certificates; don't add A/CNAME records for them by hand.
- Also at https://corporate-league.odd-fog-93e2.workers.dev (sends
  `X-Robots-Tag: noindex`).
- Config: `app/wrangler.jsonc`. Headers: `app/public/_headers` (Vite copies it
  into `dist/`).

## Deploying (manual, from this machine — no GitHub integration)

Deploys happen only when Daniel asks. Nothing deploys on push.

```bash
cd app
npm run deploy       # Convex functions + site (the full release)
npm run deploy:web   # site only, built against prod Convex
```

- `deploy` runs `npx convex deploy`, which builds the site with
  `VITE_CONVEX_URL` set to the production deployment, then runs
  `wrangler deploy`. Convex asks you to confirm the target. It must be the
  production deployment `dutiful-clam-721`. Run `npx convex codegen --typecheck enable`
  first if `convex/` changed.
- `deploy:web` skips Convex. Use it for frontend-only changes.
- Never run a bare `wrangler deploy` without building first. It uploads
  whatever is in `dist/`, which may be a dev build pointed at the dev
  deployment.
- `npm run cf:preview` serves the current `dist/` locally with the production
  routing and headers.
- Rollback (site only): `npx wrangler rollback`. Convex data has its own
  `ingest:rollback`.

## Behaviour notes

- SPA fallback is `not_found_handling: "single-page-application"`. Any unknown
  path, including one with a dot (e.g. `/nope.png`), gets `index.html` with a 200.
- `_headers` joins repeated headers with a comma, so narrower rules detach
  `Cache-Control` (`! Cache-Control`) before setting their own.
- The apex `corpleague.xyz` serves the site directly (Vercel used to 307 it to
  `www`). Add a Cloudflare Redirect Rule if the redirect is wanted back.
- Right after a deploy, a new asset can briefly 404. Reload and it resolves.

## Leftover Vercel bits

The Vercel project `corporate-pickleball-league` is still connected to GitHub.
Every push to `main` still builds there, and because `CONVEX_DEPLOY_KEY` is set
in its Production env, that build **also deploys Convex**. Disconnect its Git
integration or delete the project. Then delete `app/vercel.json` and the
Vercel notes in `README.md`.

To roll back to Vercel, remove the two Custom Domains from the Worker and
recreate these DNS-only CNAMEs in the `corpleague.xyz` zone:

- `www` → `cname.vercel-dns-017.com`
- `@` → `228ac669e7600c20.vercel-dns-017.com`
