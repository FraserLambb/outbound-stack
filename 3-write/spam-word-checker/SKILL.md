---
name: spam-word-checker
description: Final deliverability safety check for cold email copy, run after /campaign-copywriting. Hard-blocks phishing-style and security-warning language, scam and pressure phrases, prohibited categories, formatting bans and silence-based unsubscribe promises; promotional words get a warning; common business words are allowed, and job titles, company names, industries and facts about the prospect are always exempt. Use for "check this for spam", "spam word check", "deliverability review", "is this safe to send", "scan for spam triggers", or as the last step before copy is loaded into your sending tool.
---

# Spam Word Checker

Adapted from GrowthEngineX's spam-word-checker (MIT).

> **Relaxed version.** Upstream banned 250+ terms outright and ran as an always-on author of
> every line. This version runs **last**, as a safety check: /cold-offer and
> /campaign-copywriting write the copy. Every upstream term is still listed, sorted into a
> tier.

Final deliverability check for cold copy. It flags; it doesn't write the copy.

---

## How Strict: Three Tiers

| Tier | What | Action |
|---|---|---|
| **Hard block** | Phishing-style and security-warning language · scam, pressure and coupon phrases · prohibited categories · formatting bans · silence-based unsubscribe promises | Must be rewritten before sending |
| **Warn** | Promotional words that are fine in plain business language | Rewrite only if the line reads like an ad |
| **Allowed** | Common business words · anything inside a job title, company name, industry or fact about the prospect | Never flagged |

**Precedence:** /cold-offer and /campaign-copywriting decide the copy. This skill only
overrides them on hard-block items.

---

## When These Rules Apply

- The final check on subject lines, openers, second lines, follow-ups and CTAs, after /campaign-copywriting
- When the user asks for a spam or deliverability review of any cold copy
- If a real deliverability test (placement test, spam-folder result) flags a specific word or phrase, add it to the hard-block list with the date and the evidence
- When in doubt, choose the lower-hype rewrite

---

## Common Words (Allowed)

Upstream banned these outright. That made ordinary B2B copy impossible ("Finance Director",
"a new site in Leeds", "increase sales") and contradicted /cold-offer's make-money pillar.
**They are allowed in normal business use.** Flag one only when it is doing promotional work
("new!", "cash bonus", "extra income") or when three or more stack up in one short email.
**Never flag them inside a job title, company name, industry or fact about the prospect.**

`get`, `bank`, `credit`, `access`, `open`, `compare`, `problem`, `now`, `billing`, `deal`, `finance`, `financial`, `claims`, `insurance`, `mortgage`, `soon`, `new`, `performance`, `freedom`, `home`, `sales`, `medical`, `urgent`, `life`, `marketing`, `investment`, `diagnostics`, `friend`, `cash`, `invoice`, `extra`, `purchase`

---

## Weak Follow-Up Phrases (Rewrite, Don't Block)

Not spam triggers: filler that makes a follow-up sound low-status. Rewrite into a direct line.

`off chance`, `one time`, `all good`, `following up here`, `last note from me here`, `great fit`, `bumping this once`, `just following up once`, `circle back`, `one more quick follow-up`, `keep this open`, `compare notes`, `compare notes live`, `appreciate the reply`

---

## Promotional / Pressure Wording

### Hard block — scam, pressure and coupon patterns
`$$$`, `50% off`, `100% guaranteed`, `100% free`, `100% off`, `100% satisfied`, `access now`, `act fast`, `act immediately`, `act now`, `action required`, `affordable deal`, `amazing deal`, `amazing offer`, `apply now`, `avoid bankruptcy`, `bargain`, `best bargain`, `best deal`, `best offer`, `best price`, `best rates`, `big profit`, `buy now`, `buy today`, `call now`, `can't live without`, `cash bonus`, `cash out`, `claim now`, `claim your discount`, `click below`, `click here`, `click this link`, `contact us immediately`, `deal ending soon`, `don't delete`, `double your money`, `double your wealth`, `drastically reduced`, `earn cash`, `earn extra income`, `earn money`, `easy income`, `exclusive deal`, `expires today`, `extra cash`, `extra income`, `fantastic offer`, `fast cash`, `final call`, `free gift`, `free money`, `get it now`, `get out of debt`, `get started now`, `giveaway`, `guaranteed deposit`, `guaranteed results`, `hurry up`, `important information`, `incredible deal`, `instant earnings`, `instant income`, `instant savings`, `investment advice`, `join millions`, `limited time`, `lowest price`, `make money`, `million dollars`, `must read`, `no catch`, `no strings attached`, `once in a lifetime`, `only $`, `only available here`, `order now`, `order today`, `please read`, `pure profit`, `save $`, `save big money`, `save up to`, `sign up free`, `special invitation`, `special offer`, `special promotion`, `supplies are limited`, `take action now`, `this won't last`, `time limited`, `top urgent`, `unbeatable offer`, `unbelievable`, `what are you waiting for?`, `while supplies last`, `why pay more?`, `will not believe`, `winner announced`, `you are a winner`, `you will not believe your eyes`

### Warn — fine in plain business language; rewrite only if the line reads like an ad
Allowed when they carry an ordinary business meaning: "installers can quote it", "a free
survey of your roof", "at no cost to you" (the evergreen skeleton in /campaign-copywriting
itself offers free work at no cost), "increase revenue" as a specific outcome. Risk-reversal
terms (`risk-free`, `money-back guarantee`, `full refund`, `satisfaction guaranteed`) only
when the client has actually agreed them, and never where the client's own messaging bans
them (some clients ban "guarantee" outright).

`amazing`, `apply here`, `bonus`, `click`, `discount`, `earn`, `fantastic`, `for free`, `free access`, `free consultation`, `free membership`, `free quote`, `free trial`, `full refund`, `great news`, `immediately`, `increase revenue`, `increase sales`, `money-back guarantee`, `no cost`, `no obligation`, `price protection`, `profits`, `promise`, `quote`, `risk-free`, `satisfaction guaranteed`, `the best`, `thousands`, `today`, `trial`, `unlimited`, `urgent`, `wonderful`

---

## Phishing-Style / Security-Warning Language (Hard Block)

Hard block even for cybersecurity clients: it reads as phishing. A cybersecurity client's "security update" subject line got 0 human replies from 306 sends. Describe the outcome instead.

`access your account`, `account update`, `activate now`, `change password`, `click to verify`, `confirm your details`, `confidential information`, `data breach`, `download now`, `final notice`, `important update`, `immediate action required`, `install now`, `last warning`, `log in now`, `new login detected`, `password reset`, `payment details needed`, `phishing alert`, `security breach`, `security update`, `update account`, `verify identity`, `warning message`

---

## Irrelevant Blacklisted Categories (Hard Block)

`100% natural`, `adult content`, `bet now`, `blackjack`, `casino bonus`, `cure for`, `diet pill`, `doctor recommended`, `fat burner`, `fast weight loss`, `free chips`, `free spins`, `gamble online`, `guaranteed weight loss`, `jackpot`, `lottery winner`, `medical breakthrough`, `miracle cure`, `natural remedy`, `no prescription needed`, `online betting`, `online casino`, `online pharmacy`, `pain relief`, `poker tournament`, `prescription drugs`, `reverse aging`, `risk-free bet`, `safe and effective`, `scientifically proven`, `secret formula`, `slots jackpot`, `spin to win`, `vip offer`, `weight loss`, `winning numbers`, `xxx`

---

## Formatting & Style (Hard Block)

- No em dashes
- No ALL CAPS
- No multiple exclamation marks
- No greeting prefix before first name (no Hi, Hello, Hey)
- No third-person company references (`[Company] offers`, `[Company] helps`)
- No fake urgency, misleading subject lines, excessive links, or promotional formatting

---

## Unsubscribe / Closeout Line Rules (Hard Block)

Never write an unsubscribe line that promises to stop following up based on silence. We DO follow up — that's the whole point of sequences. Silence-based promises are misleading and fail to match actual behavior.

**Banned patterns (silence = we stop):**
- `I will take silence as a no`
- `read no reply as a pass`
- `assume no response means no interest`
- `If I don't hear back, I will leave it there / let this one go / leave you alone`
- `I am happy to stay out of the way` (if implied by context)
- Any construction where the user doing nothing = we stop sending

**Allowed patterns (explicit user action = we stop):**
- `A reply of 'no' / 'not for us' / 'pass' is enough and I'll step out of your inbox` (action-conditional)
- `Just say the word and I'll stop` (asks for action)
- `A one-word reply works fine if you'd rather I stopped` (asks for action)
- `Feel free to ignore this` (permission, no promise)
- `Happy to try back later when timing makes more sense` (defers, doesn't stop)
- `If this isn't the right angle, tell me what is` (invites pivot)
- `If I misjudged the fit, I'd rather know than guess` (asks for clarification)

Rule of thumb: **the user has to do something explicit for the sequence to stop**. Silence keeps the cadence running.

**The stop line asks for a reply.** Every step-1 email ends with a plain opt-out line that
asks the prospect to reply, never one that promises to stop on silence:
`Reply "stop" if this isn't relevant and we won't email again.`
Missing, or written as a silence-based promise: hard block.

---

## Safe Replacement Patterns

| Banned / Risky | Safe Replacement |
|---|---|
| `free consultation` | `open to a short conversation` |
| `special offer` | `what we're seeing in the market` |
| `act now` | `if relevant, happy to send details` |
| `guaranteed results` | `this may be relevant depending on your situation` |
| `click here` | `let me know and I can send it over` |
| `limited time` | `not sure if this is timely for you` |
| `increase revenue` | precise business outcome (e.g. `help support liquidity`) |

---

## Rewriting Logic

- Rewrite hype into plain, observational language
- Replace pressure with permission
- Replace promotional wording with specific business language
- If a line sounds like an ad, coupon, scam, or phishing message → rewrite it
- If a bump sounds filler-heavy or vague → replace with a direct next-step question or clear closeout line
- If a value line uses fuzzy wording (`tight`, `fit`, `access`, `problem`) → rewrite so the operational meaning is explicit
- If a reply acknowledgement sounds low-status → remove it and go straight to the next useful question
- If a sentence sounds AI-polished → simplify until it reads like a person speaking plainly

---

## Company Name Handling

**Company names are exempt.** Never rewrite a prospect's company name to dodge a word; the name
is a fact about them, and a mangled name reads worse than any trigger word. Upstream renamed
names like these, and that is now wrong:

- `Access Brand Communications` → stays `Access Brand Communications`
- `Buckeye Insurance` → stays `Buckeye Insurance`
- `Coming Soon New York` → stays `Coming Soon New York`

(Cleaning legal suffixes and trading-name tails is a list-cleaning job, done before the copy
is rendered; see /playbook-company-name-cleaning. That still applies.)

---

## Final QA Checklist

Before approving any copy:

- [ ] No hard-block wording: phishing-style, scam/pressure phrases, prohibited categories (must fix)
- [ ] Formatting and closeout rules pass, and the stop line asks for a reply (must fix)
- [ ] Warn-tier wording reads as plain business language, not an ad (rewrite if not)
- [ ] No fake urgency
- [ ] Sounds like a credible real person, not a promotion
- [ ] Job titles, company names, industries and prospect facts left untouched

---

## What to do next

**If it passes:** the copy is ready to render per lead and load into your sending tool.

**If a hard block fired:** back to `/campaign-copywriting` to rewrite that line only, then
re-run this check. Warnings are the writer's call.

## Related skills

- `/cold-offer` and `/campaign-copywriting` — write the copy this skill screens
  (/campaign-copywriting is the step before this one)
- `/playbook-company-name-cleaning` — cleans the company names the copy merges in
