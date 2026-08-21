> **Status: work in progress.** Outline below; content lands as the community works through it. Want to write this one? Post in [Contributor hangout](https://github.com/abdelkabirouadoukou/x/discussions/198).

# Deploy with Docker

Containerize an x app's production build.

## Outline

1. `x build --outDir dist` — what lands in the output
2. `.x/server/index.ts` — the generated server entry, `PORT` env, graceful shutdown (SIGTERM/SIGINT drain)
3. Multi-stage Dockerfile: build stage vs runtime stage
4. Health checks against the observability endpoints (`health`/`readyz`)
5. Alternative targets: Vercel adapter (`x build --adapter vercel` → `.vercel/output`), plain Bun host

## Key source files

- `DEPLOY.md` in the repo root — current canonical deploy notes
- `packages/cli/src/index.ts` — build/start flags (`--outDir`, `--adapter`, `--cwd`)
- `packages/adapter-vercel/src/generate-entry.ts` — Vercel bridge

## Gotchas

- The production server reads `PORT` (default 3000).
- The generated server flushes the error reporter and drains connections for 3s on shutdown — make sure your container runtime allows that window.
