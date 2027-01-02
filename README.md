# okfit-dev/okf

okfit's shared [OKF](https://github.com/open-knowledge-format/open-knowledge-format) knowledge bundles. Each folder at the root with an `okfit.toml` is one bundle, and [`.config/okfit.toml`](.config/okfit.toml) discovers them. Changes merge through the merge queue.

| Bundle | What it covers |
| --- | --- |
| [`tooling`](tooling/index.md) | The [okfit monorepo](https://github.com/okfit-dev/okfit), and what affects several of okfit's repositories |
| [`website`](website/index.md) | [okfit.dev](https://okfit.dev), the documentation site |
| [`marketplace`](marketplace/index.md) | The [plugin marketplace](https://github.com/okfit-dev/skills) |
| [`evals`](evals/index.md) | The [evals](https://github.com/okfit-dev/evals) that score how well an agent works with the plugin |

Every okfit repository can mount all of them. Add a bundle when it has its first page.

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
