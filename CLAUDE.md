# CLAUDE.md

okfit-dev's knowledge repository: each folder at the root with an `okfit.toml` is one OKF bundle, for one domain. `.config/okfit.toml` discovers them.

- `tooling/` is the okfit monorepo, `website/` is okfit.dev, `marketplace/` is `okfit-dev/skills` and `evals/` is `okfit-dev/evals`. A page goes in the bundle of the repository whose work would make it wrong. What affects several repositories goes in `tooling/`.
- What the types or okfit could do better goes in `tooling/roadmaps/improvements-from-daily-use.md`, with the page that showed it.
- Each bundle starts at its own `index.md`; validate them all with `pnpm exec okfit validate`. Main merges through the merge queue.
- The Savvy Web bot plans the checks and dispatches `.github/workflows/silk.yml`, which runs `savvy-web/silk@dev`
  (unreleased). The plan comes from the bot's recipe, not from this repository.
- Commits are conventional and DCO signed off; never commit on `main`.
- Lint with `pnpm run lint` and `pnpm run lint:md`.
