<div align="center">

<img src="public/icons/icon-192.png" alt="LOCKIN logo" width="72" />

# LOCKIN

**Build discipline. One day at a time.**

An offline-first habit tracker with a yearly habit matrix, streak analytics and optional real-time sync across devices. It installs on your phone like a native app and keeps working without a network.

[**Live demo →**](https://lockin-tracker-beta.vercel.app)

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-sync-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-installable-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![Vitest](https://img.shields.io/badge/tested_with-Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)

<img src="docs/screenshots/home.png" alt="LOCKIN dashboard with today's progress, streaks and the yearly habit matrix" width="900" />

</div>

> The demo opens with about 120 days of sample data across 10 habits, so every chart has something to show. Clear it from **Settings → Danger zone**.

---

## Features

| | |
|---|---|
| **Dashboard** | Today's progress ring, quick check-in list, yearly habit matrix, weekly performance, top habits, a contribution-style heatmap and computed discipline insights |
| **Habits** | Daily, weekday, weekend or custom schedules; add, edit, archive and drag to reorder |
| **Analytics** | Overall consistency, best and weakest habits, completion by day of week, streak statistics |
| **Calendar** | Browse any month and see exactly what got done each day |
| **Goals** | Progress toward each habit's target |
| **Sync** | Optional sign-in by email magic link; changes sync live across devices |
| **Offline & installable** | Works without a network and installs to the home screen on iOS and Android |
| **Keyboard-first** | Arrow keys move through the matrix, Space toggles a day, `N` adds a habit |

## Engineering highlights

- **Offline-first storage.** IndexedDB is the source of truth, so every read and write is instant and works offline. Supabase sync runs on top when signed in, with last-write-wins conflict resolution.
- **Correct streaks.** Streaks and completion rates count only *scheduled* days, so a weekday-only habit isn't marked as missed on a Saturday.
- **Timezone-safe dates.** All dates are stored as ISO day strings, so daylight-saving or timezone changes never move a check-in to the wrong day.
- **Tested calculation engine.** Streaks, completion rates, rankings and period stats are pure functions covered by unit tests in Vitest.
- **Secure sync.** Supabase row-level security means each user can only read and write their own rows.

## Tech stack

React 19 · TypeScript (strict) · Vite · Tailwind CSS v4 · Zustand · Framer Motion · Recharts · date-fns · dnd-kit · IndexedDB (idb) · Supabase · vite-plugin-pwa · Vitest

## Architecture

```
src/
  components/      shared UI primitives and app layout
  features/        feature-scoped components (dashboard, habits, settings)
  lib/
    calculations/  pure, unit-tested functions: streaks, completion rates, rankings, stats
    date/          date-fns wrappers and ISO-string normalisation
    storage/       the only module that talks to IndexedDB and localStorage
    sync/          optional Supabase client, auth and sync engine (pull, push, merge, realtime)
    demo/          deterministic demo-data generator
  store/           Zustand store, the single source of global state
  pages/           route-level pages
supabase/
  schema.sql       tables and row-level security policies for sync
```

## Run locally

```bash
git clone https://github.com/Yajat-Sharma/lockin-tracker.git
cd lockin-tracker
npm install
npm run dev      # start the dev server
npm run test     # run the calculation-engine tests
npm run build    # type-check and build for production
```

### Optional: cross-device sync

1. Create a free [Supabase](https://supabase.com) project and run [`supabase/schema.sql`](./supabase/schema.sql) in its SQL editor.
2. Copy `.env.example` to `.env.local` and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
3. In Supabase, under **Authentication → URL Configuration**, add your local and production URLs as redirect URLs.
4. Open **Settings → Sync across devices** in the app and sign in with your email.

Without these variables the app runs fully local and the sync code stays inactive.

---

<div align="center">
Built by <a href="https://github.com/Yajat-Sharma">Yajat Sharma</a>
</div>
