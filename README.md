# okfit-dev/okf

okfit's shared [OKF](https://github.com/open-knowledge-format/open-knowledge-format) knowledge bundles. Each top-level directory with an `okfit.toml` is one bundle; the root [`okfit.toml`](okfit.toml) discovers them. Changes merge through the merge queue.

## Development

```bash
pnpm install
pnpm run lint
pnpm run lint:md
pnpm exec okfit validate
```

Pull requests are checked by [`silk.yml`](.github/workflows/silk.yml), which runs
[savvy-web/silk-action](https://github.com/savvy-web/silk-action) with an inline plan. Commits are
conventional and signed off ([DCO](DCO)). See [CONTRIBUTING.md](CONTRIBUTING.md).

The `Silk checks` job is a required status check on `main`, so a pull request merges only when it
passes, both on the pull request and on the merge queue's merged result.
