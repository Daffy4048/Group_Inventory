# QP3 Inventory — Design Document

This document records what the site is meant to be. The designer sets the goals. The coder builds only what is written here or asked for directly.

## Purpose

An inventory management site for the Eichenfield lab, QP3.

## Goals

1. **Auto-populated inventory:** the inventory fills in automatically from the lab's order sheet.
2. **Big-ticket item responsibility:** the site tracks which big-ticket items each person is responsible for, shown on the Members tab. "Big-ticket" means expensive; the tentative cutoff is over $1,000.
3. **Search and filter:** the inventory is easy to search and to filter, for example by vendor or category.
4. **Vendor links:** every part number links directly to the part's page on the vendor's site, when such a page exists.
5. **"Order again?" button:** reorders a part using the existing Claude ordering job.
6. **"3D print?" button:** sends a part to a 3D print job. That job hasn't been designed yet.
7. **Approval reminders to Matt:** at 9:00 PM, Matt is automatically sent Slack messages about items waiting for approval. Messages go out only when something is actually waiting. The order sheet shows what is waiting. This uses a mix of Claude and a Slack bot.
8. **Barcode check-in:** for parts that can carry a barcode, scan the part and then scan the barcode of the drawer it's going into. The part's location updates, keeping the inventory current.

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

## Inventory structure

```
Person
├── Test bed(s) they own
├── Items that are theirs but aren't capital equipment
└── Capital equipment

Test bed (treated almost like its own person)
├── Owner(s): one person, or shared by several
└── Parts that belong only to this test bed
      - can never move to general-use inventory (funding rules)

General-use parts (not assigned to a person)
  e.g. fibers, BNC cables
  - some tracked by exact count, some not
  - counting is set mainly by category, with per-part overrides
  - commonly used items are the ones counted; the lab decides which,
    not the coder

Tools
  - each tool's location (where to find it)
```

### Big-ticket vs. capital equipment

- **Big-ticket:** mainly means expensive. The tentative cutoff is anything over $1,000.

These are two separate labels that overlap, like a Venn diagram. An item can be big-ticket, capital equipment, both, or neither.

- **Example:** an expensive oscilloscope that moves between setups is big-ticket. It is *not* capital equipment, because several setups use it.

## Inventory data

What is tracked for each item: _TBD_. The goals imply at least:
- part number
- vendor
- category
- a vendor link, when available
- who is responsible, for big-ticket items
- owner and test bed, for items under a person
- count, for general-use parts that are counted exactly
- location (drawer), for tools and for barcoded parts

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
- **"Big-ticket" cutoff:** over $1,000 is tentative. Confirm the final number.## Status

Design only. None of the goals above has been built yet.

## Workflow

- The designer decides what gets built. The coder implements only what is asked and asks when something is unclear.
- Commits go straight to `main`, with no branches. Every change is committed and pushed as soon as it's made.
