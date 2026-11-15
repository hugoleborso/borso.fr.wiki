# last-loop-lepin

> Backyard ultra "qui a une fin" — race-day live dashboard at `last-loop-lepin.borso.fr`.

Spec : [`docs/features/last-loop-lepin/race-day-live/spec/spec.md`](https://github.com/hugoleborso/borso.fr/blob/1e2a1d5241b1df955b534c8cc9fdb60f57ec6cbb/docs/features/last-loop-lepin/race-day-live/spec/spec.md).
Plan : [`docs/features/last-loop-lepin/race-day-live/plan/plan.md`](https://github.com/hugoleborso/borso.fr/blob/1e2a1d5241b1df955b534c8cc9fdb60f57ec6cbb/docs/features/last-loop-lepin/race-day-live/plan/plan.md).

## Local

```
pnpm install
pnpm --filter @borso-app/last-loop-lepin run dev          # Vite (site)
pnpm --filter @borso-app/last-loop-lepin run dev:api      # Hono local server (port 3001)
pnpm --filter @borso-app/last-loop-lepin exec vitest run --project core --changed <base>
pnpm --filter @borso-app/last-loop-lepin run test:e2e --changed <base>
```

CI runs `test:core` with coverage and the whole `test:e2e` suite. Locally, run only what the change affects.

## Layers

- `site/` — Vite + React frontend.
- `api/` — Hono on Lambda, Drizzle ORM over Aurora DSQL.
- `cdk/` — CDK app composing `PreviewableApp` + `DsqlClusterStack`.
- `test/` — shared setup (the Postgres `DATABASE_URL` names) + race-scenario suites.
