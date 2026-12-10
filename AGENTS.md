# Repository guide

## Ownership

This repository owns reusable Vue components, visual primitives, and generic UI behavior. API calls, investment workflows, provider orchestration, and application-specific decisions belong to consumers.

## Source map and contracts

`packages/` contains the UI primitives and UI kit; `packages/ui-kit/src/file-uploader/index.ts` is the package entry point named by the repository audit. `docs/` documents usage and `scripts/public-ui/` verifies the packed public surface. Preserve public exports and avoid application-specific workflow logic.

## Verification

The assigned check role is `ts_vue_check`. Use `pnpm@10.34.7` from the package metadata. Existing checks include `pnpm run test:public-ui` and `pnpm run check`; the latter builds package outputs and runs recursive checks sequentially. Do not run `pack` because it creates release output, and do not install dependencies.
