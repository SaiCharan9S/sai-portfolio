# Fix: global visitor counter on Vercel + Render split deployment

## Context

**The bug.** Live visitor count and total visits are always `1` because they aren't
counted globally — they're counted per browser.

**Root cause.** The frontend is deployed on Vercel (Vite static site) but the
Express API in `server/` is not — `vercel.json` only declares the Vite service,
with no Vercel Functions. The `render.yaml` for the API exists but is never
used. So in production:

- `VITE_API_URL` is unset → `API_BASE` is `""` (see `src/lib/api.ts:1`)
- `POST /api/visits/ping` and `GET /api/visits/stats` are never called against a
  real server
- `useVisitStats.ts:43-47` catches the failure, runs `getLocalFallbackStats()`
  which uses `localStorage` on the current device → the widget shows
  `1 viewing / N total visits` where N is the count on **this one browser**

The server code itself is correct — the visits router (`server/src/routes/visits.ts`)
already does per-session upsert + `totalVisits` increment properly. The
sessionId-on-first-ping logic is fine. The only thing missing is that the
backend isn't reachable from the deployed frontend.

**Goal.** Deploy the existing server to Render (it already has a working
`render.yaml`), point the Vercel-hosted frontend at it via `VITE_API_URL`, and
make the fallback path visible so a future regression of this same kind can't
silently happen again.

## Changes

### 1. Frontend env — point at the Render API

**File:** `vercel.json` — no structural change needed; only the project env vars.

In the Vercel project settings, set:

```
VITE_API_URL = https://<render-service-name>.onrender.com
```

The `import.meta.env.VITE_API_URL ?? ""` in `src/lib/api.ts:1` already handles
this. `fetchVisitStats` and `pingVisit` will now hit the Render service.

No code change to `src/lib/api.ts` is needed.

### 2. Render CORS — allow the Vercel origin

**File:** `render.yaml` (line 19-20)

The current `CORS_ORIGINS` defaults to `http://localhost:5173` only. Update to
include the Vercel domain (and any preview URLs):

```yaml
- key: CORS_ORIGINS
  value: https://<your-vercel-domain>.vercel.app,https://<custom-domain-if-any>
```

`server/src/config.ts:15-18` already splits on commas and trims, so a
comma-separated list works.

The Render blueprint service name in `render.yaml:6` is `sksahilparvez-notion` —
keep that, but if creating a fresh service use a clearer name. Render auto-
provisions `https://<service-name>.onrender.com`.

### 3. Render env vars — verify in dashboard

These are already in `render.yaml` with `sync: false` so they need to be set
manually in the Render dashboard on first deploy:

- `MONGODB_URI` — a MongoDB Atlas connection string. Without this, `connectDb()`
  in `server/src/db.ts:6` throws and the process exits.
- `ADMIN_API_KEY`, `ADMIN_PASSWORD` — for the admin panel. Optional for
  the visitor counter fix but needed if you want admin features.

The free-tier Render Web Service has no persistent disk, so a filesystem-
backed store wouldn't survive restarts. **MongoDB is required** — the existing
schema in `server/src/models/index.ts` assumes it.

### 4. Make the silent fallback visible

**File:** `src/hooks/useVisitStats.ts`

Right now, if the API fails the widget shows plausible-looking numbers from
`localStorage` and the user (you) can't tell the API is dead. Add a one-line
`console.warn` in the `useFallback` branch and a boolean `usingFallback` so a
small "offline" indicator could be shown later if desired.

Concretely, change `useVisitStats.ts:43-47` from:

```ts
const useFallback = () => {
  if (cancelled) return;
  setStats(getLocalFallbackStats());
  setAvailable(true);
};
```

to:

```ts
const useFallback = (err?: unknown) => {
  if (cancelled) return;
  if (import.meta.env.DEV || !err) {
    console.warn("[visit-stats] API unreachable, using local fallback", err);
  }
  setStats(getLocalFallbackStats());
  setAvailable(true);
};
```

And change the `.catch(useFallback)` at `useVisitStats.ts:57` and `:61` to
`.catch(useFallback as (e: unknown) => void)` — pass the error to the handler
so the warn message includes it.

This is **not** a behavior fix for the production bug — it's a regression
guard. The real fix is steps 1-3.

### 5. Document the split in `readme.md`

Append a short section noting:

- Frontend: Vercel (auto-detected via `vercel.json`)
- API: Render (auto-detected via `render.yaml`)
- `VITE_API_URL` on Vercel must point at the Render service
- `CORS_ORIGINS` on Render must include the Vercel origin

This prevents the next time someone (or you) re-deploys and the same bug
returns.

## Files modified

- `render.yaml` — update `CORS_ORIGINS` value
- `src/hooks/useVisitStats.ts` — surface the fallback path
- `readme.md` — document the split deployment

## Files NOT modified

- `server/src/routes/visits.ts` — logic is already correct
- `src/lib/api.ts` — already reads `VITE_API_URL` correctly
- `vercel.json` — already correct as a static Vite deployment

## Verification

1. **Local sanity check first.** Run `npm run dev:all`, open the site in one
   browser tab and the API health endpoint in another:
   `curl http://localhost:3001/api/health` → `{ "ok": true }`.
   Open the site in an incognito tab. The widget should show `2 viewing` and
   total `2` after both tabs ping.

2. **Deploy order matters.**
   a. Push to GitHub.
   b. On Render: create a new Web Service from the repo, render.yaml is
   auto-detected, set `MONGODB_URI` (Atlas free tier is fine), and any other
   `sync: false` env vars. Wait for first deploy to succeed and note the
   URL.
   c. On Vercel: set `VITE_API_URL` to the Render URL in project env, then
   redeploy (env changes require a rebuild).

3. **End-to-end check on production.**
   a. Open the deployed Vercel site in your normal browser.
   b. Open DevTools → Network → filter `visits`. Confirm both `POST .../ping`
   (200) and `GET .../stats` (200) are hitting the Render domain, not
   Vercel.
   c. Open the site in a private/incognito window on the same machine. After
   ~1 ping interval (45s), widget should show `2 viewing` and `2 total
   visits`. Send the private-window URL to a friend on their phone — count
   should go to `3 viewing`.
   d. Restart the Render service. Wait 2+ minutes (the
   `liveVisitorWindowMs` in `server/src/config.ts:24`). `liveVisitors` should
   drop to `0`; `totalVisits` should remain at the cumulative count.

4. **Negative check (regression guard).** Temporarily set
   `VITE_API_URL=https://invalid.example.com` on Vercel and redeploy. Open the
   site. Widget should still render (no crash), but DevTools console should
   show `[visit-stats] API unreachable, using local fallback` and the count
   stays at `1` per browser. Revert.
