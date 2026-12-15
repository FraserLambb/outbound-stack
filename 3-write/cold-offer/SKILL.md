---
name: cold-offer
description: Build the cold-traffic offer for one segment of your business (or a client's) before any cold email copy is written. Reads what you supply (the company's website, a folder of notes, an ICP, a what-we-do doc, pitch decks, case studies), scores the offer as it stands against the five pillars of a cold offer — economic outcome, research trigger, novel mechanism, first yes, relevant proof — then BUILDS new offers from the parts with five generators (money map, signal map, mechanism map, first-yes map, proof and terms), written in each of the four template shapes the material can support (Finding, Ready-made, Outcome question, Trigger and proof). Every offer carries a make-more-money line (a revenue chain turns risk- and save-shaped services into the revenue the buyer wins) and is written as one plain front-end line, which may lead on a concrete risk finding, with the terms to propose kept apart from what copy may claim. Saves `offer.md` in the working folder with the signal lane your list build needs and the offer inputs /campaign-copywriting needs. Use when the user says "draft the offer for <company>", "build the offer", "create an offer", "new campaign for <company>", "what's our cold offer", "score this offer", "why is this campaign getting no positive replies", or before building a lead list and writing copy.
---

# Cold Offer — build the offer from the parts, then score it

A cold buyer doesn't know the client and isn't looking. The offer has to earn the reply on
its own, and polishing copy on a weak offer is the most expensive mistake in outbound.

**The client's documents are parts, not the offer.** The what-we-do material (the
website hero, the pitch deck, a what-we-do doc) usually holds a sentence the client
already uses. That sentence was written for warm traffic: it assumes the reader is
looking. This skill takes it apart, scores it as the baseline, then builds new offers from
the parts with the five generators in `references/generators.md`. Ranking what the docs
already say is a failed run.

## Read these every run
- `references/pillars.md` — the five pillars and the gate. The criteria.
- `references/generators.md` — how each pillar builds an offer. The moves, with the
  examples they came from. This is the file that does the work.
- `references/evidence.md` — a worked campaign post-mortem, and where your own campaign
  results go. The local proof.
- `references/questions.md` — the question bank for steps 3 and 7.
- `references/front-end-offers.md` — the one-line shape every offer must fit, its test
  (simple, no AI language, plain punctuation), and 30 industry examples. Examples of the
  shape, never lines to copy.
- `references/core-offers.md` — the paid deal behind the front-end line: 30 examples of
  guarantee, trial, pay-per-outcome and shared-risk terms, grouped into thirteen structures.
  Models for step 7's "propose to the client" list; never in copy until agreed, never with
  a price.
- `/campaign-copywriting`'s `references/frameworks.md` — the four house email templates.
  Step 6 writes the offer in each shape they define, and Month 1's two arms are picked by
  its rule.

## Step 1 — Gather the inputs
Work from what the user supplies. Any of these will do, and more is better:
- **A folder of notes or documents** in the working folder (or a path the user gives):
  an ICP, a what-we-do doc, pitch decks, case studies, call notes, proposals.
- **The company's website.** Read the homepage, services, pricing, case studies and about
  pages.
- **Pasted documents** in chat.
- **A previous `offer.md`** in the working folder (see step 2: that makes this a re-run).

If there is nothing beyond a company name, read the website and ask for the what-we-do
basics in step 3.

## Step 2 — Read everything, and extract the parts
- Read every file in full, never from a preview or a summary.
- Identify documents by **content, not filename**. Two kinds matter most: the **ICP doc**
  (who buys, their titles, pains, triggers and signals) and the **what-we-do doc** (what
  the client actually delivers and sells, proof, objections, banned language). Raw client
  material (pitch decks, consultancy PDFs, call scripts, proposals) counts too — read it.
- The what-we-do doc often holds proof points, objections, banned language and a "what we
  need from the client" list — use those as they are. Its offer sentence is a part, not
  the answer. If there is an older market-sizing doc, ignore its market counts and
  verdicts.
- If a previous `offer.md` exists, this is a re-run: read it and report what
  changed. A re-run may land on the same signal as the old doc (the facts don't change),
  but its offers must differ in the lane rule, the money line or the first yes, and the
  "what's new" line says which.
- **Fill the parts list** from `generators.md` before anything else, in memory, not in a
  file: capabilities · the paid outcome and its unit · buyers and what each title is
  measured on · the buyer's money flows · who's watching the buyer (their customers,
  procurement, tender panels) and what they check · observable facts about a company · proof ·
  banned words, claims and tone · agreed terms as they stand · the offer sentence as it
  stands. A part with no source is a gap, not a guess.

## Step 3 — Settle the basics
One short message, best guess under each, then wait. If told to proceed on the guesses,
proceed and mark every guess `[assumed]` in `offer.md`.
- **Which segment.** One offer per segment. Use `AskUserQuestion` for the pick.
- **First campaign or relaunch.** For a relaunch get the numbers from the sending
  platform's campaign analytics (or ask the user): sent, human replies, positives, per
  variant where it exists.
- **Terms as they stand.** Which guarantee, trial, exit or pay-on-result terms the client
  has actually agreed. The answer is often "none": that is fine, it's what step 7 is for.
- Anything else the docs don't settle from the "Before the pillars" and "Constraints"
  sections of `questions.md`. Never ask what a doc already answers.

## Step 4 — The baseline gate
Score the offer **as it stands** (or as it ran, on a relaunch) against the gate in
`pillars.md`, each pillar **pass · partial · fail · unused · unknown**, with the evidence
line behind each. `unused` means the docs hold the material and the offer ignored it.
Show it:

| Pillar | Result | Evidence | What would lift it |
|---|---|---|---|

Count the passes and name the buyer's quadrant (cold × already looking / not looking).
This is the answer to "how does the current offer stack up". It is not the output.
`unused` is a baseline score only; a new offer scores pass · partial · fail.

A baseline Economic fail is normal: the offer as it stands is usually framed on risk or a
saving, and step 5 fixes it.

- **If Economic fails at the root** — generator 1's revenue chain finds no route for any
  capability, and the docs back no loss line either — stop, show the routes tried, and
  say the paid offer itself needs rebuilding before any cold offer can work. Rare: almost
  any service changes something the buyer's own customers check.

## Step 5 — Generate
Run the five generators in `references/generators.md`, in order, over the parts list.
Each produces a short table; show all five, compactly. This is the step that makes the
skill worth running, so don't skip a generator because the docs look thin — thin docs are
exactly when the generators earn their place.

1. **Money map** — the buyer's money flows × the client's capabilities, every cell typed
   (make · save ~90% · time ~90% · risk), then every cell that isn't make-money run
   through the **revenue chain** (route · who's watching · the links, against the four
   chain tests) to the revenue it wins, or dropped. Save and loss lines survive only as
   supporting lines the docs back.
2. **Signal map** — for each surviving cell: the observable fact, its source and lookup,
   the segmentation rule that stacks the deck, the dropdown test, the estimated eligible
   share. This becomes the lane spec for your list build. A share measured on the whole
   market is directional; label it so, and re-measure it on the segment when the list is
   built.
3. **Mechanism map** — every capability through the five patterns, with who it surprises
   and its shelf life.
4. **First-yes map** — candidates from `/lead-magnet-brainstorm`'s archetypes, scored on
   direction, effort asymmetry, friction, the client's delivery capacity, and whether the
   CTA points at the win in the money line. Distinguish
   **assets you build** (a write-up from DNS, a benchmark, a checklist: unlimited, but
   the client signs off the template since it goes out in their name) from
   **client-delivered work** (a restore test, a marked-up questionnaire: capacity-bound,
   and on the propose list until agreed).
5. **Proof and terms** — real proof with its transfer shape, and two lists that never
   merge: **may claim** (agreed) and **propose to the client**.

## Step 6 — Write the offer in the four template shapes
The offer and the template are one choice. Take the strongest
cells from the generators and write the client's offer in each of the four shapes in
`/campaign-copywriting`'s `references/frameworks.md` that the docs and the data support:

| Shape | Built from | Not built when |
|---|---|---|
| **1 Finding** | the signal map's per-lead check + the fix or model we'd send | no check every lead carries |
| **2 Ready-made** | the first-yes map's built asset for their kind of business | never: this is the fallback, always built |
| **3 Outcome question** | the money map's outcome + the work we take off them + one real case study | no real case study |
| **4 Trigger and proof** | a dated trigger + a named peer result + agreed pay-on-result terms | any of the three missing |

A shape that can't be built gets one line, "not built: <why>", never a padded offer.

**Every one carries a make-more-money line.** The front-end line may open on a concrete
risk finding on their own thing (hard rule 1); the revenue money line is still in the offer
record and the body.

For each offer:
- **The template** — which of the four shapes it is.
- **The offer** — its one line, from `references/front-end-offers.md`. Finding and
  Ready-made: work already done, a concrete finding or result in their units, one thing to
  send, "Can I send it?". Outcome question: "If we could get you …, without …, would that be
  useful?". Trigger and proof: the trigger, the peer result, "you only pay for …". Plain
  words, full stops and commas, about 30 words at most, and it passes that file's test; if
  it can't, the first yes is too weak and it goes back to generator 4.
- **Money line** — the revenue route and its chain (the finding → who's watching → the
  deal), passing generator 1's chain tests, plus any supporting save-time, save-money or
  loss line with the doc that backs it. Mandatory. "No revenue route — loss-framed" only
  when generator 1 found none, naming the missing link.
- **What's new** — the element that isn't in the client's existing material, and the
  generator that produced it. This line is mandatory. An offer with nothing new is the
  what-we-do sentence reworded, and it fails.
- **Pillars it stands on** — each with the evidence it relies on.
- **The signal and its lane** — the fact, the source, the segmentation rule, the estimated
  share. Whether it beats the dropdown test.
- **The first yes** — the CTA, what they get on a yes, and how it passes the direction test.
- **Proof line** — real proof only. None = write "none — gap".
- **Terms it needs** — from the may-claim list, or "proposed: <term>" if the offer only
  works once the client agrees something.
- **Shelf life** — if it's mechanism-led, how long before the market catches up.
- **Its gate** — the five scores for this offer, shown beside the baseline.
- **Example opener** — ONE email, 50–110 words, in this offer's template
  (`frameworks.md`), carrying the pillars. A sanity check that the offer
  writes cleanly, not the sequence.

**Month 1 of a client: two arms, picked by rule.** No judgment
call; the same rule as `frameworks.md`, Picking:
- **Arm A:** the Outcome question if it was built (a real case study exists), else Ready-made.
- **Arm B:** Finding if it was built, else Trigger and proof if it was built, else a second
  Ready-made on a different thing to send.
- Name both arms, and for each a line on why it holds in each Month 1 segment.
- **Every Month 1 segment**, one campaign per segment (up to 6; a client with more puts
  its smallest segments together), each testing arm A against arm B. An arm that only
  works in some segments (a case study from one industry, a check only one industry
  carries) is flagged with the segments it holds in, and the other segments take the next
  arm the rule gives them.
- **Capacity comes from segments, not floors.** If your list build's counts say these
  segments can't keep the inboxes full for three months, the fix is more segments: back to
  the ICP for the overlooked and adjacent ones, each with its own campaign.
  Never lower a size floor or widen to an any-industry search to make the number. Segments
  past the Month 1 six are the bench, and they take over when a running segment's search
  is used up. Say which bench segments each arm would carry to.
- **After Month 1:** the winning arm is tested against the next shape the rule allows.

**Signals and the gap check.** Every client also gets a signal campaign: one that emails
a company only when a timing signal fires. Name, from this offer:
- **Which signals say "now"** for this buyer, from: `hiring` (the job functions or title
  words that matter), `new_leader` (the titles that buy), `growth`, `new_director`,
  `ch_filing` (a new Companies House filing), `funding`.
- **The gap check**: what the offer fixes (`fixes`), the evidence that it's missing at a
  company (`missing`), where to look (`look`: site, socials, tech, mail, maps), and the
  one phrase copy says after the company name when it is missing (`sentence`, e.g.
  "doesn't seem to have a podcast or video series of its own yet"). The phrase must be
  true for every company the check flags, so keep it modest ("doesn't seem to").

## Step 7 — Terms to propose, and gaps
Two lists, in priority order, each item tied to the pillar it lifts:
- **Propose to the client** — the commercial terms from generator 5 that would lift the
  recommended offer (pay-on-result, a free first unit of work, a preloaded trial, credit
  after the call, a pilot with an exit, or one of the thirteen structures in
  `references/core-offers.md` written in the client's service and currency), with what the client
  risks in each. These are
  the client conversation, never the copy.
- **Gaps** — what to get from the client: a named or sector-and-size story → Proof; a
  price range → Economic; who their customers sell to and what those buyers check →
  Economic (the revenue chain); the underwriter behind a cover → Mechanism; delivery capacity
  → First yes; the do-not-contact list → launch.

## Step 8 — Save `offer.md` in the working folder
- Write the doc in markdown to `offer.md` in the working folder (or the client's folder,
  if the user named one). Head it `<Client> - Cold Offer`.
- If an `offer.md` already exists, never overwrite or delete it — save the new one as
  `offer-YYYY-MM-DD.md`.
- Contents, in order:
  1. date · segment · first campaign or relaunch (with the numbers) · quadrant
  2. the client's rules: banned words and claims, tone, terms as they stand
  3. **the baseline gate**
  4. **the five maps**, compact
  5. **the offers**, one per shape built (and "not built: <why>" for the others), each
     with its gate
  6. **Month 1: arm A and arm B**, picked by the rule, and the segments each holds in
  7. **Signal lane for your list build**: eligibility rule · source and lookup · the
     enrichment column that computes it · the per-lead fact carried into copy (the seventh
     variable, if any) · the fallback lane for leads without it · estimated eligible share
  8. **Offer inputs for /campaign-copywriting** (framework-agnostic, never skeleton slots):
     signal (the fact and how it's phrased) · money line (the revenue route and its
     chain, plus any supporting save or loss line and its source) · mechanism · first yes and CTA ·
     proof or "none" · the objection to pre-handle · terms copy may claim · banned words
  9. **terms to propose to the client** · **gaps**
  10. the documents it was built from
- Tell the user the file path, and show the baseline gate, the offers and the Month 1
  arms in chat.

## Step 9 — Hand off
- Signal lane → your list build (measure the eligible share on a random sample of the
  list, then build the lane so every lead carries the fact). If the signal needs a source
  beyond database filters → `/gtm-strategy`
- The offers → `/campaign-copywriting` (reads this `offer.md` and writes the sequence for
  Instantly or your sending tool); in Month 1, arms A and B → its Month 1 mode →
  `/spam-word-checker` → render per lead from your lead list
- Weak first yes with no better candidate → `/lead-magnet-brainstorm`, carrying the
  direction test
- Economic fails at the root → rebuild the paid offer itself (the outcome, the
  deliverable, the terms) before any cold offer, then run this skill again

## Hard rules
1. **Every offer carries a make-more-money line, but the front-end line may lead on a
   concrete risk finding**. "We found 4 staff logins from your
   domain in breach dumps", "2 of your job ads have wording that could start a tribunal
   claim", "your lines go dead in the copper switch-off" are allowed: a specific problem
   we found on something of theirs, with the fix to send. Abstract risk reduction is
   still banned: "protect your business", "reduce your exposure", "peace of mind" fail.
   Run the revenue chain (generator 1) for every offer anyway; the money line sits in
   the offer record and the body (`evidence.md`).
2. **Two lists for terms, never merged.** Copy may carry only what the client has agreed.
   Everything else is "propose to the client" and goes in step 7, never in an opener.
3. **Never invent** proof, customers or numbers. Missing = say so = a gap.
4. **The client's banned words and claims override the framework.** If a client bans
   "guarantee", the guarantee move is off for them; in the managed security case in
   `evidence.md`, the financial breach cover included as standard is the risk reversal
   instead.
5. **Savings ride beside the money line, never as the frame**, and need ~90% of a
   meaningful cost or time that the client's docs support, or they're dropped. Make money
   + save time is a welcome pair.
6. **Every offer names its signal's source and segmentation rule.** A signal without a
   lookup is a wish.
7. **Every offer carries a "what's new" line.** Naming the generator is part of the line.
8. **Example opener: no qualifying question.** Write around missing data with a phrase
   that's true either way, and put any estimate in the mouth of the third party who'd
   make it. The client's own published figures stay in the client's voice.
9. **Example opener obeys `/spam-word-checker`**: no greeting (never Hi, Hey or Hello —
   the first name stands alone), no em dashes, none of its hard-block wording (common
   business words are fine).
10. **One offer per segment.** Different buyers need different offers.
11. **Baseline before building.** The gate on the offer as it stands is shown before any
    new offer is drafted, so the improvement is visible.
12. **Every offer is one simple front-end line** that passes the test in
    `references/front-end-offers.md`: no AI language, no dashes, semicolons or other
    fancy punctuation, and an ask to send a thing, not for a call. The 30 examples there
    show the shape; follow the framework, not the wording.
13. **Close the loop.** When a campaign built on an `offer.md` has run, add its post-mortem to
    `references/evidence.md` — that is how the rules get sharper.

## Acceptance tests
Run on the managed cybersecurity case in `evidence.md`, from that client's own documents
only (or on any client whose last campaign you have post-mortemed there). All five must
hold; if one doesn't, fix the skill, not the test.
1. The baseline gate reproduces `evidence.md`: Economic fail, Research partial, Mechanism
   unused, First yes fail, Proof fail, and "guarantee" is flagged as banned.
2. Each offer built contains at least one element that is not in the client's existing material, and its
   "what's new" line names the generator.
3. Every offer's signal has a source, a lookup and a segmentation rule.
4. No opener contains a greeting, an em dash, a qualifying question, a banned word or a
   proposed term.
5. Every offer's money line names a revenue route and who's watching, has at most two
   links each the buyer already believes, and carries no number without a source. No
   offer is framed on risk, or on a saving alone.
