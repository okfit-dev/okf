---
type: Roadmap
title: What daily use of the shared bundles shows we could improve
description: A running record of what the software-project types and okfit itself could do better, found while okfit's repositories share their bundles; nothing on it is decided.
status: draft
x-okfit-gate: Every okfit repository mounts the shared bundles, and each entry here is an issue, a Decision or removed.
tags:
  - dx
  - docs
generated:
  by: okfit/claude-code
  at: 2026-12-30T21:20:38Z
x-okfit-integrity:
  generated:
    body: 55ebbf748adaddea
---

# What daily use of the shared bundles shows we could improve

The `software-project` types were designed for one repository with one bundle. The bundles move with the types as they are. What gets in the way is written here first, so that a change to a type rests on several cases and not on one.

## Gate

Every okfit repository mounts the shared bundles, and each entry below has become an issue or a Decision, or was removed because it did not matter.

## Types

Add an entry when a page fits no type well, when two types fit equally, or when a type's guidance did not help. Name the page and say what was missing.

- **Every bundle has a `project` page.** The id `project` is then in every bundle, so `okfit query get project` always needs `--bundle`.
- **A new bundle starts with 24 files,** nearly all of them the empty index of a type that the bundle may never use.

## okfit

- **`okfit bundles add` can pick a name that a bundle of the project has.** A repository called `okf` gets the name of the project's own bundle. It could ask for `--name`.
- **`okfit init --add-bundle` gives every bundle the same description.** An agent chooses a bundle by that line, so the command could ask for one.
- **Other tools read the mounted pages.** okfit hides a clone through `.git/info/exclude`, which many tools do not read. In `website` and `skills` the project's Markdown linter reported errors in the mounted pages, and it is set to fix files too. A line in `.gitignore` solved it, which `okfit bundles add` could write or suggest.
- **A checkout without the mount does not say how to get it.** `okfit validate` says that there are no bundles and exits with 0. It could name `okfit bundles mount`.
- **`okfit bundles submit` carries only files of the bundles.** Renaming a bundle also changes the `README.md` and `CLAUDE.md` of the shared repository, so that needed an ordinary pull request.
- **`okfit bundles settle` leaves the deleted branch's name in the checkout,** as `origin/okf/<topic>`.
- **Moving a bundle to another repository is work by hand.** Each path to code becomes a named reference, and that change alone voids the human verification of the page.
- **Nothing ties a page change to the code change it describes** when the two merge in different repositories.
- **A clash in the merge queue shows late.** GitHub had marked the second of two clashing changes as unmergeable, while `okfit bundles settle --check` still said that it was in the merge queue. It reported the clash after the first one merged.
- **`okfit bundles submit` does not run the linters of the shared repository.** It runs okfit's own checks. A mistake that only the shared repository's Markdown linter finds shows as a failed check of the pull request:

  ```text
  error MD040/fenced-code-language Fenced code blocks should have a language specified
  ```

- **`okfit bundles settle` names the check that sums up the others.** A pull request failed on `Markdown`, and settle named only the required check, `Savvy Web`. It could name each failed check, with a link to its log.
- **`okfit init --add-bundle` adds a bundle only at the root of the repository.** Here the bundles are in `bundles/`, so that other folders at the root are plainly not bundles. The command says to create the folder by hand.
- **`okfit bundles settle` keeps a backup file after the change has merged.** It says that the file may hold edits that are not in the checkout, also when all of them are.
- **No setting says which bundle a project means when none is named.** In a project that mounts several bundles and has none of its own, each command and tool call needs the name. A key such as `default` in `[bundle_set]` could give it, but it assumes that one bundle is the main one, which is only one of many shapes. A few lines in the project's `CLAUDE.md` do the job for now.
- **A named reference cannot be a glob.** The page for the package READMEs names the folder `okfit:packages`, because it cannot name `packages/*/README.md`.
- **Git alone shows the whole shared repository.** Git cannot record which files of a submodule to check out. A clone made without okfit, such as the one that GitHub Actions makes, has the shared repository's own tooling beside the pages.
