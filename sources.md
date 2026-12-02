# Job Sources

Every place the Jobs for Adults channel pulls openings from. One line per source:
the organisation, the category it feeds, and the exact official page where
a viewer applies. The updater checks these sources and rewrites
`jobs/<slug>.json`; the page displays whatever the json says.

## How updating works

There is **no reliable automatic pull** for these sources: the government
portals are JavaScript-heavy with no public API, and several of them block
automated fetching outright (they don't resolve or return 403/404 to
non-browser requests). So updates are done **by hand**, on the refresh
schedule in `categories.md`: check each source, copy what is actually open,
drop what closed. If a clean automatic route ever appears for a source
(an official API or a stable feed), note it next to that source and switch
that source to automatic.

## Rules for every job in the json

- **Wording matches the source.** The title, organisation name and vacancy
  count on the card are the official wording from the source page — never
  paraphrased, never invented. If the source doesn't state a vacancy count,
  say "Multiple openings" (IT) or "Eligibility test" (TET/CTET) — never
  invent a number.
- **Apply URL is the exact application page**, not a generic homepage.
  Where a distinct application portal exists, the QR encodes that portal.
  Where the source site IS the application portal, the site itself is the
  URL.
- **Never show a job past its last date.** A closed job is removed at the
  next update, not left in with an old date.
- **No fake listings.** Verified official sources only, always link to the
  original posting.

## Government (`jobs/govt.json`)

| Organisation | Category | Exact application URL | Notes |
|---|---|---|---|
| Staff Selection Commission | govt | https://ssc.gov.in/home/apply | SSC's Apply page, lists all live exams (CGL, GD Constable, etc.) |
| Union Public Service Commission | govt | https://upsconline.nic.in | UPSC online application portal |
| UP Public Service Commission | govt | https://uppsc.up.nic.in | Applications only via OTR on the UPPSC homepage; no deeper URL |
| India Post (Gramin Dak Sevak) | govt | https://indiapost.gov.in/gdsonlineengagement | GDS online engagement portal |

## Banking (`jobs/banking.json`)

| Organisation | Category | Exact application URL | Notes |
|---|---|---|---|
| Institute of Banking Personnel Selection | banking | https://ibps.in | CRP apply links live on the ibps.in homepage; no deeper URL |
| State Bank of India | banking | https://sbi.co.in/web/careers | SBI Careers, Current Openings — the Junior Associates Apply Online link lives here |
| Reserve Bank of India | banking | https://rbi.org.in | Apply link ("Recruitment for the Post of Assistant") sits on the RBI homepage; the application itself runs on IBPS's registration system |

## Railway (`jobs/railway.json`)

| Organisation | Category | Exact application URL | Notes |
|---|---|---|---|
| Railway Recruitment Board | railway | https://rrbapply.gov.in | Unified official RRB application portal for all CENs (NTPC, Group D, ALP, Technician) |

## Teaching (`jobs/teaching.json`)

| Organisation | Category | Exact application URL | Notes |
|---|---|---|---|
| CBSE (CTET) | teaching | https://ctet.nic.in | CTET portal; the apply link lives on the homepage |
| Kendriya Vidyalaya Sangathan | teaching | https://kvsangathan.nic.in | Applications via the KVS portal; no deeper URL |
| UP Teacher Eligibility Test | teaching | https://uptet.upessc.org | UPESSC portal — the official UPTET application portal |
| Delhi Subordinate Services Selection Board | teaching | https://dsssbonline.nic.in | DSSSB Online Application Registration System |
| Eklavya Model Residential Schools (NESTS) | teaching | https://emrs.tribal.gov.in | EMRS portal; central recruitment applications ran on NTA's examinationservices.nic.in |

## IT & Software (`jobs/it.json`)

| Organisation | Category | Exact application URL | Notes |
|---|---|---|---|
| Tata Consultancy Services | it | https://nextstep.tcs.com | TCS NextStep — the fresher application portal (registration + Apply for Drive). No per-job public URL exists for fresher roles; the portal IS the exact place to apply. |
| Infosys | it | https://infosys.com/careers | Infosys careers portal; no per-job public URL verified |
| Zerodha | it | https://zerodha.com/careers | Zerodha careers page; no per-job public URL verified |
| Flipkart | it | https://flipkartcareers.com | Flipkart careers portal; no per-job public URL verified |
| Wipro | it | https://careers.wipro.com | Wipro careers portal; no per-job public URL verified |

## Private jobs (general)

Private openings come from aggregator APIs (JSearch / Google for Jobs, or
Adzuna) and company career pages directly. JSearch free tier is only 200
requests/month — the Pro plan ($25/month for 10,000 requests) is the
realistic cost. Adzuna's free key needs a written agreement for commercial
use after the 14-day trial. Refresh every 15–30 minutes.

### Job boards (from schoolofadults.com/career/job-search/)

Job boards are discovery sources only — a role found here is traced to the
employer's own application page, and the card's apply URL is that exact
page, never the board listing. (The three professional communities on the
same SoA page — Peerlist, Grapevine, Fishbowl — are not job listings and
are not sources.)

| Portal | Type | URL | Notes |
|---|---|---|---|
| Built In | job board | https://builtin.com | Tech and startup jobs |
| Instahyre | job board | https://www.instahyre.com | Job search in India |
| Cutshort | job board | https://cutshort.io | Professional job discovery |
| Work at a Startup | job board | https://www.workatastartup.com | Jobs at Y Combinator companies |
| Wellfound | job board | https://wellfound.com | Startup jobs |
| Unstop | job board | https://unstop.com | Job portal |
| Talent500 | job board | https://talent500.co | Job-seeker destination |
| AmbitionBox | job board | https://www.ambitionbox.com | Job listings |
| apna | job board | https://apna.co | Job search |
| Uplers | job board | https://www.uplers.com | Talent opportunities |
| HiringCafe | job board | https://hiring.cafe | Job search |
| HNHiring | job board | https://hnhiring.com | Index of Hacker News "Who is Hiring?" posts — tech jobs, mostly remote/US; 60k+ ads since 2018 |
| The Anti Job Board | job board | https://www.theantijobboard.com | Startup jobs, early — pulls new roles daily from YC Work at a Startup, Wellfound and Greenhouse/Ashby/Lever/Workable pages of funded startups |
| Layoffs & Hires | job board | https://layoffsandhires.com | 793k open jobs at 11,845 companies, read from companies' own career pages and refreshed daily; also a live layoffs tracker. Free search; Google sign-in needed to apply/see every job |

### Remote work (from schoolofadults.com/career/job-search/)

| Portal | Type | URL | Notes |
|---|---|---|---|
| Remote Rocketship | remote | https://www.remoterocketship.com | Remote job listings |
| RemoteIndian | remote | https://remoteindian.com | Community for people working remotely from India |
| Remote | remote | https://remote.com | Remote job listings |
| Himalayas | remote | https://himalayas.app | Remote job listings |
| The Muse | remote | https://www.themuse.com | Job listings, including location filters |
| We Work Remotely | remote | https://weworkremotely.com | Remote job search |
