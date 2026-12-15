---
name: email-waterfall
description: Find and verify work emails for a lead list at the lowest cost per good email. Runs every free filter first, then providers in order, then pattern guessing checked by a cheap verifier, then a catch-all check, and only for as many leads as the campaign actually needs. Use for "find emails for this list", "verify these emails", "why is my bounce rate high", "what do I do with catch-alls", or before loading any list into a sending tool.
---

# Email waterfall

The expensive mistake in list building is not a bad provider. It is paying to find and
verify emails for people you were never going to send to, or checking emails weeks
before you use them. This skill orders the work so every paid step runs last, on the
fewest rows.

## The order, and why

```
1. Dedupe            free      against itself, your CRM, past campaigns, do-not-contact
2. Title gate        free      drop anyone outside the roles you sell to
3. Company fit       cheap     an LLM or rule check on the company, before any email spend
4. Shortfall         free      how many emails does the campaign still need?
5. Find              paid      providers in order, stop at the first hit
6. Guess + verify    ~free     first@, first.last@ ... each checked by a cheap verifier
7. Verify            paid      a full verifier on whatever is going out this week
8. Catch-all check   paid      only as many catch-alls as you are still short
```

**Never run a paid per-row step in parallel with, or ahead of, a free filter "to save
time".** We once started verification on about 4,000 emails while the company fit check
was still running. A large share of those companies were never going to be kept, so the
credits were wasted. Paid steps go after every free or already-paid filter.

## Step 4: work out the shortfall first

Only find and verify what the next send needs:

```
need      = leads the campaign will send to before the next refill
have      = leads already verified and ready
shortfall = need - have
to_check  = shortfall / your measured pass rate x 1.2
```

A slightly short refill is topped up by the next one. Checking everything waiting in the
pile is waste: a verified email that sits unused for two or three weeks goes stale and has
to be checked again.

## Step 5: find

Run providers in order of cost per found email, and stop at the first hit. Keep the raw
response from each provider; you will want it when you debug a bad batch.

## Step 6: guess, then verify every guess

When every provider misses, guessing is fine as long as every guess is checked and only a
verified answer is kept. With a cheap verifier (fractions of a cent per definite answer,
and nothing charged for catch-all or unknown) guessing costs almost nothing.

- Try patterns in this order: `first@`, `first.last@`, `firstlast@`, `flast@`, `f.last@`,
  `firstl@`.
- Seed the order from colleagues you already know at that domain. A verified pattern at a
  domain is tried first for everyone else there.
- Try the common short form of the first name too (Samuel, sam).
- A catch-all domain stops guessing at once: the verifier can't tell you anything there.
  Remember it for the run.
- Mark guessed emails as guessed. They still go through step 7 like everything else.

## Step 7: verify close to the send

Verify the batch that is going out this week, not the whole list. A verifier's "ok" drifts,
so an "ok" from weeks ago is not proof the mailbox is live today.

## Step 8: catch-alls

Catch-all domains accept every address, so a normal verifier can't judge them. They are
often the biggest pile of good people nobody sends to.

- Unchecked catch-alls stay out of campaigns. They are what pushes a campaign past 5%
  bounce.
- Run a dedicated catch-all verifier on them, but only `shortfall / its measured valid
  rate x 1.2`, after step 7, and only in the segments that are short.
- Use 60% as the valid rate until you have 30 of your own answers, then use yours.
- Only a definite "valid" from the catch-all check goes to ready. "Unknown" is asked again
  next run.

## Reading a bounce problem

Before blaming the list, check the senders.

- A campaign on young inboxes that hits about 5% bounce is usually a reputation problem,
  not a list problem. On one new estate, sending ramped to full volume five days after the
  mailboxes were made. Re-verifying a sample of the bounced addresses found about 90% of
  them were live mailboxes refusing an unknown sender.
- So check mailbox age and whether slow ramp was on first. Re-verifying the whole pool is
  not the fix when the bounces are reputation.
- Many sending tools pause a campaign on their own at around 5% bounce. Bounce counts keep
  climbing for a day or so after that as late bounce messages land, so sent and bounced
  numbers won't line up at the moment it trips.

## Output

Report, per segment: rows in, rows dropped at each free filter, shortfall, found by each
provider, guessed and verified, catch-alls checked and passed, final ready count, and the
cost of each paid step. Say where you stopped and why.

## Related

`/list-builder` and `/google-maps-list-builder` before this · `/list-quality-scorecard`
and the name cleaning playbooks after it · `/campaign-launch-check` before anything sends.
