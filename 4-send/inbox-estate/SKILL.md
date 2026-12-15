---
name: inbox-estate
description: Plan and run the sending inboxes behind a cold email programme. Sizes the estate with 50% spare, sets daily limits by rung, decides from weekly placement tests which inboxes keep sending, swaps underperformers for warmed spares instead of nursing them, and reads bounce spikes correctly on young inboxes. Use for "how many inboxes do I need", "my inboxes are burning", "should I rest this inbox", "placement is bad", or when planning volume for a new client.
---

# Inbox estate

The rule underneath everything here: **don't try to rescue inboxes.** A burnt inbox rarely
comes back, and nursing one at 5 a day for a week costs more volume than replacing it.
Carry spare capacity instead, and swap.

## 1. Size it with 50% spare

```
daily sends needed = monthly emails / working days      e.g. 25,000 / 21.7 = about 1,150
inboxes needed     = daily sends / 30                   about 39
inboxes to own     = inboxes needed x 1.5               about 58
```

The extra half is insurance. When inboxes are lost, the spare ones carry the volume and
nothing stops. Spare inboxes are cheap next to a week of lost sends.

Don't cap volume below what the estate can send. Every healthy inbox sends its rung's
limit.

## 2. Rungs

Keep it to two:

| Rung | Daily cold sends | Who's on it |
|---|---|---|
| Full | 30 | healthy inboxes with a good placement result |
| Throttled | 20 | bounce spike, reply collapse, or a bad placement result |

There is no 5-a-day recovery rung and no slow re-launch ramp. A throttled inbox stays in its
campaigns at 20 until a test decides it.

New inboxes don't cold send while they warm. Two weeks of warmup with slow ramp on, then
the full rung.

## 3. Let weekly placement tests decide

- Run an inbox placement test weekly on every inbox, plus a seed test (send to a set of
  seed addresses across Google, Microsoft and others, then see where it landed).
- Mid-week, re-test only the throttled inboxes.
- A good test returns an inbox to 30. Two bad weeks in a row retire it: don't renew it.
- A good placement result overrules a low reply rate. Reply rate swings with the list and
  the copy; placement tells you about the inbox.

## 4. Swap, don't nurse

When you have a benched spare, an underperformer is swapped out instead of sitting
throttled. The throttle rung is the fallback when there is no spare.

**Out:** an inbox in campaigns that was throttled for performance, or whose 7-day average
health score is under 60, or that was flagged at risk on 3 of the last 7 days. Don't judge
anything with fewer than 14 sending days, or anything you've pinned by hand.

**In:** a benched inbox with warmup health of 90 or more and no bad placement result. Fresh
spares first, then returners.

**Cap:** swap at most 20% of a client's in-campaign inboxes in a day, but always at least
one.

**On the bench:** an underperformer rests 7 days with warmup on and a daily limit of 1. If
it's healthy at day 7, it joins the back of the bench queue. If it's unhealthy, or fails a
placement test while resting, retire it. A returner that trips again within 7 days of coming
back is retired.

**Retire properly:** remove the inbox from the sending tool, then read the account list back
to confirm it's gone (some tools' account lists lag their own deletes), then cancel it with
the provider. An inbox the provider has deleted but your sending tool still holds will
hard-bounce every email it is given.

## 5. Read a bounce spike before acting on it

- On inboxes under a few weeks old, a jump to about 5% bounce is usually sender
  reputation, not the list: live mailboxes refusing an unknown sender. Check mailbox age and
  whether slow ramp was on before re-verifying anything.
- Check authentication once (SPF, DKIM, DMARC). If it is clean, the answer is time and
  lower volume on those inboxes, not a new list.
- See `/email-waterfall` for when it really is the list.

## 6. Weekly report

Per client: inboxes owned, in campaigns, benched, throttled, retired this week; placement
results; sends per day against what the estate can do; inboxes to buy if spare is under 25%.

## Related

`/email-deliverability-audit` for a full audit · `/deliverability-incident-response` when a
whole domain goes down · `/inbox-lifecycle-manager` for warmup and renewal tracking ·
`/campaign-launch-check` for campaign settings.
