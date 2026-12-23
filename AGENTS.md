# budget — Agent Instructions

Phone-first shared budget for two people, installable PWA. Vite + React + TypeScript + Supabase
(auth, Postgres with RLS, realtime). Details in `README.md`.

## Run
```
pnpm install
cp .env.example .env.local   # fill in Supabase URL and anon key
pnpm dev        # vite
pnpm build      # tsc -b && vite build
pnpm lint       # oxlint
```

## Layout
- `src/routes` — screens (Month, Activity, Budget, Goals, Settle, Login, Onboarding, Settings).
- `src/hooks/useHousehold.tsx` — loads all household data once, refetches on any change.
- `src/lib/select.ts` — the money math (spend vs budget, split shares, who owes whom).
- `src/lib/money.ts`, `csv.ts`, `defaultCategories.ts`, `supabase.ts`.
- `supabase/schema.sql` — tables, RLS, realtime, and the RPCs.
- `.github/workflows/keep-supabase-alive.yml` — keeps the free Supabase project from pausing.

## Rules
- Amounts are plain JS numbers. Format and parse them only via `src/lib/money.ts` (CAD), and keep
  split/settle math in `src/lib/select.ts` so it stays in one place.
- Schema changes go in `supabase/schema.sql`; row-level security must stay on for every table.
- Never commit `.env.local`. Real financial data never goes in the repo, tests, or fixtures.
- Package manager is pnpm (`pnpm-lock.yaml`).
