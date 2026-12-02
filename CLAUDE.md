# CLAUDE.md

Project brief for Claude Code sessions on this repository. Read this first.

## What this is

Kupa (קופה) is a shared budget PWA for couples, built as Asher Wertheim's final project in the Hebrew University Product Management course. The repository is public as a portfolio project, so code, docs and commit history must stay clean, professional and consistent.

- Product spec: `SPEC.md`. The FAST LANE section at its top overrides the rest. Respect scope and the "Explicitly NOT building" list.
- Build log: `BUILD_LOG.md`. Update it as you go (decisions, problems, cuts), not at the end. Keep it honest. Ideas go to "Suggested, not built", never into the code.
- Development, tests and deploys: `docs/DEVELOPMENT.md`. Supabase setup: `SETUP.md`.

## Current state

- Live: https://kupa-expense-tracker.netlify.app, built from `main` by Netlify. Demo: `?demo=1`, always on-device.
- Supabase project with migrations in `supabase/migrations/`. A daily GitHub Action (`supabase-keepalive.yml`) keeps the free project awake.
- Hebrew is the default, English in Settings. The app is called Kupa in both languages.

## Working here

- New work goes on a branch and into a PR. Nothing reaches `main` without Asher's OK, normally after he tests the deploy preview.
- Verify before claiming done: run the type check and tests, run the app, look at it in a mobile viewport.
- Netlify's free plan: each production deploy costs 15 of 300 monthly credits. Changes to notes, docs, the pilot kit or the QR codes skip the production build (`netlify.toml`). `[skip netlify]` in a commit message skips any build.
- Every file in `supabase/migrations/` must match a version in Supabase's migration history, or the Supabase check on GitHub fails. Apply new changes through the Supabase API, which records a timestamp version, and name the file with it (like `20261028215044_keepalive.sql`).
- Stop at checkpoints and wait for Asher's reply.

## Rules

- Keep it simple. No bank sync, no accounts. `pilot/metrics.sql` reads counts and times only, never amounts or names.
- Never ask Asher to paste keys. `.env.local` is git-ignored. Never use the service role key.
- Writing (README, docs, commits): plain short sentences, no em dashes, no curly quotes, no marketing words.
- Never commit personal details: user names, private paths, private email addresses or real expense data. Screenshots come from the demo.
- Commit as Asher with his GitHub no-reply email: `256417061+asher-wertheim@users.noreply.github.com`.
