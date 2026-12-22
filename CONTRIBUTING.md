# Contributing

Thank you for your interest in contributing.

- Open a pull request against `main` from a branch of this repository. The Savvy Web bot does not
  check pull requests from forks, so they cannot merge. It checks the others through
  [`silk.yml`](.github/workflows/silk.yml): conventional commits, the pull request
  title, the DCO sign-off, markdown lint, Biome and `okfit validate`. `Savvy Web` is the
  required check.
- Write commit messages as [Conventional Commits](https://www.conventionalcommits.org/).
  The `commit-msg` hook checks them locally.
- Sign off every commit (`git commit -s`) to certify the [Developer Certificate of Origin](DCO).
- Run `pnpm install` first; it installs the git hooks.

By contributing you agree that your contributions are licensed under the [MIT License](LICENSE)
and that you follow the [Code of Conduct](CODE_OF_CONDUCT.md).
