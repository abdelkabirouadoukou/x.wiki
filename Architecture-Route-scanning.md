> **Status: work in progress.** Want to own this page? Post in [Contributor hangout](https://github.com/abdelkabirouadoukou/x/discussions/198).

# Route scanning

How the file tree under `pagesDir` becomes the route table.

## What's stable

| File pattern | Behavior |
|---|---|
| `index.tsx` | Route `/` |
| `about.tsx` | Route `/about` |
| `[slug].tsx` | Dynamic segment, param in `loader({ params })` |
| `[...slug].tsx` | Catch-all, param is full remaining path |
| `_layout.tsx` | Nested layout for that directory |
| `_middleware.ts` | Middleware for that directory (onion pattern) |
| `_404.tsx` | Custom 404 page |
| `api/*.ts` | API route |

## Worth documenting

- Dev-mode route tree rebuilds: watcher debounce (200ms), which files are ignored (`_`/`.` prefixes)
- `src/x-routes.ts`: what generates it, why you must not edit it, what the typed `href()` helper gives you
- Interaction between `pagesDir`/`apiDir`/`actionsDir` config overrides

## Key source files

- `packages/core/src/router.ts` + `router.test.ts` — scanner and its pinned behavior
