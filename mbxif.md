# MBx Interoperability Forum — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- Home: https://www.mbx-if.org/home/ (checked 2026-12-05). The apex domain redirects:
  https://www.mbx-if.org/ returns a meta-refresh to `/home/`.
- Way of working: https://www.mbx-if.org/home/mbx/way-of-working/ (checked 2026-12-05).
- Taste configuration (read 2026-12-05):
  /Users/mulgogi/src/mn/metanorma-taste/data/mbxif/config.yaml — `flavor: mbxif`, `owner: MBx
  Interoperability Forum`, `publisher: MBx Interoperability Forum`, `publisher_abbr: MBx-IF`,
  `base-flavor: ribose`, doctypes recommended-practices, general-guidelines, test-suite, and a
  `committees:` block listing seven forums.
- Forum pages reached from the navigation: /home/mbx/, /home/cax/, /home/pdm/, /home/ewis/,
  /home/cae/ (checked 2026-12-05).

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Interoperability Forum (MBx-IF, CAx-IF, PDM-IF, EWIS-IF, CAE-IF, LOTAR, JT-IF) | technical-committee | standing | hosting organization | the seven `committees:` entries in the taste |
| User Group | requirements-body | standing | forum | documents use cases, derives business requirements |
| Implementor Group | implementation-body | standing, test-round cycle | forum | writes Recommended Practices, runs Test Rounds |
| Test Round | project | time-bound, usually six months | implementor group | begins with a Test Suite and a Kick-Off meeting |
| Hosting Organization | host | standing | none | AFNeT, PDES, Inc., prostep ivip |
| Facilitator | post | n/a | implementor group | receives submitted files, distributes them |

## 3. Hierarchy and identification
The published structure is two-level with an unusual split of labour: hosting organizations
(AFNeT, PDES, Inc., prostep ivip) at the top, then one forum per domain, and inside each forum a User
Group and an Implementor Group (way-of-working page, checked 2026-12-05). Identification is by
acronym only: MBx-IF, CAx-IF, PDM-IF, EWIS-IF, CAE-IF, LOTAR, JT-IF (taste `committees:` block, read
2026-12-05), matching the site navigation `MBx`, `CAx`, `PDM`, `EWIS`, `CAE` (checked 2026-12-05).
Canonical URIs follow `https://www.mbx-if.org/home/<code>/`. There is no numeric identifier, no
register and no machine-readable feed; the register is the site navigation plus the taste
configuration we hold. The number of forums is therefore not independently verifiable — "not
established" beyond the seven names above.

## 4. Lifecycle
No state vocabulary and no transitions are published — "not established". The only published cycle is
the Test Round: "The cadence of the Interoperability Forums is set by the Implementor Groups' Test
Rounds, which usually last six months", with a transition phase in which Recommended Practices and
test models are updated, a Test Suite compiled before the next round, a Test Round Kick-Off meeting,
submission and validation of files, a closing meeting of all participants, and then joint sessions
with the User Group to set the next scope (checked 2026-12-05). Forum-level formation, renaming and
dissolution, with dates: not established.

## 5. Functions a unit has for a document
- The Implementor Group develops "draft Recommended Practices, i.e., commonly agreed upon approaches
  on how to map the desired information", and "The Recommended Practices are the main deliverable of
  the MBx-IF to its members" (checked 2026-12-05) — a drafting function.
- The User Group originates the requirements and reviews the conclusions "to verify that the original
  intent has been fulfilled" (checked 2026-12-05) — a requirements and reviewing function.
- Standardization escalation is a named function: "Should extensions to the STEP data model become
  necessary, these will be communicated as issues to ISO TC184 SC4 for resolution" (checked 2026-12-05).
- Our taste names the document-level functions through doctypes: recommended-practices,
  general-guidelines, test-suite (taste config, read 2026-12-05).
- Publication as a publisher: the taste sets `publisher: MBx Interoperability Forum`; no separate
  secretariat or approval body is published.

## 6. Membership and posts
Membership is by organization, expressed through the hosting consortia: "The MBx Interoperability
Forum is a joint testing effort between AFNeT, PDES, Inc. and prostep ivip" (home page, checked
2026-12-05). Participation roles named: participants in a Test Round, facilitators who receive and
distribute submitted files, User Group members, Implementor Group members (checked 2026-12-05). The
only named post is facilitator; chairs, secretaries and member rosters with validity are "not
established". LOTAR's own governance is described as "jointly facilitated by AIA, ASD-Stan, prostep
ivip and PDES, Inc." and the JT Implementor Forum as "a joint project organized by prostep ivip and
VDA" (checked 2026-12-05) — facilitator-style governance rather than officer posts.

## 7. What we hold today
- The taste already carries a unit list, the only one of these consortia to do so:
  /Users/mulgogi/src/mn/metanorma-taste/data/mbxif/config.yaml declares `committees:` with
  `name`, `abbrev`, `logo` and `category: interoperability-forum` for Model-Based "x" Interoperability
  Forum (MBx-IF), Computer Aided "x" Interoperability Forum (CAx-IF), Product Data Management
  Interoperability Forum (PDM-IF), Electrical Wire Interconnection Systems Interoperability Forum
  (EWIS-IF), Computer Aided Engineering Interoperability Forum (CAE-IF), Long Term Archiving and
  Retrieval (LOTAR) and Jupiter Tessilation (JT) Interoperability Forum (JT-IF) (read 2026-12-05).
- Each entry carries a logo file, used for covers — presentation data, not a bibliographic record.
- Documents: doctypes recommended-practices, general-guidelines and test-suite map to base doctypes
  standard, report and report (read 2026-12-05); no `:committee:` attribute or per-document unit
  attribution is defined by the taste.
- Missing: parent relation between a forum and its hosting organizations, the User Group / Implementor
  Group distinction, facilitator posts, Test Round project records, and any identifier or lifecycle.

## 8. Proposal for the relaton org-unit record
- kind: `technical-committee` for the seven forums; `requirements-body` and `implementation-body` for
  User and Implementor Groups; `project` for a Test Round; `host` for the hosting organizations.
- identifiers: scheme `mbxif`, notation the acronym exactly as the taste holds it (`MBx-IF`, `CAx-IF`,
  `PDM-IF`, `EWIS-IF`, `CAE-IF`, `LOTAR`, `JT-IF`); canonical URI from
  `https://www.mbx-if.org/home/<code>/`.
- names: the full name from the taste (`Model-Based "x" Interoperability Forum`), plus the acronym.
- status assignments: `active` only where the site currently exposes a forum page; no other state is
  published — "not established".
- parent: the forum's hosting organizations (AFNeT, PDES, Inc., prostep ivip) as multi-parent, which
  the shared scheme must allow because the forum is a joint effort.
- secretariat: not established.
- members and roles: organizations, with roles user-group-member, implementor-group-member,
  facilitator, participant.
- liaison types: the escalation path to ISO/TC 184/SC 4 as a `standards-liaison`, and the peer
  projects (LOTAR, JT Implementor Forum, AP242 Benchmarks) as `related-body` links.
- lifecycle events: Test Round start and end (six-month cadence) as time-bound project events;
  forum-level events "not established".
- source feed: the five forum pages and the way-of-working page, scraped; no API.

## 9. Open questions
- Is there a canonical list of all forums, including any not in the site navigation (LOTAR and JT-IF
  have no top-level entry there, checked 2026-12-05)?
- Do Recommended Practices carry a document identifier series, and is it per forum?
- Who chairs each forum, and is there a steering level above the hosting organizations?
- Should the Test Round be a unit record, a document event, or neither?
- Are the hosting organizations the SDO's parents, or merely its legal hosts?
