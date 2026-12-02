# Kupa (קופה)

A shared budget app for couples. Both partners log expenses in seconds and always see one number: how much is left until the next credit card billing cycle.

| Home | Add an expense | Settings |
| --- | --- | --- |
| <img src="docs/screenshots/home.png" width="240" alt="Home: the amount left this cycle and the latest expenses"> | <img src="docs/screenshots/add-expense.png" width="240" alt="Add an expense: amount, date and category"> | <img src="docs/screenshots/settings.png" width="240" alt="Settings: the two partners, budget and cycle day"> |

- **[Open the app](https://kupa-expense-tracker.netlify.app)** on a phone and add it to the home screen.
- **[Try the demo](https://kupa-expense-tracker.netlify.app/?demo=1)** with made-up data. It runs on the phone only and works offline.

Kupa was my final project in the Hebrew University Product Management course. I took it from the problem and a spec to a live app.

## Features

- **One number:** home shows what is left this cycle, the daily pace and the latest expenses.
- **Fast logging:** tap +, type the amount, tap a category. Undo within 5 seconds.
- **Shared budget:** one partner creates the budget and sends an invite link. Each sees the other's expenses live.
- **Billing cycle:** the month starts on the day the credit card cycle starts. Go back to earlier cycles and edit them.
- **Offline:** expenses saved without a connection show a small clock icon and are sent once the connection returns, never twice.
- **No accounts:** each phone gets an anonymous user. A private personal code brings your seat back on a new phone.
- **Hebrew and English,** light and dark, installable as a PWA. CSV export of all expenses.

## How it works

- **Two modes.** With the two Supabase variables set (see [SETUP.md](SETUP.md)), budgets are shared through Supabase. Without them, everything stays in the browser.
- **Security.** Every table has row level security: a household can only see and change its own data. `npm run test:rls` checks it against the real project.
- **Back on a new phone.** Settings shows a private 12-character code. "שליחה לעצמי" (Send to myself) sends it as a link to a chat with yourself. The code changes after each use.
- **Tests.** Unit and flow tests, a phone smoke test in Playwright, and six phone-browser checks. GitHub runs the type check, the unit tests and the smoke test on every pull request.

**Tech:** React 19, TypeScript, Vite, Tailwind CSS v4, Supabase (Postgres, anonymous auth, realtime), Vitest, Playwright, Netlify.

## Run locally

Requires Node 20 or newer.

```bash
npm install
npm run dev
```

Tests, the phone checks, deploys and the device checklist are in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

| Path | Contents |
| --- | --- |
| `src/domain` | Cycle and money logic, with unit tests |
| `src/data` | The on-device store, the Supabase repo, the demo seed and the offline queue |
| `src/features` | Screens: home, add, edit, settings, onboarding |
| `supabase/migrations` | The database schema and security rules, in order |
| `e2e`, `scripts/checks` | The phone smoke test and the phone-browser checks |
| `SPEC.md` | The product spec the app was built from |
| `BUILD_LOG.md` | Every decision, problem and cut, as it happened |
| `pilot` | The kit for a pilot with real couples (planned, not run yet) |

## Known limitations

- Sessions are anonymous and tied to one browser on one phone. Clearing site data signs that phone out; your personal code (or the link from "Send to myself") brings you back. It changes after each use, so save the new one.
- At most 2 members per household. There is no way to remove a partner.
- Anyone who has a member's live phone (or their personal code) can use that seat; keep the code and its link private.
- Basic security for an MVP: row level security on every table, no rate limiting, no captcha.
- On open, home first shows what this phone saw last time and refreshes it within about a second; a partner's newer expense then appears.
- Free Supabase projects pause after a week without activity; open the dashboard the day before a demo.
- No bank sync, by design. Categories are fixed. Hebrew and English.

## How it was built

I worked on Kupa as a product manager: the problem and the primary user, a look at the main competitor, three assumptions the app measures, and a [spec](SPEC.md) with a clear scope and an "explicitly not building" list. Then the build ran in phases with checkpoints. I made the product and design calls and tested each phase on my phone. The code was written with [Claude Code](https://claude.com/claude-code), an AI coding assistant, following the spec. Every decision and cut is in the [build log](BUILD_LOG.md).

## License

Copyright (c) 2026 Asher Wertheim. All rights reserved. See [LICENSE](LICENSE).
