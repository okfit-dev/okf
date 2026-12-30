# CLAUDE.md

okfit-dev's knowledge repository: one OKF bundle per directory of `bundles/`, each for one domain, discovered by the root `okfit.toml`.

- `bundles/tooling/` is the okfit monorepo, `bundles/website/` is okfit.dev and `bundles/marketplace/` is `okfit-dev/skills`. A page goes in the bundle of the repository whose work would make it wrong. What affects several repositories goes in `bundles/tooling/`.
- What the types or okfit could do better goes in `bundles/tooling/roadmaps/improvements-from-daily-use.md`, with the page that showed it.
- Each bundle starts at its own `index.md`; validate them all with `pnpm exec okfit validate`. Main merges through the merge queue.
- The Savvy Web bot plans the checks and dispatches `.github/workflows/silk.yml`, which runs `savvy-web/silk@dev`
  (unreleased). The plan comes from the bot's recipe, not from this repository.
- Commits are conventional and DCO signed off; never commit on `main`.
- Lint with `pnpm run lint` and `pnpm run lint:md`.
