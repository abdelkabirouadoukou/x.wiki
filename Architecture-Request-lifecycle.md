> **Status: work in progress.** Want to own this page? Post in [Contributor hangout](https://github.com/abdelkabirouadoukou/x/discussions/198).

# Request lifecycle

What happens between `Bun.serve` receiving a connection and a Response leaving the process.

## Outline

1. Middleware onion (`_middleware.ts`, route-level `middleware` export)
2. Rate limiting and security headers (defaults on; how to disable)
3. Page rendering modes: `"server"` default, `"static"` prerender, ISR `revalidate`
4. Streaming SSR pump — respects sink `desiredSize`, cancels the React reader on client disconnect
5. Backpressure admission (since #194): opt-in bounded concurrency + queue, 503 saturation semantics
6. Server functions: POST `/__x/actions/<routePath>/<fnName>`, dev-mode CSRF origin verification

## Key source files

- `packages/core/src/render.ts` — SSR pipeline + stream pump
- `packages/core/src/backpressure.ts` — admission controller
- `packages/core/src/security/rate-limit.ts` — per-key 429 policy (distinct from backpressure)

## Worth documenting

- Ordering guarantees between middleware, rate limit, headers, and route dispatch
- Where errors become 500s vs error pages vs logged-and-swallowed
