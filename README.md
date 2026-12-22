# okfit-dev/okf

okfit's shared [OKF](https://github.com/open-knowledge-format/open-knowledge-format) knowledge bundles. Each top-level directory with an `okfit.toml` is one bundle; the root [`okfit.toml`](okfit.toml) discovers them. Changes merge through the merge queue.

## Development

```bash
pnpm install
pnpm run lint
pnpm run lint:md
pnpm exec okfit validate
```

The Savvy Web bot checks pull requests, the merge queue's merged results and commits on `main`. It
dispatches [`silk.yml`](.github/workflows/silk.yml), which runs the bot's plan with
[savvy-web/silk](https://github.com/savvy-web/silk) and reports each check back. Commits are
conventional and signed off ([DCO](DCO)). See [CONTRIBUTING.md](CONTRIBUTING.md).

`Savvy Web` is the required check on `main`, so a pull request merges only when it passes, both on the
pull request and in the merge queue.
