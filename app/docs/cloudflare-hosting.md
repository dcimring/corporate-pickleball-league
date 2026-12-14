# Cloudflare hosting (migration from Vercel)

Status (Dec 2026): the site runs on Cloudflare **in parallel** with Vercel.
Vercel is still production and still deploys the Convex functions on every push
to `main`. The Cloudflare copy is for testing until the domain move is done.

- Worker: `corporate-league` (static assets only, no Worker script)
- Test URL: https://corporate-league.odd-fog-93e2.workers.dev (sends
  `X-Robots-Tag: noindex`)
- Config: `app/wrangler.jsonc`; headers: `app/public/_headers` (copied into
  `dist/` by Vite). `_headers` mirrors the `headers` block in `app/vercel.json`.
  Keep the two in sync while both hosts are live.

## Deploying by hand (current)

Build against the **production** Convex deployment, then deploy. The env var
overrides `.env.local`, which points at the dev deployment:

```bash
cd app
VITE_CONVEX_URL=https://dutiful-clam-721.convex.cloud npm run build
npm run cf:deploy
```

`npm run cf:preview` serves `dist/` locally through wrangler (the same asset
routing and headers as production).

This deploys the frontend only. Don't run `npx convex deploy` from here while
Vercel is still deploying Convex, because then two pipelines ship the backend.

## Differences from Vercel

- SPA fallback is `not_found_handling: "single-page-application"`. Unknown
  paths, including ones with a dot (e.g. `/nope.png`), get `index.html` with a
  200. Vercel's rewrite only caught dot-less paths.
- `_headers` joins repeated headers with a comma, so narrower rules detach
  `Cache-Control` (`! Cache-Control`) before setting their own.
- Right after a deploy, a request can briefly 404 on a new asset. Reload and
  it resolves.

## Cutover checklist (once the domain is on Cloudflare)

1. **Automatic deploys.** In the Cloudflare dashboard: Workers & Pages →
   `corporate-league` → Settings → Builds → connect the GitHub repo.
   - Root directory: `app`
   - Build command:
     `npx convex deploy --cmd 'npm run build' --cmd-url-env-var-name VITE_CONVEX_URL`
   - Deploy command: `npx wrangler deploy`
   - Build variable (secret): `CONVEX_DEPLOY_KEY` (production deploy key, scope
     `deployment:deploy`). Use the same key as Vercel, or create a new one.
   - Branch: `main`. Turn off non-production branch builds, or give them a plain
     `npm run build` with `VITE_CONVEX_URL` set, so a branch can never deploy Convex.
2. **Custom domain.** Worker → Settings → Domains & Routes → Add → Custom
   domain. Cloudflare creates the DNS record and certificate.
3. **Embed.** Point the iframe `src` on pickleball.ky/corporate-league at the
   new hostname if it changes. `frame-ancestors` in `_headers` already allows
   `pickleball.ky` and `www.pickleball.ky`.
4. **Check** the live hostname: the standings load, the iframe resizes, the
   share card exports, and the headers match (`curl -sI`).
5. **Retire Vercel.** Disconnect its Git integration (or delete the project) so
   it stops deploying Convex. Then delete `app/vercel.json`, remove the
   `X-Robots-Tag` rule from `_headers` if workers.dev should stay indexable
   (it normally shouldn't), and update `CLAUDE.md` / `README.md`.

Rollback: `npx wrangler rollback` (frontend only; Convex has its own
`ingest:rollback` for data).
