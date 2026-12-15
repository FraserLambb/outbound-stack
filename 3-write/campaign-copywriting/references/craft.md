# Craft reference

Everything that was in SKILL.md and is still useful, but doesn't belong in the main
flow: AI personalisation, the creative-ideas constraint, the follow-up templates,
spintax, and how to cut a body down. The rules in SKILL.md win wherever these disagree.

---

## AI Personalization Decision Framework

Before writing any campaign, ask: **"Can AI-generated company context add value, or is it noise?"**

### When AI Company Context Works

AI personalization works when **the prospect's business context changes how your product helps them**:

1. **Variable use cases** - Your product can be applied in different ways depending on what they do
   - Scrunch: "As you're trying to get {{aiProductType}} in front of {{aiCustomerType}}, AI search visibility matters"
   - Marketing agency: "For {{aiCustomerType}}, we'd focus on {{aiChannelRecommendation}}"

2. **Mission/focus alignment** - Your product frees them up to focus on their actual work
   - "Stop worrying about [your product category] so you can focus on {{aiCompanyMission}}"
   - "While you're busy helping {{aiCustomerType}} with {{aiValueProp}}, we handle [your thing]"

3. **Broad targeting** - Reaching across industries/company types where context varies
   - Facilities manager at a hospital vs. a hotel vs. a school = different messaging

### When AI Company Context Doesn't Work

Skip AI personalization when **the use case is identical regardless of their business**:

1. **Commodity products with fixed use cases** - Vacuums clean floors the same way everywhere
2. **Narrow, homogeneous targeting** - Only reaching hotels? They all use vacuums the same way
3. **The personalization would feel forced** - "As you're vacuuming floors for hotel guests..." adds nothing

### The "So You Can Focus On" Pattern

When AI context works, use this pattern to connect your product to their mission:

```
{{firstName}}, [situation recognition about your product].

[Value prop about your product].

So you can focus on {{aiCompanyMission}} instead of worrying about [your product category].

Worth exploring?
```

**Example (Scrunch for SaaS company):**
```
{{firstName}}, noticed {{companyName}}'s organic traffic is down.

AI referral traffic is growing 40% monthly. We track where you show up across every LLM.

So you can focus on getting {{aiProductType}} in front of {{aiCustomerType}} instead of guessing where buyers are researching.

Worth a look?
```

**Example (IT services for any company):**
```
{{firstName}}, noticed {{companyName}} doesn't have a dedicated IT team.

We handle IT support so growing companies don't need to hire in-house.

So you can focus on {{aiCompanyMission}} instead of troubleshooting tech issues.

Worth a conversation?
```

### AI Variables for Company Context

- `{{aiCompanyMission}}`: What they exist to do (from About page, LinkedIn description)
- `{{aiCustomerType}}`: Who they sell to (from website)
- `{{aiProductType}}`: What they sell (from website)
- `{{aiValueProp}}`: How they describe their value (from website)

### Decision Checklist (Before Adding AI Company Context)

- [ ] Targeting is broad enough that company context varies
- [ ] Your product's value changes based on what they do
- [ ] The AI variable adds genuine relevance, not just filler
- [ ] Removing it would make the email feel generic

**If any of these fail, keep copy static** and lean on situation recognition (new hire, traffic decline, hiring signal, etc.) instead of company context.

---


## Creative Ideas Campaign

When suggesting specific ideas for their business, use the **constraint box** approach.

### The Critical Constraint
Define 3-5 specific features/capabilities you ACTUALLY offer. Only suggest ideas using those features.

**Bad (Unconstrained):**
```
• Build a referral program with gamification
• Create a podcast series
• Launch a TikTok influencer campaign

Problem: You don't do these things.
```

**Good (Constrained):**
```
Input: Our capabilities are:
1. SEO content writing
2. Paid social ads (Meta/LinkedIn)
3. Email nurture sequences

Output:
• SEO content series around [keyword cluster] based on competitor gaps
• Paid social campaign targeting [audience] using [platform feature]
• Email nurture for [segment] addressing [pain]

Result: All credible, all deliverable.
```

### Creative Ideas Format
```
{{firstName}}, I was back on your site today and had some [marketing/creative] ideas for you.

• [Action] using [Feature 1] targeting [specific thing], would help with [benefit]
• [Action] using [Feature 2] targeting [specific thing], would help with [benefit]
• [Action] using [Feature 3] targeting [specific thing], would help with [benefit]

Of course, I wrote this without knowing your current bottlenecks and goals.

If it's interesting, happy to share what's working in {{industry}}.
```

---


# Follow-Up Sequence Framework

## Philosophy

- **Email 1:** They haven't seen it yet → Full campaign
- **Email 2:** They saw it but didn't reply → Same outcome, add a pillar (mechanism or proof)
- **Email 3:** Still no reply → New thread, different angle, maybe drop AI. The final email: a template below, or a redirect or value bomb

**Key insight:** If they didn't reply to Email 1, that angle didn't resonate. Don't repeat it—change the proof, the mechanism or the signal. Keep the outcome.

---

## Email 1 (Day 0)

**Subject:** New subject line (2-4 words OR whole offer)
**Strategy:** Custom signal OR whole offer OR creative ideas

This is your best shot. Use:
- Strongest research signal
- Best case study
- Clearest value prop
- Most compelling CTA

---

## Email 2 (Day 3-4) - Threaded

**Subject:** NONE (threads to Email 1)
**Strategy:** Rotate value prop, use whole-offer if Email 1 didn't. In an angle test one
email 2 follows two different bodies, so it adds a pillar or a first yes that neither body
used, rather than repeating either angle

**CRITICAL:** Never start Email 2 with weak openers like "Following up" or "One more thought." Lead with a punchy first line that stands alone.

### Template 1: Whole Offer (If Email 1 Used Custom Signal)
```
{{firstName}}, [role] leaders at companies like {{companyName}} tend to be focused on [quick win category].

[Problem statement in 1 sentence].

We make [product] that [specific benefit]. Been doing it since [credibility].

Worth a look?
```

### Template 2: Creative Ideas
```
{{firstName}}, I was back on your site today and had some ideas for you.

• [Action] using [Feature 1], would help with [benefit]
• [Action] using [Feature 2], would help with [benefit]
• [Action] using [Feature 3], would help with [benefit]

Of course, I wrote this without knowing your current bottlenecks.

If it's interesting, happy to share what's working in {{industry}}.
```

### Template 3: Stats/Data Hook
```
{{firstName}}, here's what we found about {{companyName}}:

• [Data point 1 about them]
• [Data point 2 about them]
• [Data point 3 about them]

Our system [core capability in one sentence].

On a call, we can [specific deliverable]. Worth exploring?
```

---

## Email 3 (Day 7-8) - New Thread

**Subject:** NEW subject line (start fresh thread)
**Strategy:** Consider dropping ALL AI personalization, go direct

**CRITICAL:** Email 3 must stand completely alone. Lead with situation/pain, not a reference to previous emails.

### Template 1: Direct Problem Question
```
Subject: question for {{firstName}}

{{firstName}}, whoever takes over at a company like {{companyName}} usually inherits [specific problem].

We might be able to help. We've been [doing thing] since [year]. [Key differentiator].

Worth exploring?
```

### Template 2: Whole Offer (Reset)
```
Subject: [Pain point, can be longer]

{{firstName}}, most [role] leaders tell me the same thing. They inherited [problem] that costs more to [fix/maintain] than [replace/solve].

If that sounds familiar, we make [product] built for [outcome]. [Differentiator].

Worth a look?
```

### Template 3: Case Study Deep Dive (real case studies only, never invented)
```
Subject: [Customer type] case study

{{firstName}}, quick story.

[Customer type similar to them] was struggling with [specific problem]. They were [current bad state] and needed to [desired outcome].

We helped them [specific action] and they saw [specific metric] in [timeframe].

Given what {{companyName}} does, figured this might be relevant. Worth a quick chat?
```

---

## Final-Email Alternatives (step 3)

Step 3 is the last email. Instead of a template above, it can be a redirect or a value bomb.

### Path A: Redirect to Another Person
```
{{firstName}}, if cleaning equipment isn't your department, tell me who handles procurement or maintenance at {{companyName}} and I'll reach out to them instead.

Either way, appreciate your time.
```

### Path B: Offer Resources (removed)
A free guide that ends the conversation fails /cold-offer's first-yes direction test. Use
the redirect, or give the resource on a call.

### Path C: Value Bomb (Show Don't Tell)
```
Subject: show and tell

{{firstName}}, last email. I figured you sell to customers like {{customerType1}}, {{customerType2}}, {{customerType3}}.

I went ahead and pulled them off LinkedIn for you using our system. No human wrote this email.

{{Contact_1}}, {{LinkedIn}}, {{Email}}
{{Contact_2}}, {{LinkedIn}}, {{Email}}
{{Contact_3}}, {{LinkedIn}}, {{Email}}

Want to see a video of how I did this automatically?
```

---

## Pillar Progression Example

**Email 1 (economic outcome + signal):** "Noticed {{companyName}} has four SDRs researching prospects by hand." → Focus on the pipeline they aren't building while they research

**Email 2 (adds the mechanism):** "Had some ideas for custom outbound workflows..." → Focus on how that pipeline gets built

**Email 3 (adds proof, the final email):** Send them actual contacts → The value bomb shows it working

## Spintax

Instantly spintax — `{{RANDOM | option a | option b}}` — varies the literal lines across
sends. **Every campaign carries it, at two strengths:**

- **Step 1 variants: LIGHT.** Three to five short spots per body, two or three options
  each: the opener, the built line (the work-done line: spin its wording, never its fact or
  number), the ask's lead-in ("Can I send" / "Want me to send"), the PS wording. In a line
  test (two bodies that differ on one line), the spun blocks outside that line are the same
  word for word in both bodies, so the test stays clean.
- **Steps 2 and 3: HEAVY.** Every sentence spun: the opener, each body sentence, the CTA.
  Two or three options per block, more blocks per sentence where it reads naturally. The
  follow-ups are shared by both arms, so the same spun text goes into every campaign.

Rules for both: every option means the same thing at roughly the same length and reading
level · **never spin** the subject, the stop line, numbers, names, claims or proof (spin
the words around a fact, never the fact) · no variables inside an option: keep them
outside (`{{RANDOM | Want me to send | Can I send}} it to {{companyName}}?`) · no nesting ·
every option must pass /spam-word-checker on its own · read three random renders aloud
before shipping; if any reads badly, cut that option.

---


## How to Make Emails Punchier

### The Cutting Process (3 Passes)

**Pass 1: Delete fluff (cut 20%)**
- Remove all greetings ("I hope this finds you well")
- Remove all "I wanted to" / "I was wondering" phrases
- Remove all hedging ("perhaps", "maybe", "I think")

**Pass 2: Compress sentences (cut 15%)**
- Replace clauses with periods
- "We built a platform that can do X" → "We do X"
- "It seemed like X is focused on Y" → "X is for Y"

**Pass 3: Cut adjectives (cut 10%)**
- Keep only specific data ("4.7x", "Series B", "23%")
- Delete: "great", "amazing", "powerful", "robust"

### Quick Compression Tactics

- **Kill intro phrases:** Just start with the point
- **Use periods, not em dashes:** Break long sentences into short ones
- **Delete "that" and "which":** "We pull everyone engaging..." not "We built a platform that can pull everyone that is engaging..."
- **Active voice always:** "Starter gives platform access" not "Starter is focused on getting people access"
- **Numbers > words:** "3x" not "three times", "30 days" not "thirty days"

### Before & After Example

**Before (94 words):**
```
Hey Sarah, I hope this email finds you well! I wanted to reach out because I noticed on your website that you seem to be selling to sales leaders and marketing executives. I saw that you recently raised a Series B and I had to assume you are probably using outbound tactics since I saw John Smith is a BDR on the team. I was wondering if you're thinking about how your team could be leveraging better data enrichment and GPT-4 to help make their prospecting more efficient?
```

**After (43 words):**
```
Sarah, saw you sell to sales leaders.

Noticed John is a BDR on the team, which usually means prospecting is still manual.

Teams using better data and GPT-4 report saving 10 min per prospect and 3x volume without adding headcount.

Worth a look?
```

**What was cut:**
- "I hope this finds you well" → deleted
- "I wanted to reach out because" → deleted
- "seem to be" → deleted
- "recently raised a Series B and" → deleted (not relevant)
- "I had to assume you are probably" → deleted
- "I was wondering if you're thinking about" → a statement (a question hands them an exit)
- "Most teams save…" → "Teams using it report…" (the estimate belongs to the people who'd make it)
- "to help make their prospecting more efficient" → deleted (implied)

### Second Example (the house skeleton)

**Before (62 words):**
```
Hi Sarah, I hope this email finds you well! I wanted to reach out because I noticed your
company seems to run quite a large site in Leeds, and I was wondering whether you'd ever
thought about putting solar panels on the roof to bring your energy costs down, which I
imagine are pretty high for an operation your size?
```

**After (47 words):**
```
Sarah, noticed Brightline runs a 40,000 sq ft site in Leeds.

Since you're the Operations Director, it touches the site before it touches anything else.

Installers reckon a roof that size could cover a third of the energy spend. I can send
the survey from a similar site, or my team can run yours at no cost.

Can I send it over?
```

Cut: the greeting, the pleasantry, "I wanted to reach out because", "seems to", the
qualifying question ("had you ever thought about…"), and the guess in our own voice —
now a number the installers would stand behind.

---


---

## The anatomy of a great cold email: six questions, ten levers

Paraphrased from Eric Nowoslawski, "Anatomy of Great Cold Email Writing" (Cold Outbound
Clips, 12 Aug 2026, https://youtu.be/oBoYmrI4Nhk). A reader skims every cold email against
six unspoken questions, and each one the email leaves open is a reason to stop reading.

| The reader asks | The lever that answers it |
|---|---|
| Why me, and why now? | Signal |
| Has this worked for someone like me? | Social proof |
| Did they actually look? | Specificity as proof |
| What is this costing me? | Pain, in money |
| What do I risk by saying yes? | Risk reversal |
| Is the next step worth it on its own? | A CTA worth taking + effort asymmetry |

The slide (Part two, "The six questions") words them from the writer's side: why them, why
now · what relevant social proof can I show · why believe you looked · what does this cost
them · what's their risk in saying yes · is the CTA worth taking alone. Its point: every
reader runs this checklist fast and without noticing, and each unanswered question hands
them an exit.

The ten levers, as the slide's lever library defines them:
- **Signal** — a specific, verifiable reason you're emailing today, not last year
- **Segmentation** — the list is filtered so the signal can even exist. It decides who's eligible; it doesn't personalise
- **Specificity as proof** — a detail only someone who actually looked would have
- **Social proof** — a customer like them, or a result you got ("we did this for a company like yours"). None of the four teardowns uses it, and every one would be stronger with it. Relevant only: a name they've never heard of makes their eyes glaze over, and with a strong enough offer Eric leaves it out
- **Pain in money** — the cost named in money, framed as a loss they're already taking
- **Risk reversal** — you carry the risk: they pay on results, or try it free
- **Effort asymmetry** — the work is half-done before they reply; you spent the hour, not them
- **A CTA worth taking** — the next step has value on its own, and saying yes is easy (a one-word reply is ideal)
- **Objection pre-handle** — answer the obvious "but" before they get to think it
- **Reciprocity** — give something real, up front, with no strings

The teardown slides also use two labels inside these: **AI personalisation** (a line that
references their actual post or page, a form of specificity as proof) and **ease of yes**
(one word, the easy half of a CTA worth taking).

The lever library's rule: you won't always pull every one, and most strong emails land
four or five. Use the levers the prospect's data gives you and reach for the rest when you
can; one more lever always beats one fewer. **Tag each step-1 body with its levers.** If
both bodies pull the same levers the same way, one of them is redundant. Each worked email
in `references/anatomy-emails.md` carries the slide's own lever notes, and its closing
section covers clients who can't pull most of them.


## The step-1 test: two subjects x two bodies

**Which test runs when.** Per client, only the big levers are tested: segment and offer in
month 1, the copy framework from month 2. Subject, opener and CTA wording are **never**
tested per client; test them pooled across clients or campaigns and make the winners your
defaults. So each body carries **one** subject, and the four-variant layouts below are kept
for the pooled tests.

- **Month 1 mode — a client's first test month.** Two step-1 variants, the two arms
  `frameworks.md` picks by rule: arm A the Outcome question (or
  Ready-made), arm B Finding (or Trigger and proof, or Ready-made). The offer and the
  template are one choice, so the arms are the test. One subject per body. Follow-ups
  identical. Same arms in every Month 1 segment, each body written for that segment's buyer.
- **Month 2 (an arm won):** the winning arm against the next eligible template, with one
  subject per body.

Every campaign outside Month 1 ships four step-1 variants — two experiments from one send. The bodies can
differ in two ways:

- **Angle test — the default for a new campaign or segment.** The two bodies are built on
  different frameworks from the variant menu. The result belongs to the whole email: you
  learn which approach wins, which is the question worth answering first. **Subjects belong
  to their body** (A1/A2 on body A, B1/B2 on body B): two different emails can't share a
  subject without one of them mismatching its own opening line.
- **Line test — once an angle has won.** The bodies differ on exactly one line: ROTATE. Body
  A carries the risk reversal, body B the case study. Context, problem, role bridge,
  DIY/DFY and CTA are byte-identical. The moment two lines differ you're testing bundle
  against bundle and you won't know which half won. Here the subjects cross both bodies,
  because the opening line is the same.
- **The risk-reversal arm must be something the client has agreed and allows.** A client
  that bans "guarantee" may still have something real to stand behind (cover included in
  the service, a free first step): use that as the risk reversal, or test offer against
  case study instead.
- **The case-study arm needs a real case study for this lane.** No lane match: make the
  arm a real result rather than a named client ("the last three we did booked X in a
  month"). No real result either: drop the arm and test offer against risk reversal.
  Never invent one.
- Set the variants up as A/B variants in your sending tool, and give each enough sends to
  read a winner before you call it.

## A client-specific value claim

The numbers never transfer; the rules do.

- **Frame it as a claim about a class, not about them.** "We normally save manufacturers
  your size £X to £Y" is defensible. "You will save £N" (one exact figure) is not.
- Derive from a **measured** input where one exists. A modelled input needs a range wide
  enough to hold the uncertainty.
- **Put the number in the mouth of whoever would professionally produce it** — "installers
  reckon", "the proposal has it". It stops being your claim to defend.
- Never quote a point estimate you can't show the working for.


## The Offer Angle: Every Email Is a Make-More-Money Email

Replaces the upstream "3 Offers" rotation. Every B2B offer helps people make money, save
money, save time, or reduce risk, but they are not equal on cold traffic (/cold-offer's
pillars), so /cold-offer frames every offer as make money:

1. **Make money** is the reason to care in every email, whichever pillar leads. Use the
   offer's money line: the revenue route and its chain (the finding → who's watching → the
   deal it wins or costs them)
2. **Save money / save time** rides beside the money line as a second reason, only where
   the offer carries it (~90% of a cost the buyer actually feels, backed by the client's
   docs). Make money + save time is a good pair
3. **Reduce risk** never leads, and losses avoided (downtime, a premium) are supporting
   lines. If the offer says "no revenue route — loss-framed", write the loss line as given

**Make the money concrete: name who's watching.** A finding on its own (a gap, a missing
record, a complaint) reads as risk. Name who checks it (the buyer's own customers, a tender
panel, procurement) and the money decision they make (the next contract, order or
renewal), in the buyer's units, in the same sentence as the finding where you can. Use a
per-lead variable for who's watching when the data carries one (an accreditation → the
customer sector it serves), and fall back to "your customers" when it doesn't. A body that
states the finding but not the contract behind it is not a make-money email. The worked
pattern is a finding on their own asset followed by who checks it (the broken infrastructure example under template 1 in
`frameworks.md`, with the buyer's customer as the one checking).

Use the offer's lead and money line as they stand; don't re-derive them. **Follow-ups add pillars; they don't swap the offer.** If email 1 didn't
land, change the proof, the mechanism or the signal, not the reason to care.

---


### Three First Line Strategies

**Strategy 1: Problem Sniffing**
Use publicly available data to show you've done research and found a potential problem.
- Best when: You have strong audit data, reviews, rankings, or observable gaps
- Example: "I asked ChatGPT [keyword] and you ranked 15th behind [competitors]..."
- Example: "I saw the review from Mary mentioning [specific issue]..."

**Strategy 2: Billboard (Whole Offer)**
Put the entire value proposition in the subject + first line. Self-selecting—they either need it or don't.
- Best when: Data is limited but offer is compelling and clear
- Example: Subject "Tax bill" → "We check whether your accountant claimed everything you're owed, and you only pay if we find something."
- Example: Subject "Growth" → "We help customers reach their entire TAM every two months."

**Strategy 3: AI Generic**
Use AI-generated variables from their website/LinkedIn to show personalization without deep research.
- Best when: Broad campaign, need scale, can derive info from company description
- Example: "Saw {{companyName}} helps {{aiCustomerType}} with {{aiServiceDescription}}." (state it, never ask them to confirm it)
- Example: "I had a question about the {{pricingTier1}} vs {{pricingTier2}} plan..."

## Subject Line Strategy

### Approach A: 2-4 Words (Intrigue)
Best when using custom research signals.
- "question for {{firstName}}" (lowercase q)
- "{{companyName}} equipment"
- "Saw your post"
- "Competitor insights"

**Banned subject lines:**
- ❌ "Curious" - too generic
- ❌ "Quick question" - overused

**Test:** Can a colleague or potential customer send this? If yes, good.

### Approach B: Whole Offer in Subject + Preview
Best when data is limited or offer is self-selecting.
- Subject: "Ever chase renters to pay on time?"
- Preview: "We built a platform that rewards renters for paying on time..."

### Approach C: Problem Indicator
Best for problem sniffing campaigns.
- "Looked you up on ChatGPT"
- "Review from Karen"
- "Starter vs. Professional"

---

## Opener Patterns ("Poke the Bear")

Poke the bear with an **observation or an open question**, never a yes/no question they can
answer with a disqualifying "no". Open questions ("how are you handling…") invite a reply;
yes/no questions ("do you already have…") hand them the exit.

### Classic
- How are you currently handling {{process}}?
- {{process}} tends to live in a spreadsheet until the day it breaks.

### Status Pressure / FOMO
- {{competitor}} moved {{process}} off manual work this year.
- You can hit {{outcome}} without adding headcount now.

### Soft Humility
- I may be wrong, but it looks like {{area}} is still handled in-house.
- Totally possible you've solved this already. How do you handle {{process}} today?

### Efficiency / Leverage
- How are you doing {{task}} without adding headcount?
- What's your process for {{task}} without manual work?

### Binary (restated)
Binary questions ("is your process where you want it?") are exits, so state the fork
instead:
- {{area}} either scales with you or becomes the bottleneck around the next hire.

### Redirect (Fallback)
- Let me know if {{employee1}} or {{employee2}} would be better to speak to about {{topic}}

---

## CTA Patterns

### Category 1: Light Yes (Earn Reply)
- "Worth exploring?"
- "Worth a look?"
- "Can I send it over?" (permission to give: the skeleton's default)

Upstream confirmation CTAs ("is this still the case?", "are you already doing X?") are
removed: they invite the "no" that ends the thread.

### Category 2: Value-Exchange (Why Meet)
- "...so I can understand the situation and plead your case to Google"
- "...to walk you through 3 custom ideas specific to {{companyName}}"
- "...so I can show you the engagers of your competitor's last 10 posts"

### Category 3: Resource Offer (Low Commitment)
- "Could I send you access to try it out?"
- "Would it be useful if I sent those over?"
- "Want to see a video of how this works?"

**The Test:** Can they reply in 5 words or less? If no, simplify.

---

## Scoring Rubric (0-100)

Run this AFTER the /cold-offer gate, never instead of it. The gate decides whether the offer
is worth writing; this scores the craft. The weights are a rule of thumb, not measured.

| Dimension | Weight | What's Measured |
|-----------|--------|----------------|
| Situation Recognition | 25 pts | Specific data about them? |
| Value Clarity | 25 pts | Clear offer + proof? |
| Personalization Quality | 20 pts | Custom signal OR AI insight? |
| CTA Effort | 15 pts | 5 words or less to reply? |
| Punchiness | 10 pts | 50-90 words? No fluff? |
| Subject Line | 5 pts | 2-4 words OR whole offer? |

**85+ = Ship it**
**70-84 = One more pass**
**<70 = Start over**

A body with no per-lead fact (templates 2 and 3) caps near 70 by
construction (45 of the points are situation recognition and personalisation, which it
carries none of by design). Don't "start over" for that; the test decides, not the rubric.
