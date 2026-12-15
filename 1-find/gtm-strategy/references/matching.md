# Finding the right person

The hard part of every source-first play. A scraped list gives a name, or a company, and
rarely both with certainty. **A name alone is never a match.** Every match needs a second,
independent anchor, and the anchor used is recorded beside the match.

## The ladder

| Route | Anchors | Lookup | Outcome |
|---|---|---|---|
| Company stated (case study, exhibitor list, review text, owner's reply, tender) + name | name + company | Apollo people match on name + domain; GetLeads as second opinion | **Confirmed** |
| Company stated, no name (exhibitor, tender winner, member directory) | company | Your TAM first; then the ICP's target titles at that company in GetLeads or Apollo | **Confirmed** at company level; the person is a normal title pick |
| Name appears exactly once in the client's TAM, and city or industry agrees | name + TAM context | the contacts and companies in your TAM for this client | **Confirmed** |
| Small UK company, name matches a current Companies House officer | name + officer record | Companies House `/company/<number>/officers` | **Confirmed** |
| Apollo and GetLeads independently return the same LinkedIn URL | two sources agree | both | lifts Probable to **Confirmed** |
| Name + title + industry + size band (G2, Capterra), exactly one candidate | name + three attributes | Apollo people search | **Probable** |
| Name + country or town only, exactly one candidate fits the ICP | name + geography | Apollo / Clay by-name search | **Probable** |
| More than one candidate, or no anchor | none | — | **Held**. Never sent |

- **Confirmed** may carry a claim about the source in the opener ("your review of X",
  "you exhibited at Y").
- **Probable** goes in as a priority ICP lead with **no claim** about the source, so a
  wrong match costs nothing.
- **Held** is reported as a count and dropped. A common name is held automatically:
  more than one candidate back from any lookup is "held", not "pick the best".

## Order of work
1. **Your TAM first.** It is free and the rows are already ICP-checked. Join on a
   normalised name (lower-case, punctuation and titles stripped, "SURNAME, Forenames"
   flipped) plus domain, or plus city/industry when there is no domain.
2. **Then the company route**, when the source names a company.
3. **Then a by-name lookup**, only with a second attribute to filter on.

## Apollo guards
- **An unknown filter returns the whole database with a 200.** Check `breadcrumbs` in
  the response before counting candidates; a filter missing from it was not applied, and
  a "single hit" from a broken filter is a wrong person.
- **Search only. Do not reveal emails here.** Search is free; a reveal costs a credit.
  Emails come after the ICP check, in your list build.
- **Seniority labels are not evidence.** Match on the title text.
- Industry needs Apollo's tag IDs; filtering on UK SIC codes returns 0.

## Strip before matching
The source's own people: the competitor's staff, the organiser's staff, the association's
staff. Then other vendors selling to the same buyers, recruiters, students, and anyone
the client's suppression list already covers.

## The precision gate
On a client's first run of any play, hand-check 30 Confirmed matches against LinkedIn and
report the share that are right. **Below 90%, tighten the ladder before the play is used
again**, and write what failed into this file. Report Probable precision on a separate
sample of 30; it sets no gate, it tells us how much the no-claim rule is protecting.

## What this step reports
Per play, as counts in chat: scraped → business (not consumer) → with a usable name or
company → Confirmed · Probable · Held → already in the TAM · new to us. No files.
