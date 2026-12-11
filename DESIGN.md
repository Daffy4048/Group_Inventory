# QP3 Inventory — Design Document

This document records what the site is meant to be. The designer sets the goals. The coder builds only what is written here or asked for directly.

## Purpose

An inventory management site for the Eichenfield lab, QP3.

## Goals

1. **Auto-populated inventory:** the inventory fills in automatically from the lab's order sheet.
2. **Big-ticket item responsibility:** the site tracks which big-ticket items each person is responsible for, shown on the Members tab. What counts as "big-ticket" will be decided later.
3. **Search and filter:** the inventory is easy to search and to filter, for example by vendor or category.
4. **Vendor links:** every part number links directly to the part's page on the vendor's site, when such a page exists.
5. **"Order again?" button:** reorders a part using the existing Claude ordering job.
6. **"3D print?" button:** sends a part to a 3D print job. That job hasn't been designed yet.
7. **Approval reminders to Matt:** at 9:00 PM, Matt is automatically sent Slack messages about items waiting for approval. This uses a mix of Claude and a Slack bot.

## Users

_TBD_

## Pages

The site has a tab bar across the top.

| Tab      | Purpose |
|----------|---------|
| General  | Landing tab; shows the "QP3 Inventory" title. Otherwise _TBD_ |
| Members  | Big-ticket items each person is responsible for (Goal 2) |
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
- **Approval reminders:** Claude plus a Slack bot message Matt at 9:00 PM about items waiting for approval.
- **Constraint:** GitHub Pages serves public static files, so no secrets (API keys, tokens) can go in the site's code. Reaching the jobs will need a step between the site and the jobs.
- **Unknowns:**
  - How the jobs are started.
  - What data they need from the site.

## Hosting

- Static site (HTML/CSS/JS) on GitHub Pages, from `main` of `Daffy4048/Group_Inventory`.
- There is no backend.

## Open questions

- **Order sheet:** the designer will provide a link when it becomes relevant.
- **"Big-ticket" definition:** to be decided later.
- **Approval reminders:** does the message go out every day, or only when something is waiting? What exactly is waiting for approval: orders placed through "Order again?", 3D print requests, or something else?

## Status

Design only. None of the goals above has been built yet.

## Workflow

- The designer decides what gets built. The coder implements only what is asked and asks when something is unclear.
- Commits go straight to `main`, with no branches. Every change is committed and pushed as soon as it's made.
