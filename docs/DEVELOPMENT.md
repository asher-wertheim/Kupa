# Development

How to run, test and deploy Kupa. The [README](../README.md) has the short version.

## Run locally

Requires Node 20 or newer.

```bash
npm install
npm run dev
```

To try it on a phone on the same Wi-Fi: `npm run dev -- --host`, then open the "Network" URL it prints.

For partner sync locally, put the two values from [SETUP.md](../SETUP.md) in `.env.local`.

| Script | What it does |
| --- | --- |
| `npm test` | Unit and flow tests, always on-device |
| `npm run test:e2e` | The phone smoke test (below) |
| `npm run test:rls` | Security checks against the real Supabase project |
| `npm run build` | Type check and production build |
| `npm run icons` | Regenerate the PWA icons |

## Checks in a phone-sized browser (`scripts/checks/`)

Six Playwright scripts for what the unit tests cannot see; each file's header says how to build, serve and run it. `launch-cache.cjs` (opening on cached data: seat taken back, early save, new cycle, offline), `new-visitor.cjs` (Hebrew first screens, join, the way back, the switch to English, the manifest), `first-visit.cjs` (time from "Create" to the invite screen on slow 3G or 4G, two builds compared) and `stale-deploy.cjs` (a page left open across a deploy can still create a budget) run against a fake Supabase; `demo-day.cjs` (the demo on Oct 18: cycles, history, the partner button) and `taps.cjs` (tap-to-paint times on a 4x slower CPU) use the demo.

## Phone smoke test

`npm run test:e2e` builds the app, opens it on an iPhone 13 screen (in Chromium) and goes through the core flow in demo mode: add ₪45, undo, edit a category, switch to English (SPEC section 14). The first time on a computer, install its browser once: `npx playwright install chromium`. On GitHub it runs on every pull request, together with the type check and the unit tests (`.github/workflows/tests.yml`); merge only when it is green.

## Deploy

Every push to `main` builds and deploys the live site on Netlify automatically, except a push that only changes notes, docs, the pilot kit or the QR codes (`ignore` in `netlify.toml`). Every pull request gets its own preview link, which is free. On Netlify's free plan each production deploy costs 15 of 300 monthly credits, and at 300 the site pauses until the next cycle, so changes reach the live site in batches. To deploy by hand:

```bash
npx netlify-cli login
npm run build
npx netlify-cli deploy --prod --no-build --dir dist --site kupa-expense-tracker
```

Site settings in place: site protection off (public), "Built with Netlify" badge off and the deploy-preview Drawer off (both covered part of the app), manifest served as `application/manifest+json` (see `netlify.toml`), and `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` set for all deploy contexts.

Database changes live in `supabase/migrations/`, run in order in the Supabase SQL editor (see [SETUP.md](../SETUP.md)).

## Manual device checklist

- [ ] iPhone Safari: Share → Add to Home Screen, open from the icon, full core flow ("+", type 45, tap סופר, see the number drop). The keypad and "+" sit clear of the home indicator.
- [ ] Android Chrome: install the app from the menu, full core flow. The back button closes the add sheet without saving.
- [ ] Two phones in one household: create on one, send the invite, join on the other; an expense on one appears on the other within 2 seconds.
- [ ] Airplane mode on one phone: log an expense (clock icon), turn airplane mode off, it reaches the other phone once.
- [ ] Undo: log an expense, tap "ביטול" in the toast within 5 seconds, the number goes back.
- [ ] Edit: tap an expense, change the category and the date, save. Move one to last month: it leaves the list and the totals.
- [ ] Settings: change the cycle start day, home recalculates right away. Download both CSV files and open them in Excel (Hebrew shows correctly).
- [ ] Demo: `?demo=1` shows Noa and Dan's seeded cycle; "איפוס הדמו" restores it.
- [ ] History: the arrow next to the cycle dates shows the previous cycle; edit an expense there; "חזרה למחזור הנוכחי" returns.
- [ ] Language: the app opens in Hebrew, named Kupa. Settings → English turns it left to right; "עברית" switches back.
- [ ] Dark mode: turn on the phone's dark mode; every screen stays readable.
