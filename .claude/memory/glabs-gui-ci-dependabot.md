---
name: glabs-gui-ci-dependabot
description: "glabs.gui CI is green on our code; dependabot red PRs explained (ts7 blocked, codegen pair, release-age gate)"
metadata: 
  node_type: memory
  type: project
  originSessionId: 39af97e4-3abe-479d-b3fe-de753e2e6788
---

In `glabs.gui`, **our own CI is always green** (every merged PR, v1.0.0+). Red checks on the repo have so far only been **dependabot** PRs. Keep CI in view at every step: a red check here is news, not noise.

Known-blocked majors (closed 2026-07-18; dependabot reopens if a compatible version ships):
- **TypeScript 7** — the Go-based tsc crashes `svelte-check@4.7.x` in `pnpm run check`. Wait for svelte-check support.
- ~~Vite 8~~ — resolved: Vite 8 came in with the SvelteKit 3 migration (#89); `main` runs on Vite 8. `vite` is grouped with the Svelte ecosystem in `dependabot.yml`, because Kit and vite-plugin-svelte pin their peer ranges to the Vite major.

**Packages that must move together:** `@graphql-codegen/cli` and `@graphql-codegen/client-preset`. A major of only one of them fails `pnpm codegen` with `Plugin "typed-document-node" validation failed: The "path" argument must be of type string` (#85/#86, 2026-11). Since then `@graphql-codegen/*` is a dependabot group. When a red dependabot PR fails in codegen, check for a missing partner bump first.

**Release-age gate:** pnpm enforces `minimumReleaseAge ≈ 24h` (source not in repo/`.npmrc`/workflows — appears to be a pnpm 11.9 default). A dependabot bump to a package published <24h ago fails install with `ERR_PNPM_MINIMUM_RELEASE_AGE_VIOLATION` (e.g. `@sveltejs/kit@2.70.0`). This is **transient** — it self-heals once the package ages; not a code problem. Mitigated by `cooldown: default-days: 3` in `dependabot.yml`; adding a brand-new dep by hand can still fail CI for a day.

Do **not** merge dependabot major bumps of runtime libs (theme-change, dotenv) without checking — there are no runtime/e2e tests for theme switching or dotenv loading. Check by hand: dotenv is only used as `node -r dotenv/config ./build` in the Dockerfile (dotenv 18 verified 2026-11-28: still loads `.env`, does not override existing env vars, quiet by default). CI-action bumps (docker/*, pnpm/action-setup) are low-risk. See [[glabs-gui-repo]].
