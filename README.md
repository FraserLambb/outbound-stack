# The Outbound Stack

**Claude Code skills for cold email, from finding the list to booking the call.**

34 skills in six stages. Some are ours, written from running cold email for B2B clients
every day. The rest are the best open-source outbound skills we've found, credited and
licensed below. Install the lot, or take the one stage you're stuck on.

```
1 FIND      who fits, and who's ready
2 VERIFY    every email checked before it sends
3 WRITE     the offer first, then the copy
4 SEND      warm inboxes, clean settings, low volume per inbox
5 REPLY     every reply answered in minutes, like a person
6 BOOK      positive replies chased until they book or say no
```

---

## 1. Find

| Skill | What it does | By |
|---|---|---|
| [gtm-strategy](1-find/gtm-strategy) | Finds buyers outside the databases everyone scrapes: competitor followers and reviewers, events, associations, tenders, job ads, ad libraries. Fit checks each source before you spend on it. | Outbase |
| [list-builder](1-find/list-builder) | Builds the largest qualified list for any request, end to end. | GrowthEngineX |
| [perfect-company-list](1-find/perfect-company-list) | A near-complete company list for an ICP, learned from how your real customers describe themselves. | GrowthEngineX |
| [icp-prompt-builder](1-find/icp-prompt-builder) | Turns your ICP into a prompt a model can judge companies against. | GrowthEngineX |
| [list-expander](1-find/list-expander) | Grows a list that's run dry. | GrowthEngineX |
| [google-maps-list-builder](1-find/google-maps-list-builder) | Local businesses from Google Maps by category and place. | GrowthEngineX |
| [competitor-engagers](1-find/competitor-engagers) | People engaging with your competitors' LinkedIn posts. | GrowthEngineX |
| [prospecting](1-find/prospecting) | Who to target first, which signals matter, where buyers show up. | Corey Haines |
| [clay-playbooks](1-find/clay-playbooks) + 6 signal playbooks | One buying signal in, one copy-ready sentence out: [new in role](1-find/playbook-new-in-role), [hiring surge](1-find/playbook-hiring-surge), [job posting language](1-find/playbook-job-posting-language), [fundraising](1-find/playbook-fundraising), [tech on website](1-find/playbook-tech-on-website), [lookalikes](1-find/playbook-lookalikes). | GrowthEngineX |

## 2. Verify

| Skill | What it does | By |
|---|---|---|
| [email-waterfall](2-verify/email-waterfall) | Finds and verifies emails at the lowest cost per good email: free filters first, providers in order, guess and verify, catch-all checks, and only as many as the campaign needs. | Outbase |
| [list-quality-scorecard](2-verify/list-quality-scorecard) | Grades a list before it sends: duplicates, bad titles, catch-all density, ICP fit. | GrowthEngineX |
| [first name cleaning](2-verify/playbook-first-name-cleaning) · [company name cleaning](2-verify/playbook-company-name-cleaning) | Names a person would actually say out loud. | GrowthEngineX |

## 3. Write

| Skill | What it does | By |
|---|---|---|
| [cold-offer](3-write/cold-offer) | Builds the offer before any copy: scores it on five pillars (money outcome, research trigger, new mechanism, first yes, proof) and builds better ones from the parts. | Outbase |
| [campaign-copywriting](3-write/campaign-copywriting) | Writes the sequence from the offer: four templates with worked examples, a lever plan per body, word caps per line, fifth-grade reading level, spintax, follow-ups. | Outbase |
| [spam-word-checker](3-write/spam-word-checker) | Last check on the copy for phishing-style and scam wording. | Outbase, from GrowthEngineX |
| [lead-magnet-brainstorm](3-write/lead-magnet-brainstorm) | Free things you can offer in a cold email that people actually want. | GrowthEngineX |
| [personalization-subagent-pattern](3-write/personalization-subagent-pattern) | Personalises thousands of leads with parallel sub-agents, with a sample approved first. | GrowthEngineX |
| [cold-email](3-write/cold-email) | Openers, frameworks, subject lines, follow-ups, benchmarks. | Corey Haines |

## 4. Send

| Skill | What it does | By |
|---|---|---|
| [campaign-launch-check](4-send/campaign-launch-check) | Renders every lead against every variant, vets names and companies, scans for links and prices, confirms the settings. Nothing launches with a defect. | Outbase |
| [inbox-estate](4-send/inbox-estate) | How many inboxes, 50% spare, two rungs, weekly placement tests, swap instead of nurse. | Outbase |
| [email-deliverability-audit](4-send/email-deliverability-audit) | A full audit of a running programme. | GrowthEngineX |
| [deliverability-incident-response](4-send/deliverability-incident-response) | What to do when you land in spam or bounces spike. | GrowthEngineX |
| [inbox-lifecycle-manager](4-send/inbox-lifecycle-manager) | The weekly keep, cancel, promote and buy loop. | GrowthEngineX |

## 5. Reply

| Skill | What it does | By |
|---|---|---|
| [reply-writer](5-reply/reply-writer) | Replies that read like a founder on their phone: timing, sending what the email promised, where the free offer goes, booking times, what never to promise. | Outbase |
| [positive-reply-scoring](5-reply/positive-reply-scoring) | Sorts replies into positive, neutral, negative, out of office and the rest. | GrowthEngineX |

## 6. Book

| Skill | What it does | By |
|---|---|---|
| [follow-up-ladder](6-book/follow-up-ladder) | Days 1, 2, 3, 5 and 7, speed to lead, call-first rules for setters, and cutoffs so nobody is chased forever. | Outbase |
| [sales-enablement](6-book/sales-enablement) | Call scripts, objection handling, one-pagers. | Corey Haines |

---

## Install

You need [Claude Code](https://claude.com/claude-code). Skills live in `~/.claude/skills/`,
one folder per skill.

All of them:

```bash
git clone https://github.com/FraserLambb/outbound-stack.git
for d in outbound-stack/[1-6]-*/*/; do cp -R "$d" ~/.claude/skills/; done
```

One stage (here, Write):

```bash
cp -R outbound-stack/3-write/*/ ~/.claude/skills/
```

Then start Claude Code and ask for what you want ("build the offer for this segment",
"check this campaign before launch"), or call a skill by name: `/cold-offer`.

## The order we run it in

1. `/gtm-strategy` and a list builder to find the people.
2. `/email-waterfall` to get emails you can send to.
3. `/cold-offer`, then `/campaign-copywriting`, then `/spam-word-checker`.
4. `/campaign-launch-check`, with `/inbox-estate` keeping the senders healthy.
5. `/reply-writer` on every reply.
6. `/follow-up-ladder` until they book or say no.

## Credits and licences

Our skills are MIT licensed (see [LICENSE](LICENSE)). Skills marked GrowthEngineX come from
[growthenginenowoslawski/coldoutboundskills](https://github.com/growthenginenowoslawski/coldoutboundskills)
and skills marked Corey Haines come from
[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), both MIT
licensed and included unchanged. Each one carries its own licence file. See
[CREDITS.md](CREDITS.md).

## Who made this

[Fraser Lamb](https://www.linkedin.com/in/fraser-lamb/), founder of Outbase Pro. We run
cold email for B2B companies and get paid per meeting that shows up, so every skill here
exists because something broke for us first.
