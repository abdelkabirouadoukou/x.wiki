> **Status: work in progress.** Want to own this page? Post in [Contributor hangout](https://github.com/abdelkabirouadoukou/x/discussions/198).

# Islands hydration

How interactive components ship minimal JS and hydrate on the client.

## Outline

1. Marking islands, what the build emits per island
2. SSR round-trip: server HTML → client mount
3. Event wiring during hydration
4. Bundle size characteristics

## Key source files

- `packages/core/src/` island runtime; `island-bundle.test.ts` pins mount, SSR round-trip, and event wiring

## Status per ROADMAP.md

Islands / client hydration is **beta**: build emits islands and runtime hydration is pinned by tests, but the surface is less battle-tested than routing/rendering.
