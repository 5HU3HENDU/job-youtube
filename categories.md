# Categories

The five launch categories for the Jobs Live channel. The page reads the
category list from here, and the updater follows the cutoff and refresh
times per category. Change a value here and the next update follows it —
nothing is hardcoded in the page.

Top-level labels: **Government** and **Private**. The five launch
categories sit under them (Government, Banking, Railway, Teaching are
Government; IT & Software is Private).

| slug | name | label | cutoff | refresh |
|------|------|-------|--------|---------|
| govt | Government | Government | 7 days | 30 min |
| banking | Banking | Government | 7 days | 30 min |
| railway | Railway | Government | 7 days | 30 min |
| teaching | Teaching | Government | 7 days | 30 min |
| it | IT & Software | Private | 7 days | 15 min |

## What the columns mean

- **slug** — the key used in `jobs/<slug>.json` and in the page's rotation.
  Do not rename a slug without renaming its json file too.
- **name** — the label shown on the category chip.
- **cutoff** — how far back a job still counts as fresh. A job posted more
  than this many days ago drops out of the rotation, even if its last date
  hasn't passed. 7 days for all categories for now; revisitable per
  category later.
- **refresh** — how often the category's jobs get re-checked against its
  sources. Government, Banking, Railway and Teaching are
  notification-driven (new openings arrive in bursts), so 30 minutes is
  enough. IT & Software moves faster (company career pages, aggregator
  APIs), so 15 minutes.

## Rules (decided)

- Never show a job past its last date — hard rule, all categories.
- "NEW" badge on jobs posted in the last 24 hours.
- Newest first within each category.
- Empty categories (0 open jobs) are skipped in the rotation.
- Rotation: loop each category in order, every job one by one, then the
  next category, then back to the first.
- Expansion after launch, in order: Police/Defence first, then Sales &
  Marketing, Finance & Accounts, BPO & Customer Support, Healthcare,
  Other Private.
