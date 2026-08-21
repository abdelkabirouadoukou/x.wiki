> **Status: work in progress.** Outline below; content lands as the community works through it. Want to write this one? Post in [Contributor hangout](https://github.com/abdelkabirouadoukou/x/discussions/198).

# SQLite → Postgres swap

Start local with SQLite, move to Postgres without rewriting data access.

## Outline

1. `connectSQLite` — `bun:sqlite` with WAL + foreign keys (and the opt-outs)
2. `runSQLiteMigrations` / `runPostgresMigrations` — tracked in `_x_migrations`
3. Writing migrations that work on both engines
4. The swap: connection setup, TLS/retry behavior differences (`Bun.sql`)
5. Testing strategy: fixtures under `__fixtures__/`, cleanup in `afterAll`

## Key source files

- `packages/core/src/data/` — both connectors and migration runners
- `packages/core/src/data/migrate.test.ts`, `data/postgres.test.ts`, `data/sqlite.test.ts` — behavioral contracts worth reading before you rely on either engine

## Gotchas

- Migration state lives in `_x_migrations`; don't hand-edit it.
- Postgres retry/backoff + TLS is pinned by tests; SQLite WAL/FK behavior is pinned separately — the two engines are not drop-in identical at the edge cases.
