# Generators — how the five pillars build an offer

`pillars.md` says what a cold-traffic offer has to have. This file is how you make one
from a client's parts. Source: Eric Nowoslawski (Growth Engine X), "5 Pillars of a Cold
Traffic Offer" (https://youtu.be/xytg7S_yUGQ) and "Anatomy of Great Cold Email Writing"
(https://youtu.be/oBoYmrI4Nhk), paraphrased, plus the campaign post-mortems in
`evidence.md`. Every pattern below names the example it came from, so you can check the
move against the original.

**The rule that makes this work: the client's documents are parts, not the offer.** The
offer sentence in the what-we-do material was written for a reader who is already looking. Take it apart and
rebuild it for one who isn't.

## The parts list — fill it before running any generator

| Part | What it is | Where it comes from |
|---|---|---|
| Capabilities | what the client can DO, one line each, no adjectives | what-we-do doc ("what is actually delivered"), website features |
| Paid outcome | what a customer buys, and the unit (retainer, project, seat, site) | what-we-do doc offer section, pricing page |
| Buyers | the segment, the titles, what each title is measured on | ICP doc (segments, titles) |
| Money flows | every place money moves for **the buyer** (not the client) | ICP doc pains and psychographics |
| Who's watching | whoever checks the buyer before paying them: their customers, procurement, tender panels, insurers, investors, review readers, and what each one checks | ICP doc (who the buyer sells to, audit and tender triggers), the buyer's own case studies |
| Observable facts | anything about a company you can see from outside | ICP doc tech signals and signal-based targeting |
| Proof | named customers, anonymised stories, numbers, logos, reviews | what-we-do doc proof and case-study sections, Clutch, G2, the site |
| Banned | words, claims and tone the client forbids | what-we-do doc preamble, messaging guide |
| Terms as they stand | guarantee, trial, exit, pay-on-result, as agreed today | what-we-do doc offer section |
| The offer as it stands | the sentence the client uses now | what-we-do doc, website hero |

A part with no source is a gap. Write "none" and move on; don't fill it from general
knowledge of the industry.

---

## Generator 1 — the money map (Pillar 1: economic outcome)

**Question: how does this capability help the buyer win revenue?**

Every offer this skill builds is a make-more-money offer, whichever pillar leads it. This
generator finds the revenue line each offer carries.

1. List the buyer's money flows. Revenue in: customers, contracts, renewals, upgrades,
   tenders. Cash out: suppliers, payroll, premiums, tools paid per seat. Money stuck:
   debtor days, stock. Money at risk: an hour of stopped production, a lost contract, a
   fine, a payment sent to the wrong account.
2. Cross each flow with each capability. Every cell is a candidate outcome, written in the
   buyer's units ("hours of production", "pro-plan upgrades", "subscribers a month").
3. Type every cell: **make money · save ~90% of a cost · save ~90% of a time · reduce risk.**
4. **Run the revenue chain (below) on every cell that isn't already make-money.** A risk
   cell becomes the revenue the risk stands between the buyer and. A save cell becomes the
   revenue the freed hours or budget go into. Drop any cell no route survives.
5. **Save cells ride beside a money line, never as the frame**, and only where the
   client's docs support the claim and it removes most (~90%) of a cost or a time the
   buyer visibly pays today. Make money + save time is a strong pair.
6. **Losses avoided are supporting lines too**: downtime at £X an hour, the premium, the
   payment that never arrives. Risk reduction has never worked cold: Eric has never seen
   it, and the managed cybersecurity campaign in `evidence.md` confirmed it. There, loss
   framing beat risk framing; revenue framing is the step past it.
7. Implicit money counts. Fewer bad reviews means more customers even if the email never
   says "revenue".

### The revenue chain — any capability into a make-money line

Follow what the capability changes until it reaches a decision someone makes with money
that goes to the buyer:

**capability → what it changes that someone outside can see → who's watching the buyer →
the money decision they make → the buyer's revenue**

Who's watching comes from the parts list. Then pick the route:

| Route | The money | Capabilities it often fits |
|---|---|---|
| Win | the buyer's own buyers check this before choosing a supplier: security questionnaires, supplier audits, due diligence, tender scoring | security, compliance, accreditation, quality, insurance |
| Unlock | a door that stays shut without it: bigger accounts, public-sector frameworks, a regulated sector, a new market | certification, compliance, capacity, integrations |
| Convert | more of the pipeline they already have turns into sales | reviews, website, response speed, trust signals, content |
| Keep | renewals and repeat business that walk after an incident or a bad experience | uptime, support, service quality |
| Charge | a higher price the proof now justifies | positioning, certification, published results |
| Redeploy | the hours or budget freed go into selling or billable work: the make money + save time pair | automation, outsourcing, tooling |

A capability can fit more than one route; keep the one with the shortest believable chain.
Redeploy is the weakest, and needs a named person or budget ("your ops director's
Fridays"), never "free up time".

**The chain tests.** Every money line passes all four, or it doesn't go in:
- **Already believed.** Each link is something the buyer accepts without being
  persuaded. "Your customers send security questionnaires" is believed; "a new logo
  doubles revenue" isn't.
- **Two links at most** between the finding and the revenue. A longer chain reads as
  spin to a cold reader, and they stop trusting the finding too.
- **Names who's watching.** "Win more deals" is a slogan; "the panel scoring your next
  tender" is a chain.
- **No invented numbers.** A revenue figure comes from the client's docs or a third party
  who'd make the estimate (hard rule 8); otherwise the money is said in words.

If no route survives for any cell, build on the strongest loss line the docs support,
label it in `offer.md` as "no revenue route — loss-framed", and put the missing link on the
gaps list (usually: who the buyer sells to, and what those customers check). If there's no
loss line either, that is the root failure in step 4.

| Pattern | The move | Where it came from |
|---|---|---|
| Make money, whole email | the outcome is revenue, stated in their units, with a number from a peer | Ember: turn your newsletter into an acquisition funnel by growing it with competitors' subscribers; "36k a month for an AI company". Anthropic replied |
| ~90% save on a cost they visibly pay | name the tools they pay per seat, offer one flat price, CTA "can I run the numbers?". In this skill the saving rides beside a money line, not in place of it | Instantly against per-seat sales tools. Worked until competitors copied it, then the mechanism moved on |
| Save time — only if they do the task | "save 90% of your bookkeeping time" fails because owners don't do their own books | Eric's counter-example |
| Revenue behind the risk | the service is risk-shaped; the email is about the revenue the risk stands between them and | review removal: fewer bad reviews, more customers |

Output: the cells that survive, each with its route, its chain (the links, in the buyer's
words), its money line, any supporting save or loss line with the doc that backs it, and a
"provable?" column (a client number, a peer number, a third party's estimate, or nothing).

---

## Generator 2 — the signal map (Pillar 2: research trigger)

**Question: what can we see from outside that says this company has the problem now, and
how do we build the list so every lead already has it?**

For each surviving money cell:

1. **Name the observable fact.** Ladder: common (title, tech installed, hiring, funding)
   → better (an event they sponsor, a recent review, a public number) → strongest (a
   review naming the exact problem; visible physical evidence; their own published
   material quoted back).
   **Pair it with a revenue moment where you can**: bidding on tenders (Contracts Finder,
   Find a Tender), hiring sales or bid staff, entering a new market, a new enterprise
   customer announced. The finding shows the problem; the revenue moment shows the deal
   it's standing in front of, which is what the money line is about.
2. **Name the source and the lookup.** Google reviews (rating, count, review text) ·
   LinkedIn (followers, last post date, cadence) · DNS (MX, DMARC) · the pricing page ·
   job boards · Companies House (filed accounts, PSC, new officers) · certification
   registers · Contracts Finder and Find a Tender · ad libraries (Facebook, Google) ·
   satellite imagery · tech-stack tools · the company's own site.
3. **Write the segmentation rule that stacks the deck**, so the signal is possible and
   worth acting on. Eric's, across both videos (A = Anatomy of Great Cold Email Writing,
   P = 5 Pillars; the full P examples are under Pillar 2 in `pillars.md`):

   | Client | Segmentation rule | Why those bounds |
   |---|---|---|
   | sales training (P) | just hired eight new sales reps, or posted on LinkedIn asking for sales training | a warm offer only sells cold to a list tight enough to behave warm |
   | review removal (A) | Google rating 3.8–4.3, healthy review count | below, they've stopped caring; at 4.9 with thousands of reviews, one review isn't worth paying to remove |
   | LinkedIn scheduling (A) | 5,000+ followers, posting but inconsistently | active enough to have a feed, inconsistent enough to need help |
   | explainer videos (A) | SaaS with a free or entry plan | they want upgrades, not sales calls |
   | Reddit ads (A) | currently running Facebook ads | the spend and the creative already exist |
   | QR-code activations (P) | sponsors of the NFL, NBA, World Cup, major marathons, found with parallel.ai | contact 2–4 months before the event repeats, once they're sponsoring again |
   | parking-lot resurfacing (P) | Yelp or Google reviews mention potholes, or satellite imagery shows them | the problem is visible without asking |

4. **Run the dropdown test.** Could a competitor rebuild this list with one database
   filter? If yes, add a condition until they couldn't.
5. **Check the signal changes the premise**, not just the first sentence. "Your last post
   was 6 days ago" changes what the email is about; "saw you're the MD" doesn't.
6. **Estimate the eligible share** of the segment. Measure it on about 300 random
   companies from the lead list before the lane is built; below roughly 15% a signal can't feed a
   campaign on its own and becomes a priority overlay instead.

A tight signal-led list behaves like warm traffic. That is how a warm offer sells cold:
sales training only to companies that just hired eight reps.

Output: per cell, the fact · source and lookup · segmentation rule · dropdown result ·
estimated share. This is the lane spec `offer.md` hands to your list build.

---

## Generator 3 — the mechanism map (Pillar 3: novel mechanism)

**Question: which capability, shown a certain way, would surprise the right buyer that
it's possible at all?**

Buyers are solution-aware: they know every service in their inbox exists. Run every
capability through the five patterns:

| Pattern | The move | Where it came from |
|---|---|---|
| Show them the problem live | run a check on their own business and put the result in the email | Scrunch: "I searched ChatGPT for [product]; your two competitors appeared and you didn't; here's the query I used." Landed Skims. Decayed within a month once copied; now it only works with the bottom of the market |
| Remove a chore they assumed was unavoidable | a step of their work that now happens on its own | Salesflare: a Chrome extension that logs reps' LinkedIn conversations into the CRM automatically. The CRM pitch itself got nothing |
| Reach they didn't know was buyable | an audience they can't currently target | AimLogic: identify visitors landing on a competitor's site and hand over hashed IDs to advertise to; "JP Morgan trusts us to do this". 24 interested on the slide-11 campaign |
| Replacement playbook | find followers of a category's tools, infer the incumbent, lead with that tool's weaknesses: "replace what is failing" | meeting recorders (5 Pillars slide 11, competitor-page follower signal). Instantly's per-seat pitch is the same move on price |
| The 80%-done template | a proven process where they only tailor the last fifth | project-management agencies: "we distilled how strong agencies run this process" (5 Pillars slide 11). Also Reddit: "I'll import your whole Facebook ad library and convert it" (Anatomy video) |

The full examples, with why each worked, are under Pillar 3 in `pillars.md`.

The mechanism can be the **delivery, not the product**. To a buyer who assumed reviews
were permanent, "you only pay once it's removed" is the surprise. To a manufacturer whose
backups have never been test-restored, the restore test is.

**Flag shelf life on every mechanism.** A check anyone can run decays in months. A
mechanism that needs a certified stack, an underwriter or a proprietary data source lasts
years.

Output: per capability, the pattern · the sentence · who it surprises · shelf life.

---

## Generator 4 — the first-yes map (Pillar 4)

**Question: what is the smallest free step that gives the buyer something real and moves
them toward the paid outcome?**

Candidates come from `/lead-magnet-brainstorm`'s archetypes: audit or diagnostic · data
piece · competitive intel · template or checklist · intro · quick-win work ·
specific-to-them analysis · tool access · 15-minute working session · benchmark.

The 5 Pillars deck's three, by what each moves forward (slide 13): a free sample (try
Pro-Matrix on a restoration: product experience) · a useful list (competitor engagers in
a live list: mechanism experience) · a lead magnet that diagnoses the exact problem the
service solves (decision progress). Full examples, including the Loom-audit trap and the
chocolate fix, are under Pillar 4 in `pillars.md`.

Score each candidate on four things:

- **Direction.** Does it build momentum toward buying? A free Loom audit or a report gets
  yeses and no meetings: hand-raisers. The fix is direction, not generosity. The chocolate
  platform offered "$200 credit" and got yeses and no meetings; "see the platform on a
  call, $200 gift card after" booked them. Attach the value to the forward step.
- **Effort asymmetry.** Is it built before they reply? The LinkedIn trial arrives
  "already loaded with context about your business". The Reddit rep imports the ad
  library. The storyboard is ready for the call.
- **Friction.** Can they claim it with one word? No access, install or form. "Reply
  'post'" is the model.
- **Pointed at the win.** The CTA frames what they get as the step toward the revenue in
  the money line (the deal, the tender, the customers), not as a free audit or a fix.
- **Delivery capacity.** Can the client actually do this N times a week? Never promise
  free work the client hasn't agreed; put it on the propose-to-client list instead.

Output: two or three first yeses per offer, each with the CTA wording and what happens
after the yes.

---

## Generator 5 — proof and terms (Pillar 5, and the guarantee under Pillar 1)

**Proof.** List everything real. For each item, the transfer shape: same procedure · same
mechanism (known adopters) · same outcome (a number in the same channel). Peer and
transferable, or it doesn't go in. In a small niche one recognised name carries the
whole message: the SEO firm whose only working email was "we did the SEO for [the
manufacturer everyone knew]"; "I helped Clay go from $150k to $2.2M ARR, want the
playbook?" A name the reader has never heard of adds nothing, and Eric leaves it out
rather than pad the email.

The deck's three transfer shapes (slide 15): same procedure (Young Innovations, used in
20M+ restorations) · same mechanism (AimLogic: Microsoft and JP Morgan use the algorithm)
· same outcome (Ember: +36k and +22k subscribers a month). Reddit → Twitter shows proof
carrying an email that has almost nothing else. Full examples are under Pillar 5 in
`pillars.md`.

**Proof can build the list (slide 16).** When the client has one case study that its
niche already knows, turn it into a segmentation rule: email only the companies that look
like it (same model, size and buyer), open on "we were the team behind [it]", and offer to
walk through how that exact playbook maps to them. The SEO firm's version reached about 50
lookalikes and was the only thing that ever worked for it. It won't scale, and it doesn't
need to. Hand the lookalike rule to generator 2 as a signal lane; the proof-led offer in
Assembly is built on it.

**Terms.** Two lists, never merged:

- **May claim** — what the client has agreed in writing. Only this list reaches copy.
- **Propose to the client** — terms that would lift the offer and need the client's yes:
  pay only on result (review removal) · a free trial preloaded with their context · credit
  or a gift after the call · a free first unit of the work (a restore test, a storyboard,
  a converted ad set) · a pilot with a defined exit · a guarantee, where the client's
  messaging allows the word. For each: which pillar it lifts and what the client risks.
  `core-offers.md` holds 30 worked core offers grouped into thirteen structures (deadline or
  refund, result or credit back, paid trial with a free exit, fee held until the result,
  flat rate with no contract, pay per outcome, we cover the switch, funded from savings,
  we cover the loss, service level or we pay, fixed again free, pay after it's proven,
  not happy don't pay). Pick the one or two the client can measure and stand behind.

A proposed term never enters an opener. It enters `offer.md`'s "propose to the client" list
and the next client conversation.

---

## Assembly

1. Take the strongest cell from each map.
2. Write the offer in each of the four template shapes the docs support (SKILL.md step
   6: Finding, Ready-made, Outcome question, Trigger and proof). An offer is one sentence
   in the buyer's language plus the five parts plus its own gate.
   **Every offer carries a revenue money line from generator 1, whichever shape it
   is.** The shape decides what opens the email; the money line is the reason to
   care in all of them. A save-time, save-money or loss line may sit beside it where the
   docs back it.
3. **The create test.** Every offer must contain at least one element that is not in
   the client's existing material, and name the generator that produced it. The
   what-we-do sentence reworded fails.
4. **The all-five shape to aim at** (review removal): signal → mechanism → money with the
   risk on us → peer proof → a call that is about their case, not our pitch → a PS out in
   case the signal was wrong.
   **The make-money shape, for a client whose service is risk- or save-shaped:** the
   finding (the signal) → who's watching → the revenue it's costing them or could win →
   the fix as the way to win it → a first yes pointed at the win.
5. Pick the quadrant. Cold and not looking: the money and the mechanism carry it. Cold
   and already looking (a live signal): the signal carries it and the copy can be short.
6. Score each offer on the gate and show it beside the baseline.

**A worked example of the difference.** A managed cybersecurity firm's what-we-do doc
says "stay operational without building an internal security team, backed by financial
breach cover". Ranked, that is a
risk offer with a good mechanism underneath. Built: *we test-restore one of your servers
whole, onto clean hardware, and hand you the result to show your next customer audit; if
it doesn't come back, you pay nothing until it does.* Mechanism (bare-metal restore,
which its what-we-do doc says almost nobody does) from generator 3 · first yes (the test is worth
having on its own, and it's evidence for the audit) from generator 4 · money line on the
Win route (the customer audits its ICP doc lists check continuity before the buyer keeps or
wins the contract; a tested restore is something to hand over), with hours of stopped
production as the supporting loss line, from generator 1 · signal (on-premise Exchange in
MX, the ICP doc's "strong legacy signal") from generator 2 · and a pay-on-result term that goes
on the **propose to the client** list, not in the copy.
