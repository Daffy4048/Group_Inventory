# QP3 Inventory — Design Document

This document records what the site is meant to be. The designer sets the goals. The coder builds only what is written here or asked for directly.

## Purpose

An inventory management site for the Eichenfield lab.

## Goals

1. **Auto-populated inventory:** the inventory fills in automatically from the lab's order sheet.
2. **Big-ticket item responsibility:** the site tracks which big-ticket items each person is responsible for, shown under users. What counts as "big-ticket" is _TBD_.
3. **Search and filter:** the inventory is easy to search and to filter, for example by vendor or category.
4. **Vendor links:** every part number links directly to the part's page on the vendor's site, when such a page exists.
5. **"Order again?" button:** reorders a part using the existing Claude ordering job.
6. **"3D print?" button:** sends a part to a 3D print job. That job hasn't been designed yet.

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

What is tracked for each item: _TBD_. The goals imply at least:
- part number
- vendor
- category
- a vendor link, when available
- who is responsible, for big-ticket items

## Look and feel

_TBD_

## Claude jobs

- **Ordering job:** already exists. It will be triggered by the "Order again?" button.
- **3D print job:** will be designed later. It will be triggered by the "3D print?" button.
- **Constraint:** GitHub Pages serves public static files, so no secrets (API keys, tokens) can go in the site's code. Reaching the jobs will need a step between the site and the jobs.
- **Unknowns:**
  - How the jobs are started.
  - What data they need from the site.

## Hosting

- Static site (HTML/CSS/JS) on GitHub Pages, from `main` of `Daffy4048/Group_Inventory`.
- There is no backend.

## Open questions

- Where does the order sheet live (Google Sheets, Excel/OneDrive, something else), and what are its columns?
- How is a "big-ticket" item defined?
- Does "under users" mean the Members tab?
- What does the "QP3" in the site title refer to?

## Status

Design only. None of the goals above has been built yet.

## Workflow

- The designer decides what gets built. The coder implements only what is asked and asks when something is unclear.
- Commits go straight to `main`, with no branches. Every change is committed and pushed as soon as it's made.
