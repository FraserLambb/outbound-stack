---
name: campaign-launch-check
description: The last check before a cold email campaign goes live. Renders every lead against every variant to catch broken variables and spintax, vets names, cities and company names, scans for links and prices, and confirms the sending settings. Use for "check this campaign before launch", "is this ready to send", "QA the campaign", or after anyone (person or AI agent) builds a campaign you didn't build yourself.
---

# Campaign launch check

A campaign can look ready, with variables declared, leads attached and settings sane,
while most of it would send a broken first line. We once found a city variable declared
but empty on 2,067 of 3,231 leads, under copy that opened "operates out of {{city}}". This
check exists so that never sends.

Run all of it. Report defects with counts and examples, fix them, then run it again.

## 1. Render every lead against every variant

Not a sample. Every lead, every step-1 variant and every follow-up, choosing spintax
options at random. Tens of thousands of renders take seconds. Count:

- a variable that is missing or empty
- an unexpanded `{{RANDOM` or `{{` of any kind
- a gap where a value should be: "out of .", "at ,", double spaces
- a space before punctuation, or doubled punctuation
- an option that doesn't read on with the sentence around it

## 2. Read the rendered copy as a person

Read ten random renders from top to bottom. A diff never shows a dangling reference ("Shall
I work them out?" when the spintax branch above never mentioned numbers) or the same phrase
twice in three lines. Reading does.

## 3. Vet the lead fields

- **First names:** SHOUTING, single letters, `Dr`/`Mr` prefixes, a company name in the name
  field, all lowercase (usually scraped noise). Allow internal spaces: "Mary Ann" is a first
  name, and a no-spaces rule will delete real people.
- **Cities:** junk, counties, regions, foreign places, a street in the city field.
- **Company names:** run the cleaner until the output stops changing. A cleaner that strips
  one trailing bracket per pass flips names like "Smith of Bristol (Engineers) Ltd. (Est.
  1918)" back and forth between runs.
- **Company name vs the email domain:** data vendors pair the wrong name with a domain more
  often than you'd think. One lead got an email naming a different company and replied that
  we had sent him someone else's offer. Fetch each domain's homepage name and have a model
  return match, rename or remove. In one campaign that was 107 bad leads out of 1,217.

## 4. Scan every step for things that must not be there

- **Links:** no `http`, no `www`, no bare domain (`x.com`, `x.co.uk`) anywhere, including
  the sign-off. Sending tools turn a bare domain into a link. Booking and video links go in
  the reply after a yes.
- **Price:** no fee, rate, range or "from £X".
- **Qualifying questions** that hand the reader an easy no.
- **Stop line:** step 1 ends with a reply-to-opt-out line, never a silence-based one.
- **Sign-off** on every step: the sender's name, then the company.
- **Spintax** present on every body, never in the subject, the stop line or a number.

Run `/spam-word-checker` on every body and subject.

## 5. Confirm the sending settings

Set these on every campaign, then read them back. A duplicated campaign copies whatever the
source had, so check after duplicating too.

| Setting | Value | Why |
|---|---|---|
| Open tracking | off | the tracking pixel hurts inbox placement |
| Text only | on | HTML hurts placement |
| First email text only | on | same |
| Stop for company on reply | off | a reply from one person shouldn't stop their colleagues' emails when you send to more than one person per company |
| Prioritise new leads | on | new leads go out before follow-ups pile up |
| Daily limit per inbox | your inbox rung (see `/inbox-estate`) | |
| Sending window | the leads' working hours, weekdays | |

## 6. Report

```
Leads: 3,231   Variants: 2   Follow-ups: 2   Renders: 25,848
Defects: 0 missing variables · 0 unexpanded spintax · 3 bad first names (fixed) ·
         107 company/domain mismatches (removed) · 0 links · 0 prices
Settings read back: open tracking off · text only on · first email text only on ·
                    stop for company off · prioritise new leads on
Verdict: ready
```

Nothing launches with an open defect. If you didn't build the campaign, never write
"no link appears in any email" without having run the scan.

## Related

`/campaign-copywriting` and `/spam-word-checker` before this · `/email-waterfall` for the
list · `/inbox-estate` for the senders.
