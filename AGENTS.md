# Repository guide

## Ownership

This repository owns reusable Vue components, visual primitives, and generic UI behavior. API calls, investment workflows, provider orchestration, and application-specific decisions belong to consumers.

## Applicable skills

Before planning, implementation, testing, or review of relevant work, load and apply matching skills in your own session: `open-source-quality-steward` for package or public API work, `vue-core` for Vue components, `vue-testing` for Vue tests, and `playwright` for browser checks.

## Source map and contracts

`packages/` contains `@global-torque/ui-primitives` and `@global-torque/ui-kit`; each package defines explicit named subpath exports in its own `package.json`, and neither defines a package-root (`.`) export. `packages/ui-kit/src/file-uploader/index.ts` backs only the `./file-uploader` subpath, not a package-wide entry. `docs/` documents usage and `scripts/public-ui/` verifies the packed public surface. Preserve public exports and avoid application-specific workflow logic.

## Verification

The assigned check role is `ts_vue_check`. Use `pnpm@10.34.7` from the package metadata. Existing checks include `pnpm run test:public-ui` and `pnpm run check`; the latter builds package outputs and runs recursive checks sequentially. Do not run `pack` because it creates release output, and do not install dependencies.
