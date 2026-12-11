# QP3 Inventory — Design Document

This document records what the site is meant to be. The designer sets the goals. The coder builds only what is written here or asked for directly.

## Purpose

An inventory site for the QP3 lab.

## Users

_TBD_

## Pages

The site has a tab bar across the top.

| Tab      | Purpose |
|----------|---------|
| General  | Landing tab; shows the "QP3 Inventory" title. Otherwise _TBD_ |
| Members  | _TBD_ |
| Filler 1 | Placeholder; purpose _TBD_ |
| Filler 2 | Placeholder; purpose _TBD_ |
| Filler 3 | Placeholder; purpose _TBD_ |

## Inventory data

What is tracked for each item: _TBD_

## Look and feel

_TBD_

## Future: Claude jobs for ordering parts

- **Goal:** connect the site to existing custom Claude jobs so ordering parts is painless.
- **Status:** not being built yet. Current work must not block it.
- **Constraint:** GitHub Pages serves public static files, so no secrets (API keys, tokens) can go in the site's code. Reaching the jobs will need a step between the site and the jobs.
- **Unknowns:**
  - How the jobs are started.
  - What data they need from the site.

## Hosting

- Static site (HTML/CSS/JS) on GitHub Pages, from `main` of `Daffy4048/Group_Inventory`.
- There is no backend.

## Workflow

- The designer decides what gets built. The coder implements only what is asked and asks when something is unclear.
- Commits go straight to `main`, with no branches. Every change is committed and pushed as soon as it's made.
