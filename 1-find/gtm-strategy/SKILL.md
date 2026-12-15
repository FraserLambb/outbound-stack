---
name: gtm-strategy
description: Map where a business's buyers can be found outside the filtered database lists everyone else scrapes, then go and find them. Reads the client's website and any notes or docs you provide, works a fixed menu of sources per segment (competitors' LinkedIn followers, competitor reviewers and case studies, event exhibitors, attendees and LinkedIn followers, associations and registers, awards, public tenders on Contracts Finder and Find a Tender, Companies House, job adverts, ad libraries), checks every source is an ICP fit before spending on it, sizes and samples it, resolves samples to named people, and saves gtm-strategy.md in the working folder with ranked plays that /cold-offer, your list build and /campaign-copywriting read. Runs alongside the count of your filtered database list, before the offer. Use when the user says "GTM strategy for <client>", "where else can we find leads for <client>", "find creative sources", "map the sources", "competitor followers", "event attendees", "scrape competitor reviews", "who's bidding on tenders", or when onboarding a new client.
---

# GTM Strategy — where the buyers are, beyond the filters

Every agency pulls the same Apollo filters and sends the same email. The filtered database
pull stays the main engine (your list build, e.g. `/list-builder`). This skill is the second engine: lists a competitor
cannot rebuild with one dropdown, where every lead arrives carrying a reason for the email.

**This is a mapping stage.** It finds sources, proves they fit, sizes them and samples
them. It does not pull full lists, write offers or write copy.

## Where it sits

```
1  READ     the client's website, notes and docs
2  MAP      list build count (the filtered universe)   ┐ side by side,
            /gtm-strategy   (this skill: the plays)    ┘ nothing built yet
3  OFFER    /cold-offer, one per segment x play
4  BUILD    list build: pull, ICP check, intake of the source-first lists
5  SEND     /campaign-copywriting, /spam-word-checker, verify, launch
```

Everything downstream reads this skill's output: the offer is packaged around the play,
the list is built from it, the copy opens on its fact. Any later stage may go back to the
client's material.

## Read these every run
- `references/sources.md` — the source menu: how to find each, how to pull it, what it
  costs, what copy may claim. The file that does the work.
- `references/signals.md` — the fact a play carries, the segmentation rule and the
  dropdown test (adapted from `/cold-offer`).
- `references/matching.md` — finding the right person, and the precision gate.

## Tools
| Job | Tool |
|---|---|
| One-off discovery | WebSearch, WebFetch |
| Exhaustive discovery | Parallel Search and FindAll APIs (`api.parallel.ai`), optional |
| Scraping | Apify (`search-actors`, `fetch-actor-details`, `call-actor`) |
| LinkedIn page followers | GetLeads `lookup_company_linkedin_followers`, or your data provider |
| Tenders | Contracts Finder API and Find a Tender OCDS API (`sources.md` C1) |
| Filings and officers | Companies House API (`sources.md` C2) |
| Person matching | your TAM (the filtered list of ICP companies and contacts), Apollo, GetLeads, Clay |
| ICP judgement | Haiku (or another small model) subagents, the check in step 5 |

API keys live in environment variables or a local `.env` the operator controls: **never
read, print or copy them.** A missing key means the operator adds it themselves; never ask
for it in chat.

## Step 1 — Read the client
- The client's website, plus any notes or docs the user provides: ICP, target market,
  what they do and sell, case studies, call notes, an offer doc from `/cold-offer`.
- Extract, in memory: the segments · target titles and excluded titles · geography and
  size bands · accreditations and tech stack · **named competitors** · events,
  associations and publications the client mentions · who the client's buyers sell to ·
  the do-not-contact list.
- If a previous `gtm-strategy.md` exists in the working folder this is a re-run: read it,
  and report which plays are new, which were dropped and why.
- Ask only what the docs don't answer, in one message: which segments, and any
  competitor or event the client would name that isn't written down. Best guess under
  each; if told to proceed, mark guesses `[assumed]`.

## Step 2 — Generate candidate sources
For each segment, work through **every family** in `sources.md` (A who they buy from ·
B where they gather · C what they publish · D what's visible). Search for real,
named candidates: this competitor's page, this event, this register. Aim for 15–25
candidates per segment before any gate; thin is a failed run.

Rules that keep it honest:
- **A candidate is a named thing with a URL**, not a category. "Trade shows" is not a
  candidate; "<event name>, <venue>, <dates>, exhibitor list at <url>" is.
- **Invent beyond the menu.** Ask: what must this buyer do in public to trade, win work,
  hire or be seen? Each answer is a register, a list or a page.
- A family with nothing gets "none found: <what was searched>".
- Mark each **source-first** or **enrich** (table at the foot of `sources.md`).

## Step 3 — Gate one: is the page or the event an ICP fit?
Before any money is spent, judge the **source itself** against the ICP. One Haiku call per
candidate with the whole ICP (never a summary) and what the source says about itself:

| Check | Fails when |
|---|---|
| Same buyer | the competitor or event serves a different function or title |
| Same size of customer | they sell to enterprise and the client sells to small firms, or the reverse |
| Same geography | a US-led audience for a UK client |
| Same problem | an adjacent category that shares a keyword |
| Live | the event is discontinued, the page is dormant, the directory is years stale |

Verdict per candidate: **fit · partial (say which check) · misfit**, with the evidence
line. Misfits are listed in the doc with the reason and never sampled. Show the table.

## Step 4 — Size and cost what passed
For every candidate that passed, the free numbers first:
- followers: GetLeads lookup (count and price are free to check; see `sources.md` A1)
- reviews: the review count on each platform page
- exhibitors, members, shortlists: the count on the page
- tenders: `hitCount` from `tenders-cf`; `scanned`/`matched` from `tenders-fts`

Report per candidate: size · cost to sample · cost to pull in full · tool. Then stop and
show the operator the sampling bill for the set, **before anything is bought**. Each
vendor (GetLeads, Apify, Parallel, your data provider) is usually a separate balance:
name which one each line draws on.

## Step 5 — Gate two: is the audience an ICP fit?
A fitting page can still have the wrong audience. Sample each surviving source:
- **~100 rows** where a sample is possible (exhibitors, reviewers, members, tender
  winners). Random, not the first 100.
- **LinkedIn followers have no free sample.** The 2,500 minimum order, with the client's
  country and size filters on, is the sample. The operator completes the checkout.
- Strip the source's own staff, other vendors, recruiters and students first
  (`matching.md`), and report how many that removed.
- Run the ICP check on the sample: one small-model call per row with the whole ICP in the
  prompt (never a summary), every verdict names a lane (which segment it fits, or why it
  fails), **count what comes back** and retry the gap.

**The bar: 30% of the stripped sample fits the ICP.** Below it, the source is dropped or
kept only as an overlay on TAM companies it happens to contain. Record the measured
share; adjust the bar in this file when a run shows it is wrong.

## Step 6 — Resolve the sample to people
Run `matching.md` on the fitting rows of each sample: TAM first, then the company route,
then a by-name lookup with a second anchor. Report the funnel per source:

```
scraped → business → usable name/company → Confirmed · Probable · Held → in TAM · new
```

On a client's first run of a play, run the **precision gate**: 30 Confirmed matches
hand-checked, 90% or the ladder tightens.

Search only. No email reveals and no verification here; those belong to your list build,
after its ICP check.

## Step 7 — Turn sources into plays, and rank them
A play is one source (or a stack of two) plus the fact every lead from it carries.
For each, from `signals.md`: the fact · the segmentation rule that stacks the deck · the
**dropdown test** (could a competitor rebuild this with one filter?) · whether the fact
changes the premise of the email or only its first line.

Score each play 0–3 on four things and show the table:

| Score | 0 | 3 |
|---|---|---|
| Hard to copy | one database filter | needs a scrape, a join and a judgement |
| Fit | under 30% of the sample | over 60% |
| Reach | under 100 resolvable companies | thousands |
| Reason to write | no fact to open on | a dated, public fact that changes the premise |

**Stack sources where it makes a play sharper**: exhibiting at the show AND following a
competitor; won a tender AND hiring. A stack is smaller and much harder to copy.

Rank, keep three to five, and route each: **email**, **dialler**, or both. Small,
high-fit plays (an awards shortlist, 150 exhibitors) go to the dialler first.

## Step 8 — Save `gtm-strategy.md` in the working folder
- Write `gtm-strategy.md` in the current working folder, headed `<Client> - GTM Strategy`.
- An existing `gtm-strategy.md` is never overwritten: save the new one as
  `gtm-strategy-YYYY-MM-DD.md`.
- Contents, in order:
  1. date · segments covered · what was assumed
  2. **the main engine**: one line pointing at your filtered database pull and its count
  3. **the candidate table**: every source considered, family, gate-one verdict and reason
  4. **sizes and costs** of what passed
  5. **gate two**: measured fit share per source, what was stripped
  6. **the matching funnel** per source, and the precision-gate result
  7. **the plays**, ranked, each with:
     - source(s) and URL(s) · source-first or enrich
     - the fact each lead carries, and how it is phrased
     - the segmentation rule · the dropdown result
     - **what copy may claim, and what it may not** (from `sources.md`)
     - measured fit share · expected size after matching · cost to pull in full
     - how it is pulled and how it is matched · how often it refreshes (an annual event,
       a weekly tender feed)
     - routing: email, dialler or both
     - **for /cold-offer**: what this source tells us the buyer cares about (complaint
       themes from reviews, what the tender was for, what the event is about)
     - **for your list build**: the intake spec (tool, input, the columns that must arrive)
     - **for /campaign-copywriting**: the per-lead fact and its freshness rule
  8. **dropped sources** and why · **not exhausted** (a family that needed a tool that
     was unavailable)
  9. **what the operator has to do**: checkouts to complete, balances to top up
- Give the operator the file path.

## Step 9 — Hand off
- Each play → `/cold-offer`: one offer per segment and play.
- Source-first plays → your list build, using the intake spec in the play. In this repo:
  `/list-builder` for company and contact lists, `/google-maps-list-builder` for local
  businesses, `/competitor-engagers` for people engaging with competitor LinkedIn posts,
  `/prospecting` for research and enrichment. This skill stops at the map and the samples.
- Enrich plays → measure the share on 300 random companies from your TAM first (the 15%
  rule in `signals.md`), then build them in your list build.
- The per-lead fact → `/campaign-copywriting`.

## Hard rules
1. **No spend without a shown estimate.** Every paid call is quoted first; FindAll above
   `preview` needs the operator's yes on the quoted ceiling; follower checkouts are
   completed by the operator.
2. **Both gates, in order, for every source.** A source that skipped gate one is not
   sampled; a source that skipped gate two is not a play.
3. **A name alone is never a match.** Two anchors or it is Held.
4. **Copy claims only what the source proves.** A follower is not a customer. An old case
   study is not a current supplier. Probable matches carry no claim.
5. **Never scrape through a logged-in LinkedIn account.** Follower lookups go through a
   data vendor (e.g. GetLeads); attendee lists only when the organiser publishes them.
6. **One file only.** Counts in chat, `gtm-strategy.md` in the working folder, full lists
   pulled at build time. No CSV exports from this skill.
7. **Never invent a source, a count or a fit share.** Not searched = say so. Not
   measured = say "unmeasured".
8. **Candidates are named things with URLs.**
9. **Strip the source's own staff** before measuring fit or matching.
10. **Personal data stays inside the play.** Reviewers and followers are used to reach a
    business decision-maker at a company; consumers and sole traders drop out at the
    read step.
11. **Close the loop.** When a play has run, add its result (fit share, match precision,
    reply rate) to `sources.md` under that source, so the next run starts from evidence.

## Acceptance tests
1. Every family in `sources.md` has at least one named candidate or a "none found" line.
2. Every candidate has a gate-one verdict with its evidence line.
3. No source appears as a play without a measured gate-two share.
4. Every play states what copy may and may not claim.
5. Every Confirmed match records the anchor it was confirmed on.
6. Every paid step in the run was preceded by its estimate in the transcript.
7. No file was written other than `gtm-strategy.md`.
