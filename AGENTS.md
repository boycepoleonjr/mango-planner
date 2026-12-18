<!-- conventions:begin agents-core -->

## Shared rules (conventions v1.10.0)

- Read this file, the README, `package.json` or equivalent, and `.github/workflows/` before changing code. Use the repo's real commands.
- One branch per task (`<type>/<slug>`), Conventional Commits, minimal diffs: no refactors or unrelated edits in a fix PR.
- Open a draft PR after the first commit. Mark it ready for review only when every command below passes and CI is green; AI reviews trigger on ready. Never merge.
- PR description follows `.github/pull_request_template.md`: what, why, every command run with its real pass/fail, risk, and decisions needed.
- Bug fixes add regression tests for every path of the fix (empty, invalid, valid input, and any guard you add), not just the reported repro. See `.claude/skills/fix-with-regression-tests`.
- Files managed by conventions sync are tested upstream in boycepoleonjr/conventions; sync-only PRs should not be asked to add repo-level tests for them.
- Dependency changes are declared openly in the manifest. Never hide a version change in `overrides` or `resolutions` while the manifest claims a different range. See `.claude/skills/dependency-update`.
- Do not pin or cap versions to satisfy conventions or to avoid work; the lockfile and Dependabot own versions. Pin or set a floor only for a documented major security issue, and declare it in the manifest.
- Non-trivial work gets a plan in `docs/specs/` first. End each session with a handoff in `docs/handoffs/YYYY-MM-DD-<topic>.md`.
- No AI attribution in commits, PR bodies or comments.
- Never commit secrets, real customer data or `.env` files. Use synthetic data in tests and fixtures.
- Deploy secrets (cloud tokens, account ids) live only in GitHub Environments restricted to specific branches (plus required reviewers where the plan allows), never as repository or organization secrets. Every job that reads them declares `environment:`; a new deploy branch is added to the environment's branch rule by an owner first; never reference them from `pull_request_target` or at workflow level.
- CI cost (STANDARD CI-8): heavy `pull_request` jobs (build, e2e, deploy previews) skip draft PRs with `if: github.event.pull_request.draft == false` and the workflow lists `ready_for_review` in its `pull_request` types; every `pull_request` workflow sets `concurrency` per workflow and PR number, with `cancel-in-progress` for PR runs only. Never rename a job or check that branch protection requires.
- Standard: https://github.com/boycepoleonjr/conventions/blob/v1.10.0/STANDARD.md

<!-- conventions:end agents-core -->

<!-- conventions:begin agents-review -->

## Review guidelines

For AI reviewers (Codex, Claude, Cursor) and people. Report real defects with a concrete failing scenario. Skip style nits that lint already covers.

Treat as P1 (blocking):

- Secrets, API or write keys, tokens or credentials in source, config or client bundles, even if they look like placeholders.
- User-controlled input (query params, form fields, headers) reaching HTML (`dangerouslySetInnerHTML`, `innerHTML`), SQL, shell commands, redirects or file paths without escaping or validation.
- Personal data (names, emails, phone numbers, addresses, IDs) written to logs, `console.*`, analytics events or error reporters.
- A request or promise with no error handling, where failure shows a success message, leaves the UI stuck or causes an unhandled rejection.
- Validation that an alternate path skips (a second submit button, an API route, a shortcut).
- Version changes hidden in `overrides` or `resolutions`, or any other break of the shared rules above.

Also check:

- Off-by-one errors in indexes, ranges, modulo wraparound and pagination.
- Stale closures in React effects, intervals and handlers; missing cleanup.
- Bug fixes without a regression test for each path of the fix.
- Non-trivial features without a plan in `docs/specs/`.
- In a workflow that runs `anthropics/claude-code-action`, an `actions/checkout` step without `persist-credentials: false`. Any checkout version is fine; flag the missing setting, not the version.

Do not flag behavior-preserving refactors (renames, function style, reordering).

<!-- conventions:end agents-review -->

## Project

Mango Planner is a client-side UI/UX prompt picker: people choose design preferences in plain language and it generates a deterministic, actionable brief for LLM design and coding agents. Configuration and presets live in the browser's localStorage; there is no backend.

- Stack: Next.js 16 (static export, `output: "export"`), React 19, TypeScript, Tailwind CSS 4, Vitest, ESLint, Prettier; pnpm.
- Hosting and deploy: Cloudflare Workers static assets (`wrangler.jsonc`, serves `out/`). `.github/workflows/deploy.yml` deploys on every push to `main` after format, lint, typecheck, test and build pass.
- Default branch and protection: `main`. Branch protection is configured on GitHub, not in this repo.

<!-- conventions:begin agents-commands -->

## Commands

Run all of these before marking a PR ready, and report each with pass/fail:

- install: `pnpm install --frozen-lockfile`
- lint: `pnpm lint`
- typecheck: `pnpm typecheck`
- test: `pnpm test`
- build: `pnpm build`
- audit: `pnpm audit --audit-level high`
- format: `pnpm format:check`

<!-- conventions:end agents-commands -->

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## Repo rules

Repo-specific rules and known issues go here. They override the shared rules where they conflict.

- Audit status (observed 2026-11-13, Node 22, pnpm 10.33.0): `pnpm audit --audit-level high` exits 0 and `pnpm audit --prod` exits 0 with no findings. The full `pnpm audit` exits 1 on one moderate finding: `minimatch@10.2.6` via `eslint` (GHSA-g3hv-75wg-m249, patched `>=11.0.1`; the `eslint` 10 parent range still resolves minimatch 10.x). It is dev-only, parked with Aside, and not hidden in `overrides`. Revisit when `eslint` or `@eslint/config-array` accepts minimatch `>=11.0.1`, or when the advisory changes. The earlier `braces` advisory (GHSA-vfj7-8cjw-p6xm) was withdrawn and no longer appears.
- `deploy.yml` passes `wranglerVersion` to `cloudflare/wrangler-action`. The input is separate from the lockfile, but the install is not: the action reuses the lockfile CLI only when the input equals it, and otherwise runs `pnpm add wrangler@<input>` in the repo ([source at `953926a`](https://github.com/cloudflare/wrangler-action/blob/953926a2e2182532811c01a25e53647d93bf07c0/src/wranglerAction.ts#L90-L176)). `deploy.yml` derives it from the exact `wrangler` version in `package.json` in a workflow step (never hardcode it); `src/lib/deploy-config.test.ts` enforces this. Audit the deploy CLI as well as the lockfile: for a mismatching input, run `pnpm add wrangler@<input>` in a scratch copy of the repo and `pnpm audit` there.
