**x** is a full-stack React framework built natively on Bun. This wiki holds task-oriented guides and architecture notes — the things that don't fit the reference docs.

## Where to find what

| Looking for... | Go to |
|---|---|
| Reference docs & getting started | [Docs site](https://github.com/abdelkabirouadoukou/x/tree/main/examples/landing) (`examples/landing`) |
| Project direction, API stability | [ROADMAP.md](https://github.com/abdelkabirouadoukou/x/blob/main/ROADMAP.md) |
| Dev conventions (toolchain, strict flags) | [AGENTS.md](https://github.com/abdelkabirouadoukou/x/blob/main/AGENTS.md) |
| Contributing workflow | [CONTRIBUTING.md](https://github.com/abdelkabirouadoukou/x/blob/main/CONTRIBUTING.md) + [[Contributor-hangout|Contributor hangout]] discussion |
| Quick answers | [[FAQ]] |
| Step-by-step tutorials | [[Cookbook]] |
| How it works inside | [[Architecture]] |

## Wiki directory

- **[[FAQ]]** — quick answers to recurring questions
- **[[Troubleshooting]]** — error-by-error diagnosis pages
- **[[Cookbook]]**
  - [[Cookbook-Auth-from-zero|Auth from zero]]
  - [[Cookbook-SQLite-to-Postgres|SQLite → Postgres swap]]
  - [[Cookbook-Deploy-with-Docker|Deploy with Docker]]
- **[[Architecture]]**
  - [[Architecture-Route-scanning|Route scanning]]
  - [[Architecture-Request-lifecycle|Request lifecycle]]
  - [[Architecture-Islands-hydration|Islands hydration]]

## Contributing to this wiki

Pages marked *work in progress* are up for grabs — claim one in the [Contributor hangout](https://github.com/abdelkabirouadoukou/x/discussions/198) discussion. Wiki edits need collaborator access; propose changes in that thread and a maintainer will apply or grant access.

Rule of thumb for what belongs here: if it helps someone *do* or *understand* something and would go stale in the docs site, wiki it. If it's an API contract, docs site.
