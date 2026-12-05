# M3AAWG — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- Leadership: https://www.m3aawg.org/leadership (checked 2026-12-05).
- Membership roster: https://www.m3aawg.org/about/roster (checked 2026-12-05).
- About / priorities and focus areas: https://www.m3aawg.org/about-m3aawg (checked 2026-12-05).
- Published documents: https://www.m3aawg.org/published-documents (checked 2026-12-05); one sample
  document PDF, "M3AAWG Best Practices for Sending Legally Mandated Emails to Large Audiences",
  https://www.m3aawg.org/sites/default/files/doc_files/m3aawg-best-practices-for-sending-legally-mandated-emails-to-large-audiences.pdf
  (checked 2026-12-05).
- Local code and samples (read 2026-12-05):
  /Users/mulgogi/src/mn/metanorma-m3aawg/lib/metanorma/m3aawg/converter.rb,
  /Users/mulgogi/src/mn/metanorma-m3aawg/metanorma-m3aawg.gemspec,
  /Users/mulgogi/src/mn/mn-samples-m3aawg/sources/best-practice/document.adoc.
- Note: M3AAWG has no entry in ~/src/mn/metanorma-taste/data/ (checked 2026-12-05); it is a
  stand-alone flavour gem, so the organization was identified from the gem and its samples.

## 2. Kinds of units
M3AAWG publishes no register of its bodies. The units that can be evidenced from the leadership page
are listed below; everything else is "not established".

| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Board of Directors | board | standing | none | Chair, Co-Vice Chairs, Chairperson Emeritus |
| Executive Director | executive | standing | none | employed, oversees operations and staff |
| Committee | technical-committee | not established | not established | e.g. Technical, Messaging, Abuse Desk, Awards, Technical Review |
| Working Group | working-group | not established | not established | e.g. "Internal Productivity Working Group" |
| Special Interest Group (SIG) | interest-group | not established | not established | heading "M3AAWG Priority Committee Chairs & SIG Leaders" |
| Focus area | topic | not a unit | n/a | Communications & Content, Platform & Infrastructure, User & Endpoint, Policy & Regulations |

Committee names in print on the leadership page (checked 2026-12-05): "Chair of the Awards
Committee", "Technical Review committee", "Chair of the Messaging, Abuse Desk, and Technical
Committees", "Co-Chair of the Marketing and Communications Committee and Internal Productivity
Working Group", "Co-Chair for Growth and Development", and "the original Technical and Collaboration"
committees.

## 3. Hierarchy and identification
A hierarchy is not published. The only structural statement is that the Executive Director "assists
the Board of Directors" and that the Board Co-Vice Chairs "assist the Chairperson in leading M3AAWG's
many committees" (leadership page, checked 2026-12-05), which implies Board → committees → working
groups/SIGs without naming them. Identifiers: none. No acronym system for committees, no numeric
identifiers, no canonical per-unit URI; the register is the leadership page and the "Priority
Committee Chairs & SIG Leaders" listing, whose entries did not render in the fetched HTML (checked
2026-12-05) — the current committee list is therefore "not established".

## 4. Lifecycle
No state vocabulary, no transitions and no decision procedure are published — "not established".
Committee names in biographies are past-tense ("has been Chair of the Messaging, Abuse Desk, and
Technical Committees", "previously served as Co-Chair of the Marketing and Communications Committee"),
which shows committees are founded, recombined and retired, but no dates are given (leadership page,
checked 2026-12-05). Board terms are mentioned only in prose ("elected to the position in 2026",
"after serving five terms as chairperson"); no term table is published.

## 5. Functions a unit has for a document
Documents carry no committee attribution in the sample examined. The front matter of the sample best
practices document gives the organization name, a title, "Version 1.0 Originally Published December
2020", "Version 2.0 September 2026", and a reference URL
(https://www.m3aawg.org/legallymandatedemails) with no drafting or approving body named (checked
2026-12-05). The only functions evidenced anywhere are in the leadership biographies: a "Technical
Review committee" that contributes to "published resources" and an Awards Committee (checked
2026-12-05). So the drafting, reviewing and approving functions exist but are not published per
document.

## 6. Membership and posts
Membership is by organization, with published categories on the roster page (checked 2026-12-05):
Sponsor (e.g. 1&1 Mail & Media, Adobe Systems Incorporated, Amazon Web Services, AT&T, Google LLC,
Meta Platforms, Microsoft Corporation, VeriSign), Full Member (e.g. Apple Inc., Cisco Systems, Mimecast,
Spamhaus), Supporter (e.g. Calconnect, La Poste, Internet Society), Academic Institution (e.g.
University of Wisconsin-Madison), and Nonprofit Institution (e.g. ARIN, CERT-EE, ICANN, Number
Resource Organization). Posts evidenced: Board of Directors Chair (Tom Bartel), Board Co-Vice Chairs
(Severin Walker, Mary Youngblood), Chairperson Emeritus (Michael O'Reirdan), Executive Director (Amy
Cadagin), committee chairs and co-chairs, working-group co-chairs, SIG leaders (checked 2026-12-05).
Validity dates for memberships and posts: not published.

## 7. What we hold today
- The flavour models a committee only as an optional attribute:
  /Users/mulgogi/src/mn/metanorma-m3aawg/lib/metanorma/m3aawg/converter.rb:24-36 emits
  `editorialgroup/committee` from `:technical-committee:` plus `:technical-committee-type:`, and
  repeats for `:technical-committee_2:` and onwards.
- The only committee value in the sample corpus is a foreign one: `:technical-committee: CalConnect
  TC CALSPAM` (/Users/mulgogi/src/mn/mn-samples-m3aawg/sources/best-practice/document.adoc:15) — the
  document is a CalConnect/M3AAWG joint best practice, so the unit recorded is CalConnect's, not
  M3AAWG's.
- Document identity in the flavour is `:docnumber: 333`, `:doctype: best-practice`, `:status: draft`
  (same file, lines 4-6); there is no committee register, no document identifier scheme from M3AAWG
  itself, and no chair or membership fields.

## 8. Proposal for the relaton org-unit record
- kind: `board`, `executive`, `technical-committee`, `working-group`, `interest-group`; the M3AAWG
  label ("Committee", "Working Group", "SIG") is kept as the SDO-specific term.
- identifiers: scheme `m3aawg`, notation a slugged committee name (`technical`, `messaging`,
  `abuse-desk`, `technical-review`, `awards`, `marketing-communications`,
  `internal-productivity`), flagged as provisional because no acronym system is published.
- names: English name exactly as printed ("Technical Review committee", "Messaging, Abuse Desk, and
  Technical Committees" must be split into three records).
- status assignments: `active` only when the committee appears on the current chairs listing; no
  historical states are obtainable — "not established".
- parent: Board of Directors for committees; not established for working groups and SIGs.
- secretariat: not established; the Executive Director is the operational officer, not a unit.
- members and roles: organizations with a membership category (sponsor, full-member, supporter,
  academic-institution, nonprofit-institution) and posts chair, co-chair, board-chair,
  board-vice-chair, chairperson-emeritus, executive-director, sig-leader.
- liaison types: not established as records; the roster shows reciprocal membership (Calconnect is a
  Supporter), which the shared scheme can record as a membership-based liaison.
- lifecycle events: not established; none published.
- source feed: scrape of /leadership and /about/roster, refreshed manually.

## 9. Open questions
- Is there a published list of current committees, chairs and SIGs, and where? The static HTML does not
  contain it (checked 2026-12-05).
- Do M3AAWG documents have an internal attribution (committee that drafted, committee that reviewed)
  even though it is not printed? Not established.
- Is there a document identifier scheme at all beyond the reference-URL slug? Not established.
- Which committee owns the "Best Common Practices" series and the joint documents with CalConnect?
- Whether historical committee names (Collaboration Committee) should be records or events.
