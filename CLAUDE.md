# CLAUDE.md

okfit-dev's knowledge repository: one OKF bundle per top-level directory (`okfit/` today), discovered by the root `okfit.toml`.

- Each bundle starts at its own `index.md`; validate them all with `pnpm exec okfit validate`. Main merges through the merge queue.
- The Savvy Web bot plans the checks and dispatches `.github/workflows/silk.yml`, which runs `savvy-web/silk@dev`
  (unreleased). The plan comes from the bot's recipe, not from this repository.
- Commits are conventional and DCO signed off; never commit on `main`.
- Lint with `pnpm run lint` and `pnpm run lint:md`.
