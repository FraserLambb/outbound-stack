# The source menu

Work through every family for every segment. A family with nothing in it gets a one-line
"none found: <what was searched>", never a skipped row. Prices are vendors' listed rates at
the time of writing and change often; re-check before quoting a total.

Each entry: what it is · how to find candidates · how to pull it · what it costs · what
copy may claim about a lead from it.

Public APIs used below: Contracts Finder and Find a Tender (no key), Companies House (free
key), Parallel (paid, optional), Apify (paid). Keys live in environment variables the
operator sets; never read or print them. Keep results in memory, not on disk.

---

## A. Who they already buy from

### A1. Competitor LinkedIn company page followers
- **Find**: competitors come from the client's website, notes and docs first (ICP, call
  notes), then a web search for "<client category> providers UK alternatives to <client>". The
  competitor's LinkedIn company URL comes from their site footer or a web search.
- **Pull**: GetLeads `lookup_company_linkedin_followers` (count and price, free) →
  `prepare_company_followers_checkout` returns a link; **the operator pays in the GetLeads
  app** and the list arrives by email as a CSV. Filters: `company_sizes`, `seniorities`,
  `countries`; billed on the requested count, non-matching rows refunded after delivery.
- **Cost**: priced per follower with a minimum order of 2,500 (check the current rate in
  the lookup); a page with fewer than 2,500 followers costs the minimum for all of them.
  Paid from **wallet cash**, not plan credits (`get_wallet_balance`).
- **There is no free sample.** The minimum order is the sample: buy 2,500 with the
  client's country and size filters on, run the audience gate on those, and only then buy
  the rest.
- **Strip**: the competitor's own staff, other vendors in the category, recruiters,
  students, anyone outside the client's geography.
- **Copy may claim**: "you follow <competitor>" at most. A follower is not a customer;
  never "you use", "you're a customer of", "since you work with".
- **Delivery:** a Google Sheet shared to the order email, not a CSV attachment. Only rows
  passing the filters arrive (one test order: ~3,120 billed → 267 delivered, 8.6%; the rest
  refunded). Columns: profileURL, fullName, title, headline, location, companyName,
  companyIndustry, companyEmployeeCountRange, companyWebsite, contactDomain, email (16/267
  filled), plus `enriched_*` (country, seniority, function, current company, org_domain,
  employee range, work_email). Read the sheet as CSV and parse it in memory.
- **The filters are LinkedIn-side and loose**: seniority "Director" passes freelancers and
  sales directors; size passes the company the person lists. Strip and size-check yourself.

### A2. Competitor reviewers (Google, Trustpilot, G2, Capterra)
- **Find**: each competitor's page on each platform. Show the operator the URLs before
  scraping; a wrong-entity page poisons the whole play.
- **Pull**: Apify, cost estimate first.

  | Platform | Actor | Per 1K reviews | Reviewer fields |
  |---|---|---|---|
  | Google | `compass/Google-Maps-Reviews-Scraper` (set `personalData: true`) | $0.60 | display name |
  | Trustpilot | `automation-lab/trustpilot` | $0.58 | display name, country |
  | G2 | `azzouzana/g2-scraper` | $1.75 | name (often abbreviated), title, company size, industry |
  | Capterra | `azzouzana/capterra-reviews-scraper` | $1.00 | first name + initial, title, industry, size |

  Actor names and prices change; check the output fields on the first run.
- **Read each review** (Haiku): business or consumer · company named in the text or in
  the owner's reply · role mentioned · stars · complaint theme. Consumers, initials-only
  names and pseudonyms drop out.
- **Two uses.** The people (through `matching.md`), and the 1–3 star review text, which
  is offer and copy input whether or not anyone is matched. Hand the complaint themes to
  `/cold-offer` in the play.
- **Copy may claim**: "your review of <competitor>" only for a Confirmed match. Never
  quote a negative review back at its author in a way that names them to a third party.

### A3. Competitor case studies, testimonials and logo walls
- **Find**: `/case-studies`, `/customers`, `/testimonials`, `/clients` on each competitor
  site; a web search for "<competitor> case study".
- **Pull**: page fetch; Apify `apify/rag-web-browser` for JavaScript-heavy pages.
- **Cost**: near zero.
- The richest source here: company, and often full name and title, stated outright.
- **Copy may claim**: "you worked with <competitor>" when the case study says so and is
  dated. Older than two years: drop the claim, keep the lead.

### A4. B2B service directories (Clutch, G2 for services, sector marketplaces)
- Reviews carry full name, title and company. Same handling as A2, Confirmed by default
  when all three are present.

---

## B. Where they gather

### B1. Event exhibitors, sponsors and speakers
- **Find**: a web search for "<niche> trade show UK <year> exhibitor list", the sector's
  trade press events page, and (if you have Parallel credit) a FindAll run (D4) with the
  objective "<niche> trade shows and conferences in the UK in <next two years>" and the
  conditions "uk: held in the UK" and "exhibitors: publishes an exhibitor list".
- **Pull**: the exhibitor list page on the event's own site (page fetch, or an Apify
  scrape when it paginates or loads by script). Past editions count: last year's
  exhibitors are this year's prospects.
- **Cost**: near zero.
- Company-level: the person comes from the TAM or a title search at that company.
- **Copy may claim**: "you exhibited at / are exhibiting at <event>". Future events give
  the email a date; pitch 2–4 months before (Eric's sponsor calendar, `signals.md`).

### B2. Event attendees
- **Public only when the organiser publishes them**: a delegate list, an event-app
  directory, a "who's coming" page, a published attendee PDF from a past edition.
- **Never** scrape a LinkedIn event's attendee list through a logged-in account. It needs
  an account that has joined the event, account-based scraping breaks LinkedIn's terms,
  and it puts the account at risk.
- **Copy may claim**: "you're on the delegate list for <event>" only when the list is
  public and named.

### B3. Event LinkedIn page followers
- Many events have a LinkedIn **company page** (not an event page). Same GetLeads lookup
  and price as A1. The follower mix is worse than a competitor's: exhibitors' sales staff
  follow their own shows. The audience gate decides.
- **Copy may claim**: "you follow <event>".
- **Result, a UK IT and cyber security services client — Black Hat (US hacker conference) followers:** 267
  delivered (UK, 11–200, Director+) → 139 security/IT vendors, 51 agencies/events/training,
  39 wrong size, 9 public, 7 recruiters → ~8 loose ICP fits (3%), 2 manufacturers, 0 emails.
  Fails the 30% bar. Lesson: a page followed by the CLIENT'S COMPETITORS (security
  practitioners) is the seller's audience, not the buyer's. Pick pages the buyer follows
  (their trade body, their sector press), not pages about the client's category.
- **Result, same client — NCSC (UK gov cyber agency, 513k followers):** 2,750
  ordered → 2,875 delivered, 99.7% UK, but the size filter was NOT applied (914 at 2–10,
  604 at 10k+). Strip: 1,394 security/IT vendors (48%), 267 agencies, 213 public/defence/edu,
  55 recruiters, 747 wrong/unknown size → 187 UK 11–200 non-vendor (6.5%) → **141 decision-
  makers in client segments (4.9%; 17% of the UK 11–200 rows)**: 64 prof/financial, 21
  construction/property, 16 manufacturing, 8 logistics, 32 other. Only 11 of 141 had emails.
  Below the 30% bar but 6x Black Hat: a government-guidance page draws some
  business owners; an industry conference draws almost none. Check the size filter actually
  applied before paying (order from the UI dropped it).

### B4. Trade associations, member directories, accreditation registers
- **Find**: a web search for "<niche> trade association UK member directory"; the ICP's
  accreditation list names the registers.
- **Pull**: the directory pages. Many are paginated searches by postcode; Apify for those.
- **Copy may claim**: "as a <association> member". Membership is public and neutral.

### B5. Awards: shortlists, finalists, winners
- Small lists, high intent to be seen. Treat as a dialler-first play.

### B6. Podcast guests, webinar panellists, conference speakers
- Person-level from the start, with company and title. Confirmed by default.

---

## C. What they publish about themselves

### C1. Public tenders (Contracts Finder, Find a Tender)
- **Contracts Finder** (lower-value, UK-wide): `POST https://www.contractsfinder.service.gov.uk/api/rest/2/search_notices/json`
  with `{"searchCriteria": {"keyword": "<keyword>", "statuses": ["Awarded"] or ["Open"], "publishedFrom": "YYYY-MM-DDT00:00:00"}, "size": N}`.
  Read `hitCount`, and per notice: title, organisationName (buyer), awardedSupplier,
  awardedValue, awardedDate, awardedToSme, cpvDescription, region. **The keyword match is
  loose** ("solar panels" returned a pump-panel contract): read the title and the CPV
  description before counting a notice.
- **Find a Tender** (higher-value): `GET https://www.find-tender.service.gov.uk/api/1.0/ocdsReleasePackages?limit=100&stages=award&updatedFrom=YYYY-MM-DDT00:00:00`.
  The feed has no keyword search: page it with `links.next` and match the keyword against
  `tender.title` and `tender.description` locally. Buyer is `buyer.name`; suppliers and
  bidders are the `parties` with role `supplier` or `tenderer`. Report how many releases
  were scanned and matched, and whether a `next` link was left (window not exhausted).
- **Two plays from one source**: the **suppliers who win** (they need capacity, staff,
  subcontractors, insurance, accreditations) and the **buyers who award** (they have the
  budget line). Decide which one the client sells to.
- **Cost**: free, no key.
- **Copy may claim**: the award itself, with buyer, date and value. It is a public record.

### C2. Companies House
- Companies House API (`https://api.company-information.service.gov.uk`, free key, HTTP
  basic auth with the key as username): `/search/companies?q=<name>` ·
  `/company/<number>` · `/company/<number>/officers?items_per_page=100`.
- Use for: newly incorporated companies in a SIC code, new director appointments, a
  charge registered (they borrowed), accounts overdue, and as the **officer anchor** when
  matching a person to a small company (`matching.md`).
- **Cost**: free. 600 requests per 5 minutes.
- Officer names come back as "SURNAME, Forenames"; normalise before matching.

### C3. Job adverts
- A role that implies the client's problem (hiring a bid writer, a first sales hire, an
  IT manager leaving). Source: Apify job-board actors, or the GetLeads/Clay hiring signal
  where your TAM already holds the company.
- Usually an **enrich** play on the TAM, not a source-first list.

### C4. Planning applications, licences, grants, regulator registers
- Sector-specific and often the best list nobody else has. Search for the register the
  ICP's buyers must appear on to trade.

### C5. Their own site
- Pricing page, a badge with no matching register entry, a careers page, a "we're
  exhibiting at" post. **Enrich** plays, measured on your TAM (the 15% rule in
  `signals.md`).

---

## D. What is visible from outside

### D1. Google Maps
- `/google-maps-list-builder`: rating bands, review counts, review text naming a problem.
  Local and trade ICPs.

### D2. Ad libraries (Meta, Google, LinkedIn)
- Who is spending now. An **enrich** play: check TAM companies, don't source from it.

### D3. DNS, tech stack, site changes
- **Enrich** plays. Worked example: for an email security offer, check DMARC on every
  domain in the TAM and keep the ones with none or `p=none`.

### D4. Open-ended discovery (Parallel FindAll)
- For a list that has no page: "UK manufacturers that announced a new factory in 2026".
  Parallel FindAll (`POST https://api.parallel.ai/v1beta/findall/runs` with an objective,
  match conditions and a generator): run the `preview` generator on 5–10 candidates first.
  A full run (base, core, pro) is priced as a fixed fee plus a per-match fee; quote the
  ceiling at your match limit and get the operator's yes before running it.
- **No Parallel credit?** Use web search and mark any family that needed FindAll as
  "not exhausted: FindAll unavailable".

---

## Source-first or enrich

| | Source-first | Enrich |
|---|---|---|
| What it is | A list that starts outside the databases | A fact checked on companies already in the TAM |
| Examples | A1–A4, B1–B6, C1, C4, D4 | C3, C5, D2, D3 |
| Who builds it | This skill maps and samples it; your list build intakes it | Measured on 300 random TAM companies, then built in your list build |
| Size rule | None. 200 exhibitors is a campaign or a dialler list | The 15% share rule (`signals.md`) |
