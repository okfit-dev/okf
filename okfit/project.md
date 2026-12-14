---
type: Project
title: okfit shared knowledge
description: Knowledge that spans okfit's repositories, kept as one OKF bundle that each repository can mount.
status: draft
---

# okfit shared knowledge

## Purpose

This bundle holds what is true across okfit's repositories rather than inside one of them: decisions and
conventions that the okfit monorepo, the website, the skills marketplace, the action and the integration worlds
all follow. A repository mounts it read-only through its okfit config.

## Boundaries

It owns cross-repository knowledge. Each repository keeps its own bundle for what is local to it, and moves a
concept here only when a second repository depends on it.

## Non-goals

No code, and no copy of a concept that belongs to one repository.
