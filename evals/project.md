---
type: Project
title: okfit evals
description: The repository that scores how well an agent works in an okfit project with okfit's agent plugin, and what it owns.
status: draft
---

# okfit evals

## Purpose

`okfit-dev/evals` answers one question about a change to okfit's agent plugin: does an agent do the right thing more often than before? A case gives an agent a small project and a request. Checks then grade what it left behind.

## Boundaries

The repository owns:

- **The cases.** Each has a request in a user's words, the right answer, and the checks that grade it. A case belongs to a behavior: finding pages, writing pages, or what an agent must never do.
- **The fixtures.** The made-up projects that the cases start from. They install okfit from npm, as a user does.
- **The harness.** The library of checks, and the script that validates the fixtures. The runner and the scorecards will be part of it, and do not exist yet.

The plugin's skills, hooks and agents belong to `okfit-dev/okfit`. A case that shows a fault there leads to an issue there.

`okfit-dev/integration` compares what okfit itself reports. [Evals have a repository of their own](../tooling/decisions/evals-repository.md) says why the two are apart.

## Rules for a grade

- Checks read the files, okfit's own report, the recorded tool calls and the final answer. They never use the agent's account of its work.
- Cases and checks do not depend on the runner, so they outlive it.
- Fixtures hold no real data, and saved evidence holds no credential.

## Non-goals

- No eval runs in CI for now, as each run costs money.
- No tests of okfit's output, and no okfit code.
- No public comparison of models.
