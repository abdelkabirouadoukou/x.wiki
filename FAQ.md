Answers to questions that keep coming up. Short, factual, link-heavy. If you answer something twice in [Q&A](https://github.com/abdelkabirouadoukou/x/discussions), it belongs here.

## Setup

**Postinstall failed — what now?**
Postinstall builds all packages and links the CLI globally. Run `bun run build:packages` manually to see the real error.

**Is the CLI installed?**
After a successful `bun install`, `x dev` works globally. Without it: `bun ../../packages/cli/src/index.ts dev` from an example directory.

## Runtime

**What port does production use?**
The generated server reads `PORT` (default 3000). Dev defaults to 3000 via `x.config.ts`.

**Why can't my client code read `process.env.MY_SECRET`?**
Env isolation: only variables prefixed with `THEXJS_PUBLIC_` (or your custom prefix) reach client code. The build fails loudly if non-prefixed keys are referenced client-side.

**Why am I getting 429s / are those security headers required?**
Both are on by default. Disable with `security: { rateLimit: false }` / `security: { headers: false }` in `x.config.ts`. Note: 503 + `Retry-After` is different — that's backpressure saturation (#194), meaning the process has no capacity left, not that you're sending too many requests.

## Build

**Where does the build go?**
`.x/` by default (`client/`, plus `server/index.ts`). Override with `x build --outDir dist` or `outDir` in config. Run production with `x start`.
