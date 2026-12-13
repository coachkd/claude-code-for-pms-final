# Rook Industries — course working file

## Session scope — Product School lab

This directory is coursework for Product School's "Claude Code for PMs"
certification. Everything in it is a fictional teaching scenario.

- Do not save anything from this session to memory, to a user profile,
  or to any file outside this directory.
- Do not carry context from this directory into unrelated sessions.
- Rook Industries is not a real company. Nothing here is a fact about
  the world.
- Answer only the question the student asks, from the sources they
  name. Don't investigate beyond it or offer a theory about what
  Release 4.2 changed unless they ask for one.
- Read and write only within this directory.
  Exceptions, for the course-setup and wrap-up skills only:
  - When the student asks you to check their setup, save their work or wrap up a session, that request is their yes. You may run the GitHub command-line program installed at ~/.ccpm/gh for those checks and saves, and look in that folder to find it.
  - For a repair, first tell the student in one plain sentence what you are about to do, and act only after they say yes. Repairs may: run that GitHub program (including setting this folder's own git sign-in setting and changing this repo's visibility back to Public); copy the student's own course files into this directory from another folder on their computer (copy only; never move, edit or delete the originals); and rename something outside this directory that blocks setup, by adding "-old" to its name (never delete it).
  Outside this directory you still never write, edit or delete anything else.

<!-- Keep the block above at the top of this file. Everything you add
     during the course goes below this line. -->

---

## Working context

I'm the new PM for **Rook Dispatch** (started the week of 24 Aug 2026,
replacing Priya Raghunathan, who left 21 Aug with no overlap). Sources:
rook-wiki (About Rook, Glossary, Team directory, Releases, Q3 roadmap,
Product briefs) and `00-rook/company/notes/handoff-from-priya.docx`.

### The company
- Rook Industries sells coordination and provisioning software to
  independently operating masked responders and the handlers and
  quartermasters who support them. Rook employs no responders.
- 241 staff, mostly remote. HQ Site Aleph; offices in Berlin, Singapore,
  Cornwall. Subscription priced per active responder.
- Monthly release train, 4.x numbering. Support has three tiers; tickets
  filed during an active callout skip the queue.
- **Hard rule:** we never store or reconstruct a responder's legal identity.
  We hold capability tags, availability windows and callout history only.
  Check Security Policy 4.1 before designing anything touching responder
  records. Never suggest features that assume an identity mapping.

### The products
| Product | What it does | Users |
| --- | --- | --- |
| **Rook Dispatch** (mine, the flagship) | Availability, proximity, who gets pinged for a callout, whether they take it. Desktop console + responder phone app. | Handlers; responders on phones |
| **Rook Supply** | Requisitions, maintenance, field failure reports | Handlers, quartermasters |

Dispatch shares the **Responder Availability Record** with Supply (Dispatch
writes it; Supply reads it for maintenance scheduling).

### Vocabulary (Rook-specific meanings)
- **Responder** — takes callouts; a record, never a legal identity.
  **Handler** — looks after one or a few responders; the person actually
  using the console. **Quartermaster** — owns gear stock and approvals
  (Supply). **Cover identity** — the public persona; no mapping held.
- **Callout** — request to attend an incident (unit of work).
  **Ping** — one callout offered to one responder's phone. Outcomes:
  **taken**, **turned down**, or **missed** (no answer before the **ping
  wait** ran out). Turned down and missed are recorded separately; both move
  the ping to the next responder.
- **Ping wait** — how long a ping stays live; set per release, same for all.
- **Acceptance rate** — share of pings taken (headline metric).
  **Time-to-accept** — median seconds from ping to taken.
  **Coverage gap** — nobody available had the needed capability tags
  (counted apart from acceptance: "couldn't go", not "wouldn't").
- **Routing priority** — score ranking available responders for a callout.
  Inputs: proximity (travel-time estimate), availability, capability match,
  recent acceptance history. Turning down or missing a ping lowers the
  acceptance component and so the responder's later rank.
- **Capability tags** — flight, structural-entry, hazmat-tolerant,
  cold-weather, aquatic, crowd-management, de-escalation.
- **Mutual aid** — cross-area cover; not supported, Q4 exploration.
- Supply terms: **requisition**, **field failure report**, **service
  interval**.

### The people (Dispatch team)
Wiki comments use roles, not names. Mapping:

| Role in comments | Name | Location | Notes |
| --- | --- | --- | --- |
| Director of Product | Helen Achebe | Site Aleph | My manager; owns roadmap and commitments |
| Engineering manager | Marcus Oyelaran | Site Aleph | Runs Dispatch eng; first stop when unsure; can pull rough numbers |
| Staff engineer | Wen Li | Berlin | Built the routing (who gets pinged); away 14–24 Aug; the only real source on how ranking works |
| Product designer | Sofia Marino | Site Aleph | Console + phone app; ran September interviews |
| Data analyst | Ravi Menon | Singapore | Owns the numbers; weekly acceptance-rate report |
| Support lead | Nadia Hoffmann | Berlin | Owns tickets; hears handler pain first; Priya suggested a standing 15 min |
| (former PM) | Priya Raghunathan | — | Left 21 Aug 2026 |

Named handlers/customers in the wiki: Aunt Dot (Vesper), Mr. Ambrose
(Captain Vantage), Halloran (Sgt. Bulwark; also vocal on Supply), Kip
(Meteor Mite and The Gale). A Customer interviews database exists.

### Releases
- **4.0** (7 Apr 2026) — console navigation, responder profile redesign,
  routing override audit log.
- **4.1** (16 Jun) — proximity uses travel-time estimate, bulk callout,
  push delivery reliability. Mobile stable since 4.1.
- **4.2** (12 Aug) — change to who gets pinged (proximity weighted up vs.
  recent acceptance history); ping wait cut 90s → 60s; console filters
  persist; three defect fixes.

### Q3 roadmap (last reviewed 30 Jun 2026; all owned by Priya)
| Item | Target | Status |
| --- | --- | --- |
| Change to who gets pinged | 4.2 | Committed (shipped) |
| Ping timeout tuning | 4.2 | Committed (4.2 notes list the ping wait cut) |
| Availability Confidence | 4.2 | Committed (not in 4.2 release notes) |
| Requisition approval chains (Supply) | 4.3 | Committed |
| Handler phone app | Q4 | Exploring |
| Shared cover between responders | Q4 | Exploring |

Items on a numbered release are "locked"; changes go through Product
(Helen). Every item still lists Priya as owner.

### Product briefs
- **Bulk Callout** (Jan) — one callout to several responders at once, each
  still accepts individually. Brief says nobody picked it up, though 4.1
  notes list bulk callout as shipped.
- **Routing Override Audit Log** (Mar) — log manual overrides in the
  activity view. Shipped in 4.0.
- **Requisition Approval Chains** (Jul, Supply) — second approval over
  $2,000; brief has heavy scope creep and phasing is TBD.
- **Handler Phone App** (8 Sep) — notifications, status view, one-tap
  contact for handlers; Sofia exploring for Q4, not staffed.

### Where things stand
- **4.2 is "the thing on fire"** (Priya's words). Since release: fewer pings
  taken; callout tickets ~3x normal. Nadia's split (26 Aug): about two
  thirds "phone never goes off", one third "gone before I could answer".
  She can explain the second (60s ping wait), not the first. A handler
  emailed support directly, which is unusual.
- Marcus asked (14 Aug) whether the routing change was meant to apply to
  responders who've been turning jobs down; config doesn't distinguish.
  Unanswered — Wen said she'd look after the 24th.
- Priya's view: mostly seasonal (August is always soft), two changes moved
  at once, don't make it a revert conversation. Marcus echoed "August dip".
  Real weekly numbers have not been pulled yet (Ravi owns them).
- Marcus wants to regroup on 4.2 about a week after I start, letting me
  look first; Nadia will bring the ticket breakdown.
- Priya's open items for me: (1) agree with Helen which items squeezed out
  of 4.2 are still Q3 commitments; (2) expect noise tickets from filter
  persistence; (3) write the missing description of how Dispatch decides
  who gets pinged.
- The only written account of routing is the code in
  `00-rook/code/dispatch-routing/` (config.py holds the weights). 4.2 moved
  proximity 0.45→0.60, recent acceptance 0.40→0.25; capability 0.15.
- Code differs from the Glossary: missed and turned-down pings get the same
  −0.12 penalty (taken earns +0.08); availability only filters the list, it
  isn't scored; the acceptance score never recovers on its own (2019 TODO).
- Checked against rook-database (data covers 29 Jun–6 Sep 2026 only):
  acceptance 75–78% every week through 3–9 Aug, then 54% the week of 12 Aug
  (misses 1 on 11 Aug → 7 on 12 Aug → 12 on 13 Aug), recovering to 73% by
  31 Aug. Not seasonal within this data; prior Augusts aren't in it.
- Four previously reliable responders collapsed after 4.2: Vesper (Aunt
  Dot), The Undertow (Desmond Okafor), Farlight (Linda Pruitt), Meteor Mite
  (Kip). Pings/week ~12–14 → ~3–5; their missed share 3% → 59%. The other
  twelve got more pings. Likely loop: miss at 60s → same penalty as a
  turn-down → no recovery → fewer pings. Answer times aren't stored, so the
  60–90s link is unproven.
- My earlier code-only theory (nearby decliners jump the queue) did not
  hold up in the data; Marcus's question still needs Wen's answer.
- Tickets: Undertow 4→17, Farlight 3→16 (both "phone never goes off", then
  "gone before I could answer"). Vesper and Meteor Mite have no tickets, so
  ticket counts understate the problem. Callouts nobody took: 5.5% → 11%.
- The database stores missed and turned down separately; only the code
  lumps them together.
- Side finding: travel estimates are road-based, so flyers (Vesper, The
  Gale) are estimated ~5x too far (Vesper→Greenway 77 vs 13 min). 4.2's
  heavier proximity weight makes this worse. Raise with Wen.
- Docs vs. reality gaps to settle with Helen: Availability Confidence
  (committed for 4.2, never shipped or mentioned), Bulk Callout (brief says
  unstarted, 4.1 says shipped), roadmap still owned by Priya.
- Working rule I adopted: "Every explanation is a guess until the data
  agrees. Then check who's behind the average." Before checking, write the
  claim, what we'd expect to see if true, and where to look.
- Open claims to test next: are the four responders recovering (pings per
  week since 12 Aug)? Are flyers losing callouts to the travel estimate?
  Do filter tickets fade? Ask Wen whether answer times are logged and
  whether the acceptance score should recover.
- Module 2 (interviews + tickets): two linked complaints since 4.2, "gone
  before I could answer" (~15 tickets, 11 responders, first on release day
  12 Aug) and "phone never goes off" (~30 tickets, mostly The Undertow and
  Farlight). Twice they meet: first ping after days of silence, then missed.
  No turn-down tickets since 12 Aug; distance complaints (6 before) stopped.
- Interviews (Sofia, 2–5 Sep, console research) and tickets cover almost
  different responders; only Captain Vantage is in both (#3051). Dot, Kip and
  Halloran filed nothing about 4.2. Nearly all 4.2 tickets are open, unanswered.
- To check in Module 3: Ashgrove (~10→7) and Halfmoon (~11→8) report drops,
  which conflicts with "the other twelve got more pings"; is The Gale
  overloaded; did mid-reach losses really start 12 Aug (Ambrose says earlier).
