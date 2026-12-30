---
type: Project
title: okfit shared knowledge
description: Knowledge that spans okfit's repositories, kept as one OKF bundle that each repository can mount.
status: draft
---

# okfit shared knowledge

## Purpose

This repository holds the knowledge of okfit's repositories in one place: the okfit monorepo, the website, the skills marketplace, the action and the integration worlds. Each repository mounts the bundles it needs through its okfit config, and sends its page changes back with `okfit bundles submit`.

## Boundaries

Each bundle is one folder at the top level, with its own `okfit.toml`. This one, `okfit`, will hold the pages of the okfit monorepo. The others get a folder beside it.

The bundles move here one at a time. Until a repository's bundle has moved, the `okf/` folder in that repository is the one to read and change.

## Non-goals

No code. A page that describes code names it with a reference to the repository that holds it, and does not copy it.
