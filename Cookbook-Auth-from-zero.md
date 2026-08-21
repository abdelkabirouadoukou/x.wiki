> **Status: work in progress.** Outline below; content lands as the community works through it. Want to write this one? Post in [Contributor hangout](https://github.com/abdelkabirouadoukou/x/discussions/198).

# Auth from zero

Add working authentication to a fresh x app: credentials login, GitHub OAuth, sessions, and CSRF protection.

## You'll need

- A fresh app from `bun create thexjs-app`
- `@thexjs/auth` (already included in the monorepo examples)

## Outline

1. Session store setup
2. Credentials register/login handlers
3. GitHub OAuth provider configuration
4. Protecting routes with middleware
5. CSRF: what's automatic vs what you handle

## Key source files

- `packages/auth/src/` — credentials + OAuth2/GitHub providers, sessions, CSRF
- `examples/basic/src/` — full working demo of auth in an x app

## Gotchas

- (none documented yet)
