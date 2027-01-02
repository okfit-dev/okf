---
type: Decision
title: Evals have a repository of their own, apart from the integration worlds
description: okfit-dev/evals grades what an agent does with okfit's plugin and owns its fixtures; okfit-dev/integration compares what okfit itself reports.
status: draft
tags:
  - architecture
  - testing
sources:
  - resource: https://github.com/okfit-dev/okfit/issues/791
    title: The epic for the evals, with the design's limits.
generated:
  by: okfit/claude-code
  at: 2027-01-02T01:55:43Z
x-okfit-integrity:
  generated:
    body: ee14dc51bef38945
---

# Evals have a repository of their own, apart from the integration worlds

## Context

Two questions need a project in a known state. Does okfit report the same as before? Does an agent with okfit's plugin do the right thing? The first plan answered both from the world branches of `okfit-dev/integration`.

The answers differ in kind. okfit gives one report for one project, so a single difference is a fault. An agent gives another answer on each try, so only a rate over several trials means something, and each trial costs money.

## Decision

`okfit-dev/evals` holds the evals: the cases, the checks, the runner and the scorecards. `okfit-dev/integration` holds the worlds and their expected reports ([the roadmap](../roadmaps/integration-worlds.md)).

The evals repository owns its fixtures and starts no case from a world branch. Its bundle is `evals`, in the same knowledge repository as this one.

## Alternatives rejected

- **Cases that start from the world branches.** A world changes when okfit's reports need a new case. Each such change would also change what an agent is asked to work on, and scores from before and after could not be compared.
- **Evals inside the monorepo.** An agent that improves the plugin could then read the cases it is graded on, and the skills would learn the cases.
- **The evals that Claude Code has for plugins.** They cannot grade the files with okfit's own validator, and they compare a plugin with none, not with another version of itself.

## Consequences

- Each repository can change its projects for its own reasons.
- Two sets of made-up city guides exist. Both use the published plugin `@okfit/city-guides`, so the types are written once.
- A change to okfit's config format may need an edit in both repositories.
