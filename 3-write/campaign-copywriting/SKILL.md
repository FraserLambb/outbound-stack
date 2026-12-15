---
name: campaign-copywriting
description: Write the cold email sequence for one segment of your business or a client's from its agreed offer. Reads the offer from /cold-offer (offer.md in the working folder, or pasted in; run /cold-offer first if there isn't one), confirms direction and angles, then writes an Instantly-ready sequence with two step-1 bodies on the four templates in references/frameworks.md, each built to a lever plan and a per-lead data plan, scored on the five pillars before it is shown (a mechanism or first-yes fail does not ship), built to per-pillar word caps, ending with a PS, a sign-off and a plain stop line, with light spintax, at a fifth-grade reading level, plus two follow-ups. No links, no price, no qualifying questions. Use when writing a cold email campaign, "write the copy for <client>", "draft the sequence", "draft the copy", "give me angles", or straight after /cold-offer.
---

# Campaign copywriting

Writes the step-1 bodies and two follow-ups for one client segment, from the offer
`/cold-offer` already agreed. This skill never re-decides the offer.

**The chain:** `/cold-offer` (the offer) → **here** → `/spam-word-checker` → you render
the copy per lead → you load the campaign into your sending tool (Instantly, Smartlead).

**References, all in `references/`:**

- **`frameworks.md`** — the four house templates, with worked examples under each. Read
  before drafting step 1.
- **`craft.md`** — **the six questions and ten levers** (needed for the lever plan), the
  **2×2 step-1 test**, the make-more-money offer angle, first-line strategies, AI
  personalisation, the follow-up templates, spintax, and how to cut a body down.
- **`anatomy-emails.md`** — Eric's four emails, lever by lever, with a house-rules version
  of each.
- **`trigger-proof-framework.md`** — template 4 (trigger and proof), part by part, with the fallbacks.

## Input sources

- **The offer** (required) — from `/cold-offer`: `offer.md` in the working folder, or
  pasted in. The offer, lead pillar, first yes, proof, research trigger, banned words, and
  the skeleton inputs.
- **Background on the business** — whatever you have on who it sells to, what buying looks
  like, its banned words and claims (ICP notes, a what-we-do doc, sales material).
- **Website URL** — homepage, features, pricing, case studies, about, for first-line
  material and AI variables.
- **The segment** — the list you'll send to; its signal lane and size band decide the
  literal lines.
- **Existing campaign performance** — your sending tool's campaign stats, on a relaunch.

**No offer = stop and run /cold-offer.** This holds for a quick draft in chat as much as
for a full sequence. If the operator asks for copy without one, write back which of the
six offer inputs are missing (the signal and its lane · the money line · the mechanism ·
the first yes · the proof · the terms copy may claim) and that `/cold-offer` produces
them. Writing around a missing input is how invented claims get into copy.

## The four steps

Confirm each with the operator before the next.

1. **Direction** — segment, lead pillar, the signal lane and what every lead carries, and
   what past campaigns for this client show worked or failed.
2. **Angles** — a menu of framework × signal × lead pillar. Pick two.
3. **Body structure** — for each body: the lever plan (which line pulls which lever) and
   the variable plan: one row per variable the body uses, with what it adds, where it
   comes from and its cost a lead, how many of 10 sample companies had it, what a wrong
   value would do, and the line as it reads on the fallback (the five questions in
   "Picking variables"). Two bodies with the same lever plan are one body written twice.
4. **Final copy** — both step-1 variants, two follow-ups, the variables table, the
   five-pillar gate and the QA checklist.

---

# The copy framework

## Assembled, not written

Copy is **assembled from segment data**, not written per lead by a model. The model fills
a few small slots; everything else is a lookup, a rule or literal text. That is what makes
5,000 emails auditable.

## Literal body, variable facts

The campaign is already one segment, so everything that varies by segment is **literal
text** in the Instantly body, and only per-lead facts are variables. That keeps the copy
readable in Instantly, reviewable before launch and testable natively.

**Never put the whole email in `{{personalization}}`.** Nobody can read a campaign whose
body is one variable, you can't spot-check it before launch, you can't show a client what
is going out, and every A/B variant becomes byte-identical. This has happened on a live
campaign, not just in theory.

### The six variables — and only six

```
{{firstName}}  {{companyName}}                      Instantly core
{{city}}  {{sector}}  {{jobTitle}}  {{roleReason}}  custom
```

Add a seventh only when a number must match the individual company (a savings range, a
headcount, a site count), when the first line carries a per-lead signal (a review, a
ranking, a count), or when the company-context test in `craft.md` passes. Prefer a
variable over a per-campaign constant for anything a prospect could challenge. The limit
is one per-lead **signal**, not one variable: a signal needing two facts from the same
lookup may carry both.

### Picking variables: be smart about it

The per-template lists in `frameworks.md` are starting points, not a checklist. A
variable goes into the copy only if it passes these five questions, in order:

1. **Does it change how this email reads to this person?** Strong: something true about
   them they'd recognise at a glance (their town, their product, a count of something of
   theirs). Weak: one category word swapped for another ("manufacturers" for
   "engineering firms"). One strong variable beats three weak ones.
2. **Can we find it for most of the list?** Look in this order, cheapest and most
   reliable first:
   - fields your lead list already holds (name, company, title, town, industry, size): free
   - a formula built from them: free
   - the company's signals: free
   - AI reading the company's own description or site text: a fraction of a cent a lead
   - web research: several times that (rough figures; they vary by provider)

   Try it on 10 companies before writing it in. Under about 7 in 10 found: write the
   line around something we do have.
3. **What happens when it's wrong?** A label slightly off is harmless. A wrong fact
   kills the reply: one campaign told a Norwich manufacturer it was "based in Coventry",
   and another sent 871 leads the same borrowed street address. Facts come only from that
   company's own data, never borrowed, and you read them on the 10-company sample.
4. **Does the sentence still read well on the fallback?** Read the line with the generic
   value in. One campaign sent 18 emails reading "the 10  jobs" when one was blank. If
   the fallback reads badly, rewrite the sentence, or make the variable core so the lead
   waits (`frameworks.md`).
5. **Is it worth its cost?** A small per-lead cost adds up across a 5,000-lead campaign.
   That's worth it for the line that carries the finding, not for a PS detail.

**Rules of thumb:**
- **One per-lead fact and up to two labels per email.** Every extra variable is another
  way to break.
- **Put the strongest one where it's read:** the subject or the first line.
- **Prefer the buyer's units** (a count, their product, their town) to category words.
- **Literal beats variable** when it's the same for the whole segment. The case study for
  one segment is literal text, not a variable.
- **Name it for what it is** (`{{productType}}`, `{{basedAt}}`), and mark the column that
  fills it `fact` (true of this company only) or `label` (a category word), so whoever fills
  new leads knows whether a near-match wording is allowed.

When you render the copy per lead, resolve them this way: `{{sector}}` from the declared
LinkedIn label (never model inference), `{{city}}` from the company not the person, a cleaned `{{companyName}}`,
`{{jobTitle}}` at two words at most.

`{{roleReason}}` answers *why would someone in this job care about this problem* — not
"you're senior so it's your call". From a commercial solar campaign:

```
Owner / MD    because the roof and the bill both end up on your desk.
Finance       because energy is one of the few fixed costs on the P&L you can move.
Operations    because it touches the site before it takes anything else.
```

It must read naturally under **both** ROTATE arms, or it confounds the test.

## The template shape

```
{{firstName}},

<optional: context they'll recognise as true about them>

<the work we've ALREADY DONE on something of theirs, with a number>

<what makes it credible or useful, OR a risk reversal>

<permission to send the thing — never a call>

PS <the out, a risk reversal or the offer said another way>

<sender full name>
<company>

Reply "stop" if this isn't relevant and we won't email again.
```

**The engine is that nothing is sold.** The work done is the introduction and the ask is
permission to give it to them. It's the first thing lost when adapting a template: resist
adding who we are, what we sell, or a meeting.

| Line | Source | Varies by |
|---|---|---|
| Context | `{{companyName}}` `{{sector}}` `{{city}}` + the offer's research trigger | per lead |
| Work done | the offer's front-end line for this segment + the per-lead finding | literal per campaign + per-lead fact |
| Credibility / risk reversal | the offer's proof or agreed terms | **literal per client** |
| Ask | the offer's first yes | **literal per client** |

Context + the finding = **research trigger**. The finding in their units = **economic
outcome**. Work already done + the ask = **mechanism + first yes**. The credibility line =
**relevant proof**; a risk reversal there is the economic de-risk. Lead with whichever
pillar the offer says is strongest.

## The body spec: one line per pillar, capped

| Line | Pillar | Cap |
|---|---|---|
| 1. the signal | Research trigger | 20 words |
| 2. what you do, and what it's worth to them | Novel mechanism + economic outcome | 25 words |
| 3. the proof | Relevant proof | 20 words |
| 4. the ask | First yes | 25 words |
| PS | the out, a risk reversal, or the offer said another way | 30 words |
| sign-off | sender full name, then company, one per line (below) | fixed |
| stop line | the opt-out, word for word (below) | fixed |

Lines 1–4 stay inside the 50–90 word body count; the PS, sign-off and stop line are counted separately.

### The PS is not optional

**Every step-1 body, every variant, carries a PS.** One short sentence in one of three
shapes:

- **The out.** Cold readers answer fast and dismiss the example, so the PS covers the case
  where the signal is wrong for this lead: a second instance of it, or the alternative you
  could work on instead.
- **A risk reversal.** Take the cost of saying yes away: "No call needed, I'll just send
  it." "If it's no use, bin it." Only reverse a risk the client actually takes on (the offer's
  terms); never invent a guarantee.
- **The offer said another way.** The same offer, shorter and plainer, for the skimmer.

A PS that repeats the CTA word for word, adds a discount or says "just following up"
doesn't count.

### The sign-off

Under the PS: the sender's full name, then the company, one per line. When several
senders share a campaign, Instantly's `{{sendingAccountName}}` fills the name. No title, no
website, no domain, no phone number, no footer.

```
{{sendingAccountName}}
<company>
```

### The stop line is not optional either

The last line of every step-1 variant, on its own line under the sign-off. A plain line at
the bottom, never a second postscript: nothing in front of it, nothing after it.

```
Reply "stop" if this isn't relevant and we won't email again.
```

Word for word, no spintax on it. It asks for a reply with the word stop, never "ignore
this" or "no reply means no" (`/spam-word-checker` blocks silence-based opt-outs). The same
line in both A and B, so the test still differs on the offer alone. It isn't counted in the
word count or reading level. Follow-ups don't need one.

### Fifth-grade reading level

- One idea per sentence. Average 12 words, hard cap 18.
- Everyday words. If a shorter word exists, use it.
- Active voice, no abstract nouns doing a verb's job (utilisation, optimisation, solutions).
- No clause stacking. Two commas and an "and" in one sentence means split it.
- **Exception: the prospect's own nouns stay**, however long. DMARC, EPC, AS9100, rateable
  value, IATF. Their words are specificity; ours are jargon.

Measure it on the body with its variables filled in. Print the word count, the
Flesch-Kincaid grade of the filled-in version, and the per-line counts against the caps
next to each body.

## Templates: pick by the data every lead carries

The four templates live in **`references/frameworks.md`**: when to
use each, its shape, and the old ten as worked examples under them. Read it before drafting.
**Follow the shape, never copy the wording**; two clients on the same template should read
like two different emails.

| Template | Data it needs |
|---|---|
| **1 Finding** | a per-lead check every lead carries (site, domain, rankings, filed accounts, process) |
| **2 Ready-made** | nothing per lead: the dependable fallback. Recruitment agencies start from the house email under it, kept close to word for word |
| **3 Outcome question** | nothing per lead (a trigger sharpens it) + one real case study. Its ask is the outcome ("would that be useful?"), not permission to send |
| **4 Trigger and proof** | a dated trigger + one named peer result + agreed pay-on-result terms |

**Each template's variables** (core and supporting, and the column that finds each)
are listed in `frameworks.md`, "The variables each template needs". Set them up before
launch so every lead you add to the list later gets them too.

**The eligibility rule: no per-lead data, no template.** The signal lane in the offer says
what every lead carries; count it on the actual list before you write. Don't write a
signal-led body on a signal the list doesn't hold.

**Month 1 runs two arms, picked by rule** (`frameworks.md`, Picking): arm A is the Outcome
question when there's a real case study, else Ready-made; arm B is Finding when every lead
carries a per-lead check, else Trigger and proof when the trigger, peer result and terms
are all there, else Ready-made. After Month 1 the winner is tested against the next
eligible template.

## The five-pillar gate, before the operator sees any copy

Score every body against `/cold-offer`'s five pillars and show the table with it:

| Pillar | Line that carries it | Pass / partial / fail | Why |
|---|---|---|---|

- **A mechanism fail or a first-yes fail does not ship.** Say what's missing and go back to
  the offer, or to `/cold-offer`. A familiar problem with a familiar solution is not copy that
  needs polishing; it's an offer that isn't ready.
- **Research fail** (no per-lead fact every lead carries): only templates 2 (Ready-made) and
  3 (Outcome question) are eligible.
- **Economic fail:** there's no money line. Copy can't fix that.
- **Proof fail** is allowed only when the offer says no proof exists. Show it as a gap. Never
  write one.
- **Three passes is the floor** for anything shown to the operator, and say so when a body
  ships on exactly three.

Score before you show it, not after the operator asks.

---

# The rules

1. **No greeting.** The first name stands alone. Never Hi, Hey or Hello.
2. **No em dashes.** Use full stops or commas.
3. **No qualifying questions.** Never ask something they can answer with a disqualifying
   "no". "Do you own the building?" hands them an exit on a disqualifier that often isn't
   real. Write around the missing fact with a phrase that's true either way: "operates out
   of the site in Manchester".
4. **Never invent** proof, customers, numbers, guarantees or terms. If it's missing, the
   line or the arm goes.
5. **The client's banned words and claims override everything in this file.**
6. **Personalisation is a fact you hold, not an adjective.** A real count from a free
   search beats any amount of warm language.
7. **Never put a price in a cold email.** No fee, rate, retainer, per-meeting or
   per-placement figure, no range, no "from £X", not even one that is published or sits in
   the client material. Answer "what is this costing me?" with risk and effort — nothing to
   prepare, nothing to sign, how long the call takes — never with money. If the copy needs
   the cost question answered in words, the answer is that it depends on their setup and
   the call is where it is settled.
8. **No links of any kind** in any step: no booking link, no website, no tracking link,
   not even a bare domain in the sign-off. The ask is a reply ("Can I send it?"); the
   booking link goes in the reply once they say yes. A campaign with a link, a price, or a
   step-1 variant that doesn't end PS, sign-off, stop line is not ready to load.
9. **Instantly variable names:** `{{companyName}}` and `{{firstName}}`. Never
   `{{company}}`, `{{company_name}}` or `{{first_name}}` — they won't render.
10. **Personalised subject lines are lowercase.** "question for {{firstName}}", not
    "Question for {{firstName}}". Never "Curious" as a subject.
11. **Every email stands alone.** No weak follow-up openers: "Following up on my last
    note", "One more thought", "{{firstName}}, quick one", "Just checking in", or any
    reference to previous emails. This governs the opener and reading cold; a threaded
    email 2 may add a pillar mid-body.
12. **Preview text:** put the most compelling phrase early so it shows in the preview.
13. **Light spintax on every body** (below). Never in the subject or the stop line.
14. **No P.P.S.** One PS, then the sign-off, then the stop line.
15. **Run `/spam-word-checker` last.** It hard-blocks phishing-style, scam and deceptive
    wording only. Common business words (new, sales, finance, access) are fine in plain
    use; job titles, company names and industries are always exempt.

## Spintax

Every body carries light spintax, Instantly's `{{RANDOM | option a | option b}}`, so the
sends don't all read byte-identical:

- **Step 1:** spin 3 to 5 short spots: the opener, the built line (the work-done line), the
  ask, the PS wording. 2 or 3 options each, same meaning, same length.
- **Follow-ups:** spin every sentence.
- **Never spin** the subject, the stop line, numbers, names, claims or proof. Spin the words
  around a fact, never the fact.
- **No variables inside an option** (`{{RANDOM | Can I send | Want me to send}} it to
  {{companyName}}?`, not a variable inside the braces), and no nesting.

The full rules are in `craft.md`, "Spintax".

## Banned phrases

**Generic openers:** "I hope this email finds you well" · "I wanted to reach out" ·
"I hope you're doing well" · "Just wanted to touch base"

**Weak value props:** "We help companies…" (unless immediately followed by case study
proof) · "Our solution…" · "I wanted to show you…"

**High-pressure CTAs:** "Would love to schedule…" · "Let's hop on a call" · "Can I get 15
minutes on your calendar?"

---

# Output

Both step-1 variants (A and B), then email 2 (day 3–4, threaded, no subject), then email 3
(day 7–8, new thread), then the variables table, then the gate and the checklist.
Follow-up shapes are in `craft.md`.

## QA checklist

- [ ] First line has a specific signal
- [ ] Word count 50–90; up to 110 for a per-lead signal or a body carrying a money line
- [ ] Each pillar line inside its cap (20 / 25 / 20 / 25)
- [ ] Flesch-Kincaid grade printed for the filled-in body
- [ ] Every step-1 variant ends PS, then sign-off (full name, company), then the stop line as the last line; no second postscript
- [ ] No greeting, no em dashes, no qualifying questions, no price, no links of any kind (not even a domain)
- [ ] Light spintax in place: 3 to 5 spots on step 1, every sentence on the follow-ups; none in the subject, stop line, numbers, names, claims or proof
- [ ] Nothing invented; client's banned words respected
- [ ] Each body names its template and its levers; lever plan and variable plan both shown, every variable passing the five picking questions
- [ ] Each signal-led body opens on a fact the signal lane says every lead carries
- [ ] Each body names who's watching and the money decision in the buyer's units
- [ ] Five-pillar gate shown, three passes minimum
- [ ] `/spam-word-checker` run last, clean

## Hand over

Hand the copy over as plain text lines. When you render it per lead, read a sample of the
filled-in emails before launch: every variable filled, every fallback reading well. When
you load the campaign into your sending tool, convert it to the tool's body format and
write the step-1 variants and the follow-ups in (Month 1: two variants, A then B).
Say which body is arm A and which is arm B, which template each is on, and each body's
subject, in so many words.
The campaign in your sending tool is the copy of record.

## Related

`/cold-offer` (must run first) · `/spam-word-checker` (must run last) ·
`/lead-magnet-brainstorm` (when the first yes is weak)
