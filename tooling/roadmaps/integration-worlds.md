---
type: Roadmap
title: Integration worlds, from okfit's own repository to a city-guide organization
description: "The forward work for the end-state-first work model: an okfit-dev/integration repository whose worlds hold a bundle set and the report okfit is expected to produce, for okfit-dev/action's integration tests to run against. World one is okfit's own repository; a far-future world, open-city, exercises plugin loading, shared facets and document-domain rules."
status: draft
x-okfit-gate: okfit-dev/integration has a world one branch (okfit's own repository) with an expected report, and okfit-dev/action's integration tests run against it and fail on a difference.
stale_after: 2027-02-13T00:00:00Z
tags:
  - architecture
  - testing
  - ci
sources:
  - id: owner-2026-12-13
    resource: conversation with the repository owner, 2026-12-13
    author: human:spencer
    last_modified: "2026-12-13"
generated:
  by: okfit/claude-code
  at: 2027-01-02T01:55:43Z
x-okfit-integrity:
  generated:
    body: 00b6741b9299965d
---

# Integration worlds, from okfit's own repository to a city-guide organization

## Gate

[Work is planned as slices toward end-state worlds, and every feature is
represented in the fact graph before its logic](../decisions/end-state-first-work-model.md)
makes a world the unit of planning. This roadmap lists the worlds and the steps
before the first one. It sits beside [Several bundles, mounted bundles and
visibility](multi-bundle-sets.md), whose epic is the work the first multi-bundle
worlds will measure.

## Where the worlds live

The `okfit-dev` GitHub organization was created on 2026-12-13 in the savvy-web
enterprise and is managed from savvy-web/infra.[^owner-2026-12-13] Its repository
`okfit-dev/integration` holds the worlds. A world is a project at a fixed commit, on a `world/<name>` branch there or in another repository. The reports that okfit is expected to produce on it are on `main`, in `worlds/<name>/expected/`.

Four worlds exist: `okfit-repo`, `broken`, `city-guide` and `city-visitor`. `pnpm worlds check` there runs an okfit on them and shows every difference. The integration tests of `okfit-dev/action` are to run against them too, and do not yet. The evals of the agent plugin have [a repository and fixtures of their own](../decisions/evals-repository.md).

## Worlds

### World one: okfit's own repository

Built, as `okfit-repo`. Its expected results were known, so it pins current behavior first, and it gave the format of the expected reports its first user.

### A far-future world: open-city

An organization publishes city travel guides as OKF bundles. One repository
holds `nyc`, `chicago` and `la`, each a bundle with its own `okfit.toml`. A
format plugin declares the types and facets:

- Types: Restaurant, Sightseeing and Hotel.
- Shared facets: neighborhood and price range.
- Type facets: cuisine (multi-valued), kid-friendly, takeout and alcohol.
- A neighborhood list that each bundle's config fills, so NYC has no "Foobar".
- Body rules: a Restaurant needs a Description of at least N words; Menu is
  optional; Sightseeing may have "Prepare for Your Trip".

Part of it is built: `city-guide` and `city-visitor` use the published plugin `@okfit/city-guides`, which has these types, and a neighborhood list in each bundle's config.

It exercises:

- Plugin loading. Decided since: a plugin is one module that the project declares, and declaring it is trusting it ([the Decision](../decisions/declared-plugins.md)).
- Shared facets across bundles of one set.
- Config-filled slots, where the plugin declares a facet and each bundle's
  config supplies its allowed values.
- Rules in the document domain (the body checks above), scoped by type. A type's
  document shape covers required and optional sections; the check of a section's
  word count is registered as `planned`.

## Next steps

1. **The representation pass.** Stub facts and checks, reporting not implemented, for what is still ahead: markdownlint-style rules (issue 738) and STE (issue 743). Multi-bundle mounts and plugins are built.
2. **The tests of the action.** Run the integration tests of `okfit-dev/action` against world one, and fail on a difference. That closes the gate.

Later worlds are added when a feature's end state needs one; open-city is held
as the far end that tests the design, not as queued work.

[^owner-2026-12-13]: conversation with the repository owner, 2026-12-13
