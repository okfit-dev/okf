# CLAUDE.md

okfit-dev's knowledge repository: one OKF bundle per top-level directory (`okfit/` today), discovered by the root `okfit.toml`.

- Each bundle starts at its own `index.md`; validate them all with `pnpm exec okfit validate`. Main merges through the merge queue.
- Pull requests run `.github/workflows/silk.yml`: `savvy-web/silk-action@dev` (unreleased) with an inline plan.
  Keep the plan's operations in step with the checks described in CONTRIBUTING.md.
- Commits are conventional and DCO signed off; never commit on `main`.
- Lint with `pnpm run lint` and `pnpm run lint:md`.
