---
name: icp-from-won-deals
description: Build the ICP from the deals you already closed instead of a market label, then prove it by scoring those deals back against it with the outcome hidden. Covers the deal export, point-in-time enrichment, win and loss traits, the five filterable parts, the blind backtest, and scoring a new list. Use for "build our ICP", "who should we target", "define the ICP", "is our ICP right", "backtest the ICP", or before any list is built.
---

# ICP from won deals

"B2B SaaS, 50 to 500 people" is a market, not an ICP. A list built on a market label spends the
budget finding out which tenth of it was the buyer. Your closed-won deals already name that tenth,
and your closed-lost deals mark where the fit breaks.

Most ICP work is an interview: the operator says who they think buys, and the list gets built on
that. This skill does the opposite. It reads the record, writes the ICP as parts a list builder can
filter on, and then tests it against the deals themselves. An ICP that cannot recognise the
customers you already won will not recognise the next one.

Run this before `/icp-prompt-builder`, which turns the result into a prompt a model can judge
companies against.

## Inputs

1. A deal export, or CRM access. Closed-won and closed-lost, 24 months by default, never under 12.
2. Your best 10 customers, ranked by revenue, retention and how easy they were to close. Not by
   logo size. If you cannot rank them, sort by annual value times months retained and pick from the
   top 15 by hand.
3. Planned send volume per month. This sets the floor for how big the ICP has to be.
4. What the product does, in one sentence, so the function that owns the problem can be identified.

Under 30 closed-won deals is a thin sample. Run it anyway, label the output as provisional, and
review at 60 days instead of 90. Add current customers with their start date as the close date if
that gets you over the line.

## 1. Export the deals

Pull every closed-won and closed-lost deal in the window with:

- company name and domain
- value and cycle length in days
- close date and the stage it reached
- the loss reason **as the rep wrote it**, not a tidied category
- the title of the first contact who engaged

Resolve domains in their own pass before anything else. A row with no domain cannot be enriched and
cannot be backtested, so it is a row that silently drops out of every count later.

Keep the raw export untouched beside the working file, and add one `outcome` column.

## 2. Enrich the company as it was, not as it is

This is the step most teams get wrong. Headcount, stack and open roles today are partly a *result*
of being your customer. A company that bought a sales tool two years ago and now runs an outbound
team did not look like that when it signed.

- Use point-in-time data where you have it: headcount at close, the stack at close, what they were
  hiring for that quarter.
- Where you only have today's values, mark the column as current and treat it as weak evidence.
  Technographics and headcount bands are the usual offenders.
- Add the 12 month headcount change and open roles in the function you sell to. These are the
  trigger candidates for step 4.

If a trait is only true after they became a customer, it belongs in a case study, not an ICP.

## 3. Find the patterns

Give the enriched file to a model and ask for three things, with the count on each side of every
claim:

- traits far more common in won than in lost
- traits far more common in lost than in won
- loss reasons that repeat three times or more, in the rep's own words

Then read the best 10 one at a time, not as an aggregate. For each: headcount at signing, who
signed, what the business was doing that quarter, what they had already tried. Where the best 10
disagree with the aggregate, trust the 10. The aggregate includes the customers you do not want
more of.

A trait named by one deal is an anecdote. Three deals across different accounts is a candidate.

## 4. Write the five filterable parts

An ICP that cannot be turned into a filter is an opinion. Write exactly five parts:

| Part | What it has to be |
|---|---|
| Floor | A revenue or headcount minimum, from where the losses cluster |
| Owner | The function that owns the problem, with the titles your won deals actually signed with, per size band |
| Trigger | Something visible this quarter in public data, not a permanent trait |
| Disqualifiers | Written out, each one traceable to a repeated loss reason |
| Size | Enough companies to cover at least four months of planned send volume |

Two tests before this is finished:

- **The one message test.** Draft one 40 word opener for the segment. If it fits every company in
  it, the segment holds. If some companies need a different first sentence, the segment splits and
  each half gets its own five parts.
- **The volume test.** Count the companies. Under four months of planned volume, loosen the floor or
  the trigger. Never the disqualifiers: they are the only part written from evidence of failure.

## 5. Backtest it blind

Score every company in the deal file against the written ICP with the `outcome` column hidden. The
scorer sees the enrichment and the website, nothing else. A scorer that knows the answer proves
nothing, so this only works if the hiding is real.

Read the result like this:

- **95% or more of closed-won pass.** The ICP holds.
- **Below 95%.** Read the won deals that failed. If they share a trait, the ICP is too narrow on
  that trait, so widen it. If they share nothing, they are exceptions and the ICP stands as written.
- **Losses that pass.** Fine if they cluster on one repeated loss reason, which is a sales or
  product problem rather than a targeting one. A loss that passes with a reason nobody else gave is
  noise, so leave it.

Record the pass rates in the output. An ICP with no backtest number next to it is still an opinion.

## 6. Score a new list with it

- Pull the homepage and one product or about page per company. Search results fill the gap where a
  site will not load.
- A cheap model scores each company 0 to 100 against the five parts with one line of reasoning.
  Pass at 60. Anything matching a disqualifier scores 0 whatever else is true.
- Read the drop reasons in bulk before trusting the drops. One reason repeating across hundreds of
  rows usually means the ICP wording is wrong, not that the list is bad.
- Hand-check 50 of the keeps. If you would not send to them, the pass mark is wrong.

This runs before any paid people lookup. Scoring a company from its website costs a fraction of
finding and verifying a contact at it.

## 7. Save it and review it

Write `./icp.md` with the five parts, the titles per size band, the disqualifiers, the backtest
numbers and the date. Every skill downstream reads this file rather than asking again.

Every 90 days, export the deals closed since the last review and run step 5 on those alone. Change
the ICP when the pass rate drops or a new loss reason starts repeating, not because it feels stale.

## Guardrails

- Never write an industry label as the ICP. The five parts are the ICP.
- Never let the scorer see the outcome column during the backtest.
- Never loosen a disqualifier to hit a size number.
- Never carry customer names, deal values or loss reasons into anything a prospect could see. The
  ICP is the pattern, not the roster.
- A trait that is only true after someone became a customer is not a targeting trait.
- Fewer than 30 closed-won deals: say so in `icp.md` and review at 60 days.

## Related

`/icp-prompt-builder` turns this into a scoring prompt · `/perfect-company-list` and `/list-builder`
build from it · `/cold-offer` writes the offer for the owner it names ·
`/list-quality-scorecard` grades a list before it sends · `/icp-onboarding` is the interview version
for when there are no closed deals yet.
