# Categories

The category list for the Jobs for Adults channel. The page reads the
category list from here, and the updater follows the cutoff and refresh
times per category. Change a value here and the next update follows it —
nothing is hardcoded in the page.

Structure (decided 2 Dec 2026): **Remote** is its own top-level
category. **Government** is a parent with subcategories (General,
Banking, Railway, Teaching). There is NO generic "Private" bucket —
private jobs sit in functional categories (IT & Software, Analytics,
Marketing, Sales, Finance & Accounts, HR, Operations, BPO & Customer
Support, Product, Design/UX, Engineering, Healthcare, Teaching
(Private), Freshers & Internships).

| slug | name | label | cutoff | refresh |
|------|------|-------|--------|---------|
| remote | Remote | Remote | 7 days | 15 min |
| govt | Government | Government | 7 days | 30 min |
| banking | Banking | Government | 7 days | 30 min |
| railway | Railway | Government | 7 days | 30 min |
| teaching | Teaching | Government | 7 days | 30 min |
| it | IT & Software | Functional | 7 days | 15 min |
| analytics | Analytics | Functional | 7 days | 15 min |
| marketing | Marketing | Functional | 7 days | 15 min |
| sales | Sales | Functional | 7 days | 15 min |
| finance | Finance & Accounts | Functional | 7 days | 15 min |
| hr | HR | Functional | 7 days | 15 min |
| operations | Operations | Functional | 7 days | 15 min |
| bpo | BPO & Customer Support | Functional | 7 days | 15 min |
| product | Product | Functional | 7 days | 15 min |
| design | Design / UX | Functional | 7 days | 15 min |
| engineering | Engineering | Functional | 7 days | 15 min |
| healthcare | Healthcare | Functional | 7 days | 15 min |
| teaching-pvt | Teaching (Private) | Functional | 7 days | 15 min |
| freshers | Freshers & Internships | Functional | 7 days | 15 min |

## What the columns mean

- **slug** — the key used in `jobs/<slug>.json` and in the page's rotation.
  Do not rename a slug without renaming its json file too.
- **name** — the label shown on the category chip.
- **label** — Remote, Government, or Functional. Government subcategories
  share the Government label; functional categories share Functional.
- **cutoff** — how far back a job still counts as fresh for ordering and
  the NEW badge. A job stays in the rotation as long as its last date
  hasn't passed — the last date is the hard rule, not the posted date
  (decided 2 Dec 2026: validity governs). 7 days for all categories for
  now; revisitable per category later.
- **refresh** — how often the category's jobs get re-checked against its
  sources. Government categories are notification-driven (new openings
  arrive in bursts), so 30 minutes is enough. Remote and functional
  categories move faster (boards, company career pages, aggregator APIs),
  so 15 minutes.

## Rules (decided)

- Never show a job past its last date — hard rule, all categories.
- "NEW" badge on jobs posted in the last 24 hours.
- Newest first within each category.
- Empty categories (0 open jobs) are skipped in the rotation.
- Rotation: loop each category in order, every job one by one, then the
  next category, then back to the first.
- **Remote wins:** a remote job goes in Remote, never in its functional
  category — even if it is also an IT, Marketing or any other functional
  role. One bucket per job.
- **Dates stack (decided 2 Dec 2026):** show the days-left line and the
  Last Date line ONLY when the job has a last date. A rolling job (no last
  date) shows Date posted only — no days-left line, no Last Date line.
- **Date posted format:** "1st December, 2026 (1 day ago)" — ordinal day,
  full month name, year, then the relative age in brackets.
- **Police / Defence:** planned, but NO source covers it yet — do not add
  it as a live category until a source is found.
- Thin coverage, launch anyway: Healthcare, Teaching (Private), and
  Engineering (mostly MechCareer + MyJobb) have few sources; they stay
  live and grow as sources are added.
