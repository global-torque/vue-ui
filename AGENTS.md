# Repository guide

## Ownership

This repository owns reusable Vue components, visual primitives, and generic UI behavior. API calls, investment workflows, provider orchestration, and application-specific decisions belong to consumers.

## Applicable skills

Before planning, implementation, testing, or review of relevant work, load and apply matching skills in your own session: `open-source-quality-steward` for package or public API work, `vue-core` for Vue components, `vue-testing` for Vue tests, and `playwright` for browser checks.

## Framework and technical-review evidence

For Vue component or build behavior, read focused framework or library docs for the version resolved by the affected package. Check that package's `package.json` and `pnpm-lock.yaml`; distinguish its Vue peer range from its resolved development version. When a compatibility claim crosses a package boundary, also inspect the consuming app's resolved Vue version. Every technical role, including architecture and technical reviewers, follows the workspace Framework documentation and skill evidence rule in its own session and records actual skill IDs, exact references and pins, and the concrete constraint or reuse decision each informed. Missing required evidence makes a technical review inconclusive under the workspace Technical review evidence rule.

## Source map and contracts

`packages/` contains `@global-torque/ui-primitives` and `@global-torque/ui-kit`; each package defines explicit named subpath exports in its own `package.json`, and neither defines a package-root (`.`) export. `packages/ui-kit/src/file-uploader/index.ts` backs only the `./file-uploader` subpath, not a package-wide entry. `docs/` documents usage and `scripts/public-ui/` verifies the packed public surface. Preserve public exports and avoid application-specific workflow logic.

## Verification

The assigned check role is `ts_vue_check`. Use `pnpm@10.34.7` from the package metadata. Existing checks include `pnpm run test:public-ui` and `pnpm run check`; the latter builds package outputs and runs recursive checks sequentially. Do not run `pack` because it creates release output, and do not install dependencies.

## Agent responsibilities

Resolve agents and skills by ID through OpenCode discovery. Read references relative to the loaded skill's base directory.

| Step or responsibility | Agent source |
| --- | --- |
| Primary-owned steps and decisions | `primary`: [AGENTS.md](./AGENTS.md) |
| Research report required before complexity assessment | `scout` |
| Approved review remediation | `fixer` |
| Specialist review (optional) | `review` |
| Independent report synthesis | `review-consensus` |
| Repository verifications | `ts_vue_check` |
| Execute required checks | `ts_vue_check` |
| Review-fix verification only | `verify` |
| Test-value review | `test-value-review` |
