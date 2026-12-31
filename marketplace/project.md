---
type: Project
title: okfit skills marketplace
description: The marketplace that lists okfit's agent plugins for Claude Code and GitHub Copilot, and the manifests that define it.
status: draft
---

# okfit skills marketplace

## Purpose

This repository is a plugin marketplace for Claude Code and GitHub Copilot. Two manifests list the agent plugins for okfit: `.claude-plugin/marketplace.json` for Claude Code and `.github/plugin/marketplace.json` for Copilot. A user adds the marketplace once and installs a plugin by name.

The marketplace lists one plugin, `okfit`. Each manifest names the commit of `okfit-dev/okfit` that has the plugin's build.

## How a release arrives

When `okfit-dev/okfit` releases `@okfit/ai-plugins`, its workflow `skills-marketplace.yml` starts `update-okfit-plugin.yml` in this repository with the released commit. That workflow opens a pull request that moves both manifests to the commit. The pull request merges by itself when its checks pass. A person can also start the workflow by hand with a commit.

## Boundaries

It owns the two manifests and the listing of each plugin: name, source and description. Each plugin's code and release live in the repository that builds it.

## Non-goals

No plugin source and no plugin builds.
