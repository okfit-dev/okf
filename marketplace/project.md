---
type: Project
title: okfit skills marketplace
description: The Claude Code plugin marketplace that lists okfit's agent plugins, and the manifest that defines it.
status: draft
---

# okfit skills marketplace

## Purpose

This repository is a Claude Code plugin marketplace. Its manifest, `.claude-plugin/marketplace.json`, lists the agent plugins for okfit, so a user can add the marketplace once and install any of them by name.

## Boundaries

It owns the manifest and the listing of each plugin: name, source and description. Each plugin's code and release live in the repository that builds it.

## Non-goals

No plugin source and no plugin builds. The marketplace lists no plugins yet.
