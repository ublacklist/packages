# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

## Project Overview

This repository is a pnpm monorepo of packages extracted from the [uBlacklist](https://github.com/iorate/ublacklist) browser extension: `@ublacklist/match-pattern`, `@ublacklist/ruleset`, and `@ublacklist/serpinfo`. It also publishes the agent skills `ublacklist-ruleset` and `ublacklist-serpinfo`.

## Verifying Changes

After editing, run `pnpm check` and `pnpm test`.

## Coding Style

Do not write doc comments (`/** */`).

## Changesets

Add a changeset for a change that reaches the developers who use the packages from npm, and for no other change. Agent skills get none: changesets do not version them.

Write the summary as a sentence in the past tense, although the older entries in the changelogs are imperative.
