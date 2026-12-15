# The step-1 templates — the house cheat sheet

**Four templates.** They replace an older set of ten. Most of
the ten were the same move with a different noun, so they're kept below as worked examples
under the template they belong to. The offer and the template are one choice now:
/cold-offer writes the client's offer in each of the four shapes its docs can support, and
Month 1 runs two of them (Picking, below).

**They are a framework to follow, not text to copy.** Write the client's email in the
shape, in the client's industry, from the offer. Never paste an example and swap the
nouns. Two clients on the same template should read like two different emails. The one
exception is the recruitment house email under template 2, kept close to word for word.

The eligibility rule, the lever plan, the six questions, the five-pillar gate, the word
caps, the PS, the stop line and the reading level all still apply (SKILL.md).

## The shape templates 1 and 2 share

Templates 3 and 4 have their own shapes, written out under each.

```
Subject   2-5 words. The thing, plus their company, competitor or domain.
          "3 ad hooks for {{companyName}}" · "{{competitor}} keyword gap"

Line 1    (optional) Context they'll recognise as true about them.
          "I know you're scaling the enterprise team right now."

Line 2    The work we've ALREADY DONE, specific to them, with a number.
          "We mapped 5 keywords {{competitor}} ranks for on page 1 that you don't target."

Line 3    What makes it credible or useful, OR a risk reversal.
          "Their past quota attainment is verified." · "If they don't beat your
          control ad, just delete them."

Ask       Permission to send the thing. Never a call or a meeting.
          "Mind if I send the profiles over?" · "Can I send the link?"
```

- **Front-end offer, written out.** Line 2 + the ask is the offer's front-end line
  (from `/cold-offer`). The email adds at most one line of
  context and one line of credibility around it.
- **No pitch, no intro, no company description.** Nothing says who we are or what we sell.
  The work done is the introduction.
- **One tangible thing to send**, named: the profiles, the brief, the CSV, the board, the
  records, the blueprint, the sheet.
- **Short.** The templates run 40-70 words. Stay inside SKILL.md's word caps.

**House rules override the template wording.** The examples were written before these
rules. In every email:
- **No greeting.** The first name stands alone: `{{firstName}},` never "Hi {{First Name}},".
- **No em or en dashes** (the custom ad creative example has one). Full stops and commas.
- **Instantly variables** in camelCase: `{{firstName}}`, `{{companyName}}`, not
  `{{First Name}}`, `{{Company}}`.
- **No price, no qualifying question,** nothing the client hasn't agreed, estimates in the
  voice of whoever would make them.
- **The reader's market and spelling.** "Mid-market AEs" and "VPs of Sales in SaaS" are
  the examples' world; write in the reader's.
- **The PS stays mandatory** (SKILL.md, the body spec). It goes under the ask: an out, a
  risk reversal, or the offer said another way.
- **Then the sign-off**: sender full name, then company, one per line
  (`{{sendingAccountName}}` when several senders share the campaign).
- **Then the stop line**, the last line of every step-1 variant, plain, never a second
  postscript: "Reply "stop" if this isn't relevant and we won't email again."
- **No links of any kind**, not even a bare domain in the sign-off.
- **Light spintax** (SKILL.md, Spintax): 3 to 5 short spots on step 1, never in the subject,
  the stop line, numbers, names, claims or proof.

## The four templates, and the data they need

A template is eligible only if **every lead in the list carries the data it needs**. The
offer's signal lane says what each lead carries; count it on the list before you write. Don't write a template
whose finding the list doesn't hold, and don't fake one with a generic line.

| # | Template | What it says | Data it needs | Examples below |
|---|---|---|---|---|
| 1 | **Finding** | "We checked your X and found Y. Can I send it?" | a per-lead check every lead carries: their site, domain, rankings, filed accounts or process | competitor gap, friction teardown, broken infrastructure, custom model |
| 2 | **Ready-made** | "We built X for businesses like yours. Can I send it?" | nothing per lead (niche level; their brand optional) | custom ad creative, clean ICP list, ready-to-use build, pre-vetted talent and the recruitment house email |
| 3 | **Outcome question** | "If we could get you X without Y, would that be useful?" then a case study | nothing per lead, but one real case study from the offer (a dated trigger sharpens it) | the shape and example under it |
| 4 | **Trigger and proof** | "Saw your trigger. A business like yours got X. You only pay for Y." | a dated trigger per lead + a named peer result with numbers + agreed pay-on-result terms | `trigger-proof-framework.md` |

## The variables each template needs

These are **starting points, not a checklist**: pick each one with the five questions in
SKILL.md, "Picking variables". Every template has **core** variables, without which the
email is a different email, and **supporting** ones that make it land harder. Set them all up before launch, so every
lead you add to the list later gets them too.

**How a variable gets found.** Fill each `{{variable}}` the copy uses in this order: the
company's signal (`{{signal}}`, from whatever source feeds the signal lane); an
**enrichment column built to fill that variable** (in Clay, a spreadsheet or your own
script; kind `fact` for something true of this company only, `label` for a category word);
for labels only, never facts, the closest category wording the campaign already uses; then
the campaign's generic fallback. So for every variable below, build a column that fills
it, try it on 10 companies, read the answers, then run it on the whole list.

**Every template, straight from the lead list (nothing to set up):** `{{firstName}}`
(cleaned; the surname when there's no first name), `{{companyName}}` (cleaned), and
`{{sendingAccountName}}` (Instantly fills it from the sending inbox).

### 1. Finding

| Variable | Core or supporting | Kind | How it's found | If missing |
|---|---|---|---|---|
| `{{finding}}` | **core** | fact | the check the offer is, as an enrichment column filling `finding`: web research or an AI read of the website text, a DNS or domain check, a mail-provider lookup, or a direct check of the site. Its answer is a short phrase with a number ("2 of your 5 service pages have no booking button") or "none" | **no generic fallback**: a finding we didn't find is invented. The lead isn't sent this arm |
| `{{competitor}}` | core only when the finding names one | fact | web research: their closest competitor in the same town and trade | as `{{finding}}` |
| `{{asset}}` | supporting | fact | `formula` from the domain or site ("your website", "{{domain}}") | "your website" |
| `{{sector}}` | supporting | label | the lane, or an AI column on the description | generic fallback |

### 2. Ready-made

| Variable | Core or supporting | Kind | How it's found | If missing |
|---|---|---|---|---|
| (none) | | | the thing we built is literal per campaign | |
| `{{sector}}` | supporting | label | the lane, or an AI column on the description: their kind of business in 1 to 3 words | generic fallback |
| `{{customerType}}` | supporting | label | AI on the description: who they sell to, plural ("letting landlords", "NHS trusts") | "your customers" |
| `{{city}}` | supporting | fact | the company's address (page address, then schema, Google Places, postcode) | generic fallback |
| `{{signal}}` | supporting, signal lanes only | fact | the signal source | the opener without it |

### 3. Outcome question

| Variable | Core or supporting | Kind | How it's found | If missing |
|---|---|---|---|---|
| `{{proofLine}}` | **core** | label | the case study that matches the lead's lane, one line per lane, all from the offer's real proof | the client's strongest real case study, never an invented one |
| `{{outcomeUnit}}` | supporting, when a campaign spans lanes | label | per lane: what the outcome is counted in (valuations, booked jobs, tenders won) | the offer's own unit |
| `{{sector}}` | supporting | label | as template 2 | generic fallback |
| `{{signal}}` | supporting | fact | the signal source, to tie the question to the trigger | the question without it |

### 4. Trigger and proof

The data plan in `trigger-proof-framework.md`. The core variables are `{{trigger}}` and
`{{triggerNoun}}` (fact, from the signal lane, **no generic fallback**: a lead without a
trigger isn't sent this arm); the peer proof is literal per segment; `{{personalFact}}` and
`{{whyItHelpsNow}}` are supporting (the standard PS when missing).

### The launch check

Before a template goes live, count the leads that carry each core variable. A Finding
or Trigger and proof arm needs its core variable on every lead the campaign will draw, so
the campaign draws only from leads that have it (the eligibility rule). A supporting
variable on its generic fallback for more than half the leads is worth a better column.

## Picking: Month 1 is two arms, chosen by rule

No judgment call. Check the data and the docs, in this order:

- **Arm A:** the **Outcome question** (3) if the offer has a real case study. Otherwise
  **Ready-made** (2).
- **Arm B:** **Finding** (1) if every lead carries a per-lead check. If not, **Trigger and
  proof** (4) if every lead carries a dated trigger and the client has a named peer result
  and agreed pay-on-result terms. If not, **Ready-made** (2).
- **Both arms came out Ready-made** (no case study, no per-lead data): write two Ready-made
  bodies on two different things to send (a build and a list, say), so the test still
  compares two offers.
- Same arms in every Month 1 segment, one campaign per segment. Each body is written for
  that segment's buyer.
- **After Month 1:** keep the winning arm and test it against the next eligible template
  the data supports. Positive replies per lead contacted, arm by arm, say which arm won.

## The templates

Each block: when to use it, the shape, what transfers, and worked examples (as
written before the house rules: apply no greeting, no dashes, camelCase variables, the PS,
sign-off and stop line, and the reader's own market when you adapt them).

### 1. Finding (we checked something of theirs)

**Use when** a check on each lead's own thing finds something real: their site, their
domain, their rankings against a named competitor, their filed accounts, their process.
**Shape:** the check we ran on their thing → what it found, counted, in their units → the
fix or model we already made → ask to send it.
**Transfers:** naming their asset, one concrete finding with a number, a deliverable that
closes it. The finding must be true for every lead it goes to.

#### Example: competitor keyword brief (SEO, content)

**Use when** a gap against a named competitor can be measured for each lead.
**Shape:** a measured gap vs their competitor → the brief we wrote to close it → ask to send.

```
Subject: {{Competitor}} keyword gap
Hi {{First Name}},
We mapped out 5 high-intent transactional keywords that {{Competitor}} is currently ranking
for on page 1, but {{Company}} isn't targeting yet.
I put together a 1-page content brief showing exactly how to structure a landing page to
capture that traffic.
Can I send the link over?
```

**Transfers:** naming the competitor, a count, a short deliverable that closes the gap.

#### Example: friction point teardown (CRO, SaaS, any process)

**Use when** we can test something of theirs from the outside and find faults.
**Shape:** the test we ran → what it found, counted → the fix we drew → ask to send.

```
Subject: {{Company}} checkout dropoff
Hi {{First Name}},
We ran a live user test tracking your mobile onboarding flow and found 2 major UI friction
points causing day-1 dropoffs on your payment page.
I mapped out the wireframe fixes in a quick Miro board.
Can I drop the link over?
```

**Transfers:** a test on their thing, a count of problems, the fix already drawn.

#### Example: broken infrastructure fix (IT, technical services)

**Use when** a technical check on each lead can find a real fault.
**Shape:** the check we ran on their asset → the fault and what it costs them → the exact fix
written out → ask to send.

```
Subject: {{Domain}} deliverability issue
Hi {{First Name}},
We ran an external deliverability test on your primary outbound domain, {{Domain}}.
It looks like you have a broken SPF/DKIM record that is pushing some of your sales emails
straight into the spam folder.
I wrote out the exact DNS TXT records you need to copy-paste to fix it. Can I send them over?
```

**Transfers:** naming their asset, one concrete fault, a fix they could apply themselves.
Run the email through /spam-word-checker: words like "spam folder" and security-warning
wording can trip it, so describe the fault in plain terms if they do.

#### Example: custom unit economic model (finance, advisory)

**Use when** their public numbers let us build something about their business.
**Shape:** the model we built from their figures → the one thing it shows → ask to send.

```
Subject: 12-month model for {{Company}}
Hi {{First Name}},
We built a 12-month unit economic model mapping your exact industry benchmarks against your
publicly stated expansion goals for this year.
It highlights exactly how shifting your payback period affects your cash runway.
Can I send the sheet over?
```

**Transfers:** their own numbers as the input, one insight, a file to send.

### 2. Ready-made (we built something for businesses like theirs)

**Use when** one thing we made helps every lead in the segment the same way: a build, a
list of their buyers, ad creative in their niche, real candidates. Needs nothing per lead,
so it's the dependable fallback.
**Shape:** what we built, for their kind of business → the one result it gives, in their
units → (a risk reversal if it fits) → ask to send it.
**Transfers:** a working thing they can use today, a count or a result in their units, a
tangible thing to open.

#### Example: ready-to-use build (automation, tools, templates)

**Use when** one build helps every lead the same way.
**Shape:** what we built → what it saves teams their size → ask to send it so they can use it.

```
Subject: Make.com blueprint for {{Company}}
Hi {{First Name}},
We built a functional Make.com workflow blueprint that automatically triages incoming
customer support tickets by sentiment and routes them to Slack.
It saves about 8 hours a week for teams your size.
Mind if I drop the clone link over so your team can use it?
```

**Transfers:** a working thing they can use today, one result in their units. Needs nothing
per lead, so it's the dependable fallback.

#### Example: clean ICP contact list (lead generation)

**Use when** the thing we can hand over is a list of their buyers.
**Shape:** the list we pulled, matched to their customer → what's in it → ask to send.

```
Subject: 100 verified leads for {{Company}}
Hi {{First Name}},
I pulled a clean, manually verified list of 100 enterprise prospects matching your exact
ideal customer profile (VPs of Sales in SaaS).
Every contact includes mobile numbers and active LinkedIn URLs.
Mind if I send over the CSV?
```

**Transfers:** a count, their customer named in plain words, what each row contains.

#### Example: custom ad creative drop (paid social, creative)

**Use when** we can make the actual work in their brand before they've asked.
**Shape:** what we made for them → a risk reversal → a soft ask.

```
Subject: 3 ad hooks for {{Company}}
Hi {{First Name}},
Our team built 3 custom static/video ad creatives matching {{Company}}'s brand guidelines
based on top-performing hooks in your niche.
No sales pitch—if they don't beat your current top control ad, you can just delete them.
Worth a look?
```

**Transfers:** the finished work as the opener, and "if it isn't better, delete it" as the
risk reversal. (Write it without the dash.)

#### Example: pre-vetted talent (recruiting, staffing)

**Use when** the client supplies people and can name real candidates.
**Shape:** a hiring fact about them → candidates who fit, with the reason they're available →
one proof point → ask to send the profiles.

```
Subject: Mid-market AEs for {{Company}}
Hi {{First Name}},
I know you're scaling the enterprise team right now.
Instead of pitching a partnership, I actually have 3 pre-vetted, mid-market AE profiles who
just finished final interview rounds with a competitor but missed the final cut due to
headcount limits. Their past quota attainment is verified.
Mind if I drop their profiles over?
```

**Transfers:** a specific number of real people, why they're free now, one verified fact.
Never invent candidates (SKILL.md: nothing invented).

##### The recruitment house template

**Every recruitment-agency campaign starts step 1 from this email.** It's the exception to
"never copy the wording": keep its lines, order and ask, and change only the agency's
people (the role family, the seniority, the type of team they've worked in). For example,
one agency's version says "senior software and data engineers" in "a UK tech team",
another's says "IT people" in "a UK business".

```
Subject: Engineers for {{companyName}}

{{firstName}},

I have 2 or 3 senior software and data engineers open to a move right now. Each has done
the same job, at the same level, in a UK tech team like {{companyName}}.

You only pay a fee if you hire one of them.

Can I send their profiles over?

PS If you've no hires planned, the same people may suit your next one. Happy to send them anyway.

{{sendingAccountName}}
<agency name>

Reply "stop" if this isn't relevant and we won't email again.
```

- **Subject:** `<the role family> for {{companyName}}`.
- **By lane:** the general ICP lane sends it as written. The signals lane adds one opening
  line before it: `Saw {{companyName}} {{signal}}. That's usually when the <role family>
  hires start.` The hiring lane opens on the live ad: the role named in `{{role}}`.
  Everything below the opener stays the same.
- **Variant B** keeps the same lines and changes only the opener, so the test shows what
  the opener does. For example: good senior people are off the market within weeks, and
  an empty seat means work slips.
- **"2 or 3" must be true.** The agency has to hold people at that level who are open to a
  move. If it doesn't, ask the agency before you write.
- The sign-off and the stop line stay under the PS, the stop line last. Never ship a step-1 variant without them.

### 3. Outcome question (any client with one real case study)

**Use when** the client has one real result from a business like the reader's (the offer's
proof) and the offer can be said as an outcome they get without doing the work themselves.
Needs nothing per lead beyond the segment; a dated trigger, when the list carries one,
sharpens the question.

**It has its own shape.** It's the one template whose ask is the outcome itself: the
others ask permission to send a thing, this one asks whether the outcome would be useful.
That isn't a qualifying question, because there's no fact in it for them to say no to, only
an outcome to say yes to. Answer a yes with a short preview of how it would work for them;
the full thing goes on the call.

```
{{firstName}},

If we could get you <the outcome, for their kind of business or tied to the trigger>,
without <the work they'd otherwise do themselves, or the pain they'd have to deal with>,
would that be useful?

<The case study: a business like theirs, what changed, the result with a number.>

PS <risk reversal, lower friction or no obligation>

<sender full name>
<company>

Reply "stop" if this isn't relevant and we won't email again.
```

**Example (illustrative only: the client, numbers and terms are made up to show the shape):**

```
{{firstName}},

If we could get {{companyName}} 10 more valuation appointments a month, without your
negotiators spending their mornings cold calling, would that be useful?

We did this for a three branch agency in Leeds. They booked 14 extra valuations in their
first month.

PS No call needed, I can send over how it would work for {{companyName}}.

{{sendingAccountName}}
Acme Outbound

Reply "stop" if this isn't relevant and we won't email again.
```

**Part by part:**

| Part | What goes in it | Pillar | Cap |
|---|---|---|---|
| The question | the outcome in their units, then "without" the work we take off them, then "would that be useful?" | economic outcome + mechanism + first yes | 35 words |
| The case study | one business like theirs (type, and place or size), what changed, the result with a number | relevant proof | 25 words |
| PS | a risk reversal the offer has agreed, a lower-friction next step, or "no obligation" said plainly | de-risk | 30 words |
| Sign-off | sender full name, then company, one per line | | |

- **The outcome is theirs, in their units:** valuations, booked jobs, tenders won, hires
  made. With a trigger, tie it in: "now you've opened the Leeds branch". A number in the
  outcome must come from the case study or the offer. Without one, say the outcome without a
  number, never an estimate in our own voice.
- **The "without" clause carries the mechanism.** Name the concrete work we take off them
  ("without your negotiators cold calling", "without writing a single bid yourself").
  "Without the hassle" says nothing and is a mechanism fail, which doesn't ship.
- **The case study is real or the template isn't eligible.** It comes from the offer's proof,
  as written. No case study: use another template, never write one.
- **The PS reverses only risks the client actually takes on.** "No obligation", "no call
  needed" and "I'll send it over first" are always safe. A guarantee or a free trial only
  if the offer lists it as agreed.
- **Sign-off:** the sender's full name, then the company, one per line. A client with
  several senders uses `{{sendingAccountName}}` for the name. No title, no website, no domain.
- Everything else in SKILL.md still applies: no greeting, no dashes, no price, no links,
  light spintax (never in the stop line or numbers), the stop line as the very last line.

### 4. Trigger and proof (any client with a dated trigger and a named result)

**Use when** every lead carries a dated trigger, the client has one nameable peer result with
numbers, and a pay-on-result (or equivalent) term is agreed.
**Shape:** `<trigger noun> at <company>` subject → the trigger and what it makes them need now →
one peer result with three numbers, same type and place as the reader → "you only pay for …" →
ask to send the breakdown → PS with one LinkedIn detail tied to the job they do now → sign-off →
stop line.
The full part-by-part framework, the data plan, the fallbacks when a part is missing and two
worked examples are in `references/trigger-proof-framework.md`.
