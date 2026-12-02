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
| Sanfoundry | it | https://www.sanfoundry.com/jobs | Sanfoundry's own + partner-network openings (Data Scientist, AI-ML, Python, Java, Full Stack, Linux, teachers, freshers); apply via Google Forms |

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
| MyJobb | job board | https://myjobb.ai/jobs/browse | 84,553 live jobs across 27 Indian cities and 37 roles, refreshed every hour; browse by city and role |
| Aarivi | job board | https://aarivi.com | Startup job board (engineering, design, data, product, internships) + cold-email to founders, Gmail application tracking, AI resumes; paid plans $5–8/mo |
| SVS Recruiting | job board | https://svsrecruiting.com/jobs | Boutique recruiting firm's board — engineering roles at startups (Runable, Thine, Cardboard), mostly Bengaluru, with salary ranges |
| MechCareer | job board | https://www.mechcareer.com | India's first dedicated mechanical engineering job portal — 5,000+ live jobs (production, design, quality, maintenance, CAE, sales) for Diploma/ITI/BE/B.Tech/M.Tech |
| NumFOCUS Jobs Board | job board | https://jobs.numfocus.org | Niche board for open-source scientific computing roles (NumPy, pandas, Jupyter ecosystem projects); small, fully remote |
| Anon Friendly | job board | https://anonfriendly.com | Niche board for pseudonymous-friendly jobs — mostly crypto/Web3 companies (Protocol Guild, Flashbots, Fuel Labs, Yearn); remote, blockchain/Rust/frontend roles |
| Talent.com | job board | https://talent.com | Job search aggregator — 40M+ jobs worldwide, incl. India |
| Randstad India | job board | https://www.randstad.in/jobs | Global staffing firm's India job board — 1,000+ live roles (permanent + contract) across India |

### Remote work (from schoolofadults.com/career/job-search/)

| Portal | Type | URL | Notes |
|---|---|---|---|
| Remote Rocketship | remote | https://www.remoterocketship.com | Remote job listings |
| RemoteIndian | remote | https://remoteindian.com | Community for people working remotely from India |
| Himalayas | remote | https://himalayas.app/jobs/countries/india/analyst | Remote Analyst jobs hiring in India |
| We Work Remotely | remote | https://weworkremotely.com | Remote job search |
| Remotive | remote | https://remotive.com | 140,000+ fully remote jobs from vetted companies, refreshed hourly; free view shows only a fraction (0.4%) — full access is paid |
| Real Work From Anywhere | remote | https://www.realworkfromanywhere.com | Curated board for 100% worldwide-remote jobs (no US-only/EU-only surprises); free, no account; Apply goes straight to the employer's application page |

## ATS / recruitment software (Indian market)

Employer tools, NOT job sources — these platforms are the software Indian
companies hire through; they don't list open roles themselves. Recorded
here because a company's ATS usually powers its careers page, which IS a
source. Do not pull jobs from these homepages.

### Finding jobs on an ATS — Google search method

An ATS lists no jobs itself. To find companies hiring through it, search
Google once per platform:

`hiring site:<ats-domain> after:<date>`

- `after:` is always **today minus 7 days** (e.g. on 2 Dec 2026,
  `after:2026-11-25`) — this keeps results inside the channel's 7-day
  freshness window.
- Each result is a company's careers page powered by that ATS. Open it,
  take the roles actually open, and trace each role to the employer's
  exact application page — the card's apply URL is that page, never the
  ATS homepage and never a search-results page.
- The search itself finds the companies; the ATS table below is the list
  of domains to run it against.
- **Tested 2 Dec on Darwinbox — WORKS from an India IP, FAILS from the
  cloud browser (US IP):** the cloud browser returned zero darwinbox.in
  results both with and without `after:` (Google ignored the `site:`
  restriction and served Indeed/ZipRecruiter instead). The SAME search
  on Shiva's phone (India) worked — first result was Avaada's Darwinbox
  page, https://myavaada.darwinbox.in. Pattern: one subdomain per
  company (`<company>.darwinbox.in`). **Run these searches from an
  India IP / phone, not the cloud browser.** Note Google personalises
  the results, so they vary by device/location.
- **Brave Search works from the VM (2 Dec):** `hiring site:darwinbox.in`
  on Brave returned 18 real company careers pages (Zydus Group, Ashok
  Leyland, Emcure, smallcase, CleverTap, Licious, LatentView, Mahindra
  Logistics, CarDekho, Harbinger, Rebit, Clix, HOH/HFS, GU HRMS, MyHR,
  dbox, + Avaada from the phone run). Brave honours `site:` — use Brave
  for these searches from the VM. DuckDuckGo threw a bot challenge;
  Bing is policy-blocked for fetching; Google fails from the US IP.
  **Keyword matters per ATS:** `hiring site:keka.com` on Brave returned
  only Keka's own blog/marketing pages, but `career site:keka.com`
  surfaced 6 real company careers pages (Enpro, Fynd, OurBus, Amantya,
  Teachmint, Algoworks — all `<company>.keka.com/careers`). Test
  `hiring` / `career` / `careers` / `jobs` per ATS and keep whichever
  surfaces company subdomains; filter out the ATS's own pages from the
  results. **Brave rate-limits rapid repeat searches** (429 on the
  Freshteam query right after two others) — space the searches out, one
  ATS at a time, don't batch them.

### ATS sweep results (2 Dec 2026, Brave, first page only)

All 21 platforms tested, keywords in order `career` → `hiring` →
`careers` → `jobs`, 35–40s gaps, two bot checks cleared with one Verify
click each, no 429 hit. **8 platforms work, 13 fail. 62 companies found
in total.** Companies below are the careers pages to pull jobs from —
each role traced to the employer's exact apply page.

- **Darwinbox — `hiring` — 19 companies:** Zydus Group, Ashok Leyland,
  Emcure, smallcase, CleverTap, Licious, LatentView, Mahindra Logistics,
  CarDekho, Harbinger Group, Rebit, Clix Group, HOH/HFS, GU HRMS, MyHR,
  Darwinbox Digital Solutions (dbox), Avaada (https://myavaada.darwinbox.in).
  Pattern: one subdomain per company (`<company>.darwinbox.in`).
- **Keka — `career` — 6 companies:** Enpro, Fynd, OurBus, Amantya,
  Teachmint, Algoworks — all `<company>.keka.com/careers`.
- **Freshteam — `career` — 10 companies:** MavensWood
  (mavenswood.freshteam.com/jobs), Scrut Automation
  (scrut.freshteam.com/jobs), Fulfil (fulfil-talent.freshteam.com/jobs),
  Dextra Group (dextragroup.freshteam.com/jobs), Sequoia
  (sequoiaat.freshteam.com/jobs), Everstage (everstage.freshteam.com/jobs),
  Rever (reverscore.freshteam.com/jobs), Thinking Machines
  (thinkingmachines.freshteam.com/jobs), Playbook
  (callplaybook.freshteam.com/jobs), Navi (navi.freshteam.com/jobs).
- **PeopleStrong — `career` — 10 companies:** Simplilearn
  (simplilearncareers.peoplestrong.com), Riya Travel
  (riyatravelcareers.peoplestrong.com), Spectra
  (careers-spectra.peoplestrong.com), Landmark Group India
  (careers-landmarkgroupindia.peoplestrong.com), FSS
  (fsscareers.peoplestrong.com), Adecco (adeccocareers.peoplestrong.com),
  Jindal (jindal-career.peoplestrong.com), DS Group
  (dscareers.peoplestrong.com), Max Life (maxlifecareers.peoplestrong.com),
  PhonePe (careerphonepe.peoplestrong.com).
- **Jobsoid — `career` — 6 companies:** Lux Management Group
  (luxmanagementgroup.jobsoid.com), Hamad M. Al Rugaib & Sons
  (alrugaib.jobsoid.com), Ignite Life Now (ignite-life.jobsoid.com),
  1st Commercial Realty Group (1st-commercial.jobsoid.com), FOTC
  (fotc.jobsoid.com), HireDNA (hiredna.jobsoid.com).
- **Zoho Recruit — `career` — 9 companies:** Encalm
  (encalm.zohorecruit.in/jobs/Careers), The Closing Gap
  (theclosinggap.zohorecruit.in/jobs/careers), Sportskeeda
  (sportskeeda.zohorecruit.in/jobs/Careers), Forsys
  (forsysinc.zohorecruit.in/jobs/Non-India-Careers), NoblQ
  (noblq.zohorecruit.in/jobs/careers), Secninjaz
  (secninjaz.zohorecruit.in/jobs/Careers), Arting Digital
  (artingdigital.zohorecruit.in/jobs/Careers), Tazapay
  (tazapay.zohorecruit.in/jobs/Careers), Alternative Path
  (alternative-path.zohorecruit.in/jobs/Careers).
- **HRMantra — `jobs` — 1 company, weak:** Podar Global
  (hrmantra.com/PodarGlobal/recruiting/201/submitresume) — a customer
  page on the platform's own path, not a company subdomain.
- **TCS iON — `hiring` — 1 listing, weak:** Hashtechy Technologies,
  React JS Developer
  (tcsion.com/jobs/HASHTECHY-TECHNOLOGIES-PRIVATE-LIMITED/React-JS-Developer-4355)
  — a single job posting on the platform's /jobs/ path, not a careers page.
- **Failed all four keywords (13):** Greytip, Adrenalin, sumHR, Saral
  (no results at all), Zimyo, HROne (domain parked on a GoDaddy lander),
  Marg ERP, factoHR, Pocket HRMS (only the platform's own generic Career
  Portal template, no customer named), HRAPP, RazorpayX Payroll (only
  Razorpay's own careers pages), TeamLease HR Tech, PeopleWorks.
  Re-test only if a new keyword idea or a later Brave page is worth trying.

| Platform | URL | Notes |
|---|---|---|
| Freshteam (Freshworks) | https://freshteam.com | HR software suite with a strong ATS component, widely used in India |
| Greytip HR | https://greytip.in | HR and payroll software with recruitment management modules |
| PeopleStrong | https://peoplestrong.com | Leading Indian HR tech company, end-to-end HR platform incl. ATS |
| Keka | https://keka.com | Integrated HR and payroll software with a robust ATS; popular with Indian SMEs and startups |
| Adrenalin | https://adrenalin.in | Complete HR software suite incl. recruitment management, designed for India |
| HRMantra | https://hrmantra.com | Established Indian HR software provider with an ATS module |
| sumHR | https://sumhr.com | HR software for Indian SMEs, incl. applicant tracking and onboarding |
| Saral PayPack | https://saral.co.in/paypack | Primarily payroll; payroll tools often integrate or offer basic recruitment features |
| Darwinbox | https://darwinbox.com | Prominent HR tech platform in India and Southeast Asia, advanced ATS and talent management |
| Zimyo | https://zimyo.com | Emerging Indian HR and payroll software; recruitment, onboarding, performance |
| HROne | https://hrone.co.in | All-in-one HR software for the Indian context, incl. applicant tracking |
| Marg ERP 9 | https://margcompusoft.com | Primarily ERP; some versions/modules include basic HR and recruitment features |
| factoHR | https://factohr.com | HR and payroll software incl. recruitment and onboarding modules |
| Pocket HRMS | https://pockethrms.com | HR software with applicant tracking, onboarding and payroll for India |
| HRAPP | https://hrapp.in | Cloud-based HR software: recruitment, onboarding, payroll, performance |
| RazorpayX Payroll | https://razorpay.com/x/payroll/ | Payroll solution that streamlines hiring and onboarding, often integrates with ATS |
| TeamLease HR Tech | https://teamleasehrtech.com | Part of the TeamLease ecosystem; technology solutions for recruitment and HR |
| TCS iON Talent Acquisition | https://www.tcsion.com | TCS solution focused on talent acquisition for enterprises |
| PeopleWorks | https://peopleworks.in | HR and payroll software provider in India offering recruitment management |
| Jobsoid | https://jobsoid.com | Dedicated ATS used by companies globally incl. India |
| Zoho Recruit | https://zohorecruit.in | Zoho's ATS — recruitment software for staffing agencies and corporate HR, widely used in India |

## Discarded sources

Checked and dropped — kept here so they don't get re-added by mistake.

| Source | URL | Why discarded |
|---|---|---|
| Remote.com/jobs | https://remote.com/jobs | Closed (found 2 Dec 2026) — "Remote Jobs has closed. You can no longer search or apply for jobs." Logins only until 31 Dec 2026 for data download. |
| The Muse | https://www.themuse.com | US-only listings (Capital One, Bank of America, Zillow…), no India coverage evident (found 2 Dec 2026). |
| Jerry Varghese International | https://www.jerryvarghese.com | Gulf-only recruitment — jobs in the Middle East, not India domestic (found 2 Dec 2026). |
