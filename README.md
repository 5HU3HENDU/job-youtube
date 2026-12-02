# Job YouTube — Live Jobs Channel

Living working plan. Edit freely — items marked **DECIDED** are Shiva's calls,
items marked **OPEN** / **PROPOSED** are still to be picked.

## The idea

A YouTube Live channel that shows live job postings on screen, 8am–11pm, every day.
No voiceover — a silent live website with visuals + sounds only. The stream is
discovery; the viewer applies on the official job portal.

Channel #1 of five planned live channels (Stock Market, Indian Politics,
Cricket, Bollywood & Indian movies, Live Job Postings). **DECIDED 2 Dec 2026:
jobs is channel #1** — biggest need, best audience fit (School of Freshers),
first-mover format, year-round demand.

## Format — DECIDED

- **No voiceover.** Visuals + notification/trigger sounds only. Sound design is
  the identity.
- **Hours: 8am–11pm, 15 hours/day**, all channels.
- **One channel at a time**, not all five at once.
- **720p is enough** (~3 Mbps up per stream).
- **Orientation: landscape to start** (DECIDED 2 Dec). Switching to portrait is
  possible anytime — a config change + stream restart (a few minutes), not a
  rebuild; cannot flip mid-stream. Decide by the device split in YouTube Studio:
  if phones dominate, run a portrait trial for a few days and compare
  views/watch time.

## Server — DECIDED: Hetzner

- Buy a cloud server (NOT Shiva's PC, NOT Muse's VM). Requirements: must
  upgrade AND downgrade on the same service, one server for all channels, easy
  to set up.
- **Hetzner — picked 2 Dec** (Shiva: "I obviously want cheap one"). Rescale works
  both ways on the same server/IP **if the disk is kept unchanged when scaling
  up** (disk can never shrink). Every rescale re-prices at the current list
  (Hetzner raised prices twice in 2026 — check price before each resize).
  Console is spartan; signup has strict KYC.
- **Location: Germany/Finland, NOT Singapore.** Singapore includes only 0.5 TB/mo
  traffic (one channel alone uses ~0.6 TB, overage on top); EU includes 20 TB.
  Location doesn't affect viewers — they watch YouTube, not the server.
- **Sizing** (checked 2 Dec, verify at checkout): per channel ≈1.5 cores +
  ~1.5 GB RAM + ~600 GB/mo upload (720p, 15h/day).
  - 1 channel = CX22 (2 vCPU/4 GB, ~€4–5/mo, ~₹400)
  - 2 channels = CX32 (4 vCPU/8 GB, ~€6–8/mo, ~₹600–800)
  - 3–4 channels = CX42 (8 vCPU/16 GB, ~€10–14/mo, ~₹1,000–1,400)
  - All five likely need CX52 (16 vCPU/32 GB, ~€19–29/mo) — confirm when we
    get there.
- YouTube streaming itself is free — total monthly cost is just the server.
- Rejected: Contabo (downgrade is not a direct action — new server + manual
  migrate + new IP); DigitalOcean (same rescale ability, cleanest console, but
  ~6x Hetzner: $48/mo for 4 vCPU/8 GB); AWS EC2 (complex console, ~$120+/mo,
  surprise billing) and Lightsail ($84/mo, resize = snapshot + recreate).

## Pipeline

- Headless Chrome/Chromium renders the live page + ffmpeg encodes 720p and
  pushes RTMP to YouTube. Auto-restart on failure.
- OBS Studio is the heavier alternative (scenes/audio mixing, more CPU, harder
  to automate — and uses Chromium internally for browser source anyway).
  Chrome + ffmpeg to start.
- **Refresh rates:** jobs feed every 15–30 min. Stocks (other channel) fastest
  at 10–30s in market hours; news channels every 5–15 min.

## The jobs feed

Three buckets:

1. **Government jobs (biggest):** UPSC / SSC / IBPS / Railway / state PSCs /
   police / teaching. No clean API — aggregate notifications the way Sarkari
   Result does.
2. **Private jobs via aggregator APIs:** JSearch (Google for Jobs — covers
   LinkedIn / Indeed / Glassdoor / company pages; free tier only 200 req/mo,
   **Pro $25/mo for 10,000 requests** is the realistic cost) or Adzuna (free
   key, but commercial use needs written agreement after a 14-day trial).
3. **Company career pages directly** (ATS endpoints).

- **TRUST RULE: verified sources only, always link to the original posting,
  no fake "earn from home" listings.**
- Demand: "sarkari result" = 101M Google searches/month in India;
  sarkariresult.com ~12.7M visits Oct 2026.

## Website rule — DECIDED (Shiva: "nobody should land on website, that's a YouTube traffic lost")

- **NO website at all.** No companion board, no board link — nothing that
  sends viewers to OUR site.
- The live page exists only as the broadcast visual on the server, never as a
  public site. Same stay-on-YouTube rule for all five channels.
- The job tile on screen carries COMPLETE details (post, department, vacancies,
  qualification, last date, official site address as plain text) so a
  screenshot captures everything; viewers screenshot and apply later directly
  on the official portal.
- Description + pinned comment list the day's jobs as text (no links out);
  Shorts carry top jobs.

## How viewers apply — DECIDED: big APPLY AT line + QR (2 Dec)

- Each job card shows a big **"APPLY AT: ssc.gov.in"** line in large type +
  a plain black-and-white **QR code** in the corner of the card, captioned
  "Scan to apply". Viewer screenshots the card or scans the QR, goes to the
  official site, applies on the official portal.
- Pause + screenshot IS the capture method: pausing is per-viewer (YouTube
  live DVR — the stream continues for everyone else). Job sits on screen
  ~25s, plenty of time to screenshot.
- **QR — BACK IN 2 Dec** (Shiva: "let's use node-qrcode" + "add qr too"):
  generated on the fly in the browser with node-qrcode, `QRCode.toCanvas`
  per job at rotation from the job's official URL, error correction level H,
  plain black on white. **The library is BUNDLED INTO the page file** (v5,
  2 Dec) — no CDN script tag: v4 loaded it from jsdelivr and the QR came
  out blank when the CDN didn't load, with the failure swallowed silently.
  Draw failures now show a visible "QR failed — type the address" state.
  No pre-generated image files, no data URIs — new jobs get a QR instantly.
- NO job code on the card (Shiva: "remove the job ID too"). NO description
  index (Shiva: "no need to provide description"). NO links in the stream
  description (Shiva: "no links in description").
- History: short codes + description index → + big APPLY AT + plain QR →
  QR out → code out → description out → APPLY AT line only → QR back in via
  node-qrcode (on the fly).
- Future options, NOT for launch: ultrasonic audio link (inaudible tone in
  stream audio carrying the link — needs an app on the viewer's phone, YouTube
  audio compression may break it).

## Categories — DECIDED

- **Top-level labels: "Government" and "Private"** (DECIDED 2 Dec).
- **Launch 5 — MVP** (DECIDED 2 Dec; Shiva: "Okay with these five, not happy
  but for mvp we can"):
  1. Government — UPSC, SSC, state PSCs
  2. Banking — IBPS, SBI, RBI
  3. Railway — RRB
  4. Teaching — TET, CTET, state teacher posts
  5. IT & Software — including Data Analyst
- **Expansion after launch** — Police/Defence first, then Sales & Marketing,
  Finance & Accounts, BPO & Customer Support, Healthcare, Other Private.
- **Tile badges:** qualification (10th / 12th / Graduate / ITI / Diploma),
  experience (Freshers welcome / 2+ yrs), location (state for govt jobs, city
  for private). Private tiles also show work mode (WFH / Hybrid / Office) +
  salary.

## Data architecture — DECIDED 2 Dec (Shiva's idea)

The page no longer carries the jobs inside its own code. Three layers:

- **`sources.md`** — every job source: organisation, category, exact
  official application URL. The updater checks these.
- **`categories.md`** — the five categories, each with its cutoff (how far
  back a job still counts as fresh) and refresh time (how often the
  category gets re-checked).
- **`jobs/<slug>.json`** — one file per category (govt, banking, railway,
  teaching, it), each a JSON array of the live listings. The page fetches
  these on every load with a cache-buster (`?t=<timestamp>`) so it always
  uses the latest copy. If a category's file can't load, only that category
  falls back to the page's embedded copy.
- **Updating:** automatic if there's a way, otherwise Muse by hand. No
  reliable automatic route exists for these sources (JS-heavy portals, no
  public APIs, several block automated fetching), so updates are by hand on
  the refresh schedule in `categories.md`.
- **Wording rule (Shiva):** what the card says must match the page the URL
  leads to — title, organisation and vacancy count come straight from the
  official source, never paraphrased or invented.
- **Why:** the sample data baked into the page went stale — an all-links
  check on 2 Dec found 11 of 14 sample jobs already closed or not existing,
  vacancy counts wrong on 7, titles wrong on 3. The json layer means a
  closed job drops out at the next update instead of sitting on screen.

## Screen layout — DECIDED (v9, 2 Dec — the actual broadcast page, nothing else)

The page IS the 16:9 broadcast frame, full-screen. No preview toolbar (Prev /
Pause / Next), no explainer text below the stage — Shiva: "just show me the
page, the actual page you'll build". What he opens is what a viewer sees.

Stripped down: the featured job takes almost the whole 16:9 screen, big type,
nothing else competing with it. No sidebar, no Up Next list, no "Closing soon"
ticker, no "Jobs this week" total box (v1 showed a made-up 23 — counts come
only from the real feed, shown on the category chips). No job code.

- **Top:** category chips in a row, each with its job count (e.g. Government
  24, Banking 12); the on-air category's chip is highlighted.
- **Main:** one big featured job card — post, organisation, vacancies,
  qualification, location, last date + days left, badges (incl. "Freshers
  welcome"), big APPLY AT line + plain QR code in the corner ("Scan to
  apply").
- **Bottom edge:** a thin, subtle progress bar filling over the job's ~25s,
  showing when it will rotate away.
- **Bottom right:** date + time, small and unobtrusive. **Bottom left:**
  "Job X of Y".
- Fit history: v1 clipped the badge row; v2 clipped the apply row (QR
  only a white sliver on Shiva's phone screenshot); v3's removals (QR, code
  block, apply-alt line) freed ~16cqw — then the card went UNDERFULL, a big
  blank white void in the middle (diagnosed on laptop 2 Dec 11:16, Shiva:
  "Why doesn't it look good on laptop screen?"). v4 (Shiva: "fit the things
  comfortably across screen and viewport") scaled type up and brought the QR
  back — but its audit (2 Dec 11:28–11:32) found THREE failures: QR canvas
  blank (CDN library didn't load, failure swallowed silently), rotation
  stalled (requestAnimationFrame pauses in background tabs), middle void
  still there. v5 (Shiva: "Let's fix them all") fixed all three: library
  bundled into the page, rotation on a setInterval + Date.now timer, middle
  restructured as a 2×2 details grid + red deadline panel — but the grid
  OVERFLOWED into the apply block (APPLY AT on top of "All India", badge
  behind the site address, QR over the deadline panel). v6 restructured the
  details band to a single 3-column row and trimmed sizes — desktop clean,
  but phone still overlapped (badge on APPLY AT, deadline panel crossing
  the divider). v7 (current): rows compress (min-height:0 + flex-shrink
  through the column), deadline panel clips internally, and a ≤680px
  container query shrinks title/details/badges/apply/QR together at phone
  widths — no overlap, no empty band, no clipping at desktop or phone
  widths. Font stylesheet preloaded so the title doesn't swap fonts on
  load. v8 (Shiva: "Can we make it little larger", 2 Dec): content scaled
  up ~12% across the board (title 4.8→5.35cqw, APPLY AT 3.8→4.25, QR
  8.2→9.2cqw, phone sizes proportionally up) so the card fills the frame
  more; rows keep flex-shrink/min-height:0 so the larger content compresses
  spacing instead of overflowing. v9 (Shiva, 2 Dec 12:13–12:15): dates
  stack — Date posted / days left / Last Date to Apply, one below another
  in that order, as one dedicated stack replacing the scattered date bits;
  QR bigger (11cqw desktop, still clearly bigger than the old 9.2) and a
  proper layout element with its own space; QR encodes each job's EXACT
  opening URL (verified live: ssc.gov.in/home/apply, upsconline.nic.in).
  2 Dec 12:33: Shiva scanned the TCS job and it still landed on
  tcs.com/careers — the TCS job had no url field, so its QR fell back to
  the domain. Fixed the same day (6 jobs, verified in source): TCS →
  nextstep.tcs.com (TCS NextStep fresher portal), RRB ×4 →
  rrbapply.gov.in (unified RRB portal), SBI Clerk →
  sbi.co.in/web/careers. All-links check the same day: only 3 more exact
  URLs exist (GDS → indiapost.gov.in/gdsonlineengagement, UPTET →
  uptet.upessc.org, DSSSB → dsssbonline.nic.in); the other 11 sites ARE
  their application portals. The phone scan is the real test for the
  fixed URLs. First v9 build overflowed on desktop
  (third stack row cut in half, QR spilling past the card bottom) — fixed
  by trimming title/details/padding/gaps (~4.5cqw recovered vs ~3.7cqw
  overflow); mobile was already fine and untouched.

## Rotation loop — DECIDED

Loop through each category in order, showing every job in that category one by
one until all its jobs are done, then move to the next category; after the last
category, loop back to the first — continuous.

- **Counts shown:** on the featured job — "Job X of Y" (position + category
  total); per-category totals in the side list (e.g. Govt 24, Banking 12,
  Railway 8, Teaching 15, IT 31).
- New jobs arriving mid-loop join their category's queue and the counts update.
- Empty categories (0 new jobs) are skipped in the rotation.
- Featured job rotates ~every 25 seconds, newest + closing-today first.

## Freshness — DECIDED

- **Category-wise day cutoff: 7 days for ALL categories for now**
  (revisitable per category later).
- Within each category: newest first.
- **"NEW" badge** on jobs posted in the last 24 hours.
- **Hard rule: never show a job past its last date** (deadline filter always
  applies, regardless of window).
- Why 7 days not 3: Railway and Teaching can go 3 days without a new
  notification — a 3-day window would leave categories empty.
- **OPEN (Shiva's call, 2 Dec):** with real data, only 6 of 21 verified open
  jobs were posted within 7 days — govt/banking/teaching notifications run
  3–4 weeks by design, so a 7-day hard drop keeps the page thin. Question:
  hard drop, or freshness-only (last date is the hard rule, cutoff drives
  newest-first ordering + NEW badge)? Also open: rolling IT jobs have no
  last date — the dates stack shows "Rolling — apply anytime" or hides the
  days-left line.

## Money (estimates — 2 Dec 2026)

- Education RPM ₹80–120 per 1,000 views (long-form, mostly Indian viewers).
- Jobs viewership benchmark: ~11 lakh/month for a typical 1 lakh–10 lakh
  subscriber channel (Education niche median, TrendReport Nov 2026 — no
  separate "jobs" niche exists; job channels sit in Education).
- At typical-channel size: **~₹90k–1.3 lakh/month from ads alone**, before
  coaching affiliates and lead-gen (where jobs money really lives).
- Same caveats as all channels: on-demand benchmarks — a 24/7 live stream
  earns a bit less per 1,000 views (fewer ads in a live feed) but far longer
  watch time.

## Discoverability

- Live title/description/thumbnail can be edited while streaming (retitle
  through the day with the big story).
- **Shorts/clips cut from the stream are the main funnel** (a single endless
  stream gets no "new upload" boost).
- Seed audience: 14 School of Adults WhatsApp groups.
- Consistent 8am–11pm daily schedule helps the algorithm; live streams get a
  'Live' shelf + home-feed push.

## Launch checklist

1. YouTube channel verified + live streaming enabled (**24h wait** after
   enabling) + stream key — Shiva.
2. Hetzner account + CX22 Germany/Finland — Shiva buys, Muse sets up.
3. Live-mode page for the channel (big tiles, auto-refresh, triggers strip,
   sounds) — Muse.
4. Pipeline on the server (headless Chrome + ffmpeg → YouTube RTMP,
   auto-restart) — Muse.
5. Data feed (see "The jobs feed") — Muse.
6. Private test stream, then public.

## Repo rules

- This repo is the project source of truth. Keys (YouTube stream key, JSearch
  API key) live in a file on the server ONLY — never in the repo, public or
  private.
- One commit per task — batch all changes into a single commit and push once.
- Shiva previews the page as a link in chat (same as other builds), and on
  YouTube once live — never via a public page.
