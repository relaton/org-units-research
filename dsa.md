# Digital Standards Alliance (DSA) — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- SAE ITC consortium page: https://www.sae-itc.com/programs/dsa/ (checked 2026-12-05).
- Taste configuration (read 2026-12-05):
  /Users/mulgogi/src/mn/metanorma-taste/data/dsa/config.yaml — `flavor: dsa`, `owner: SAE ITC`,
  `publisher: Digital Standards Alliance`, `publisher_abbr: DSA`, `base-flavor: iso`, doctype taste
  `whitepaper` on base `international-standard`, back-cover link
  https://www.sae-itc.com/programs/dsa.
- Local sample (read 2026-12-05): /Users/mulgogi/src/mn/mn-samples-dsa/sources/wp-introduction/document.adoc
  and /Users/mulgogi/src/mn/mn-samples-dsa/sources/_common/boilerplate.adoc.

## 2. Kinds of units
DSA publishes no units below the alliance itself. What can be evidenced is the legal wrapper and the
membership classes.

| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Digital Standards Alliance (DSA) | the SDO itself | standing | SAE ITC | "a non-profit customer-led membership consortia" |
| SAE Industry Technologies Consortia (SAE ITC) | host / legal framework | standing | none | "formed under the established legal framework of SAE ITC" |
| Charter Members | membership class | standing | DSA | AIA, Boeing, Lockheed Martin, SAE International |
| DSA Members | membership class | standing | DSA | ASTM, AWS, DIN Solutions, UL, DoD DSPO, BSI, NIST, SIS |
| Work activity | project | not established | DSA | "a formal program of work activities" — none published |

Technical committees, working groups, a board, officers: not established — none is named on the page
(checked 2026-12-05).

## 3. Hierarchy and identification
Two levels only: SAE ITC (the legal framework) → DSA (the consortium), with the member classes beside
it rather than below it (checked 2026-12-05). Identification is by name and acronym: "Digital
Standards Alliance", "DSA"; the parent by "SAE Industry Technologies Consortia (SAE ITC)" and the
address 400 Commonwealth Drive, Warrendale, PA 15096-0001 USA (boilerplate.adoc, read 2026-12-05).
No unit register, no unit identifiers, no per-unit URIs and no machine-readable feed are published.
The alliance's canonical page is https://www.sae-itc.com/programs/dsa (checked 2026-12-05).

## 4. Lifecycle
No state vocabulary, no transitions, no decision procedure and no dates are published — "not
established". The only lifecycle statements are about membership ("Membership is not a passive
activity", fees apply for manufacturers and SDOs, checked 2026-12-05) and about the work programme
("The DSA will manage a formal program of work activities and drive results from its members",
checked 2026-12-05). Founding date of the alliance: not established.

## 5. Functions a unit has for a document
- Documents are attributed to the alliance as a whole: the sample whitepaper declares
  `:technical-committee: DSA` (/Users/mulgogi/src/mn/mn-samples-dsa/sources/wp-introduction/document.adoc:9,
  read 2026-12-05) — the SDO acronym used where a committee name would go.
- Copyright and publishing are SAE ITC's: "Copyright (c) {{ docyear }} SAE ITC or its licensors"
  (boilerplate.adoc, read 2026-12-05), while the taste sets `publisher: Digital Standards Alliance`
  (read 2026-12-05) — two different bodies in the two roles.
- The alliance names three functions for its programme rather than for documents: "Accelerate
  Standards Data Integration" (projects that "collate existing knowledge and run projects"),
  "Best Practices and Education" (publications and guidance), and "Liaison with Other Digital
  Initiatives" (monitoring and collaborating with other initiatives) (checked 2026-12-05).
- Document identity in the corpus: `:doctype: whitepaper`, `:docstage: 60`, `:docsubstage: 60`,
  `:docidentifier: DSA WP intro:2025 (1.0.0)` (document.adoc:13-16, read 2026-12-05).

## 6. Membership and posts
Membership is by organization in two published classes — Charter Members (Aerospace Industries
Association, Boeing, Lockheed Martin, SAE International) and DSA Members (ASTM, AWS, DIN Solutions,
UL, DoD DSPO, BSI, NIST, SIS) (checked 2026-12-05). Stakeholder categories the alliance addresses:
manufacturers and OEMs, SDOs, government agencies and regulators, and academia (checked 2026-12-05).
Posts, officers, a board, chairs and rosters with validity: not established — none is published.

## 7. What we hold today
- The taste identifies the ownership split: `owner: SAE ITC` versus `publisher: Digital Standards
  Alliance`, `publisher_abbr: DSA` (config.yaml, read 2026-12-05) — the only one of the eleven where
  the owner and the publisher differ.
- The corpus has a single doctype, taste `whitepaper` on base `international-standard`, and a single
  stage value `60` (read 2026-12-05).
- The committee slot holds the alliance acronym `DSA` rather than a body (document.adoc:9).
- The boilerplate carries the legal entity's name, address, contact (DigitalStandardsAlliance@sae-itc.org)
  and the programme URL (boilerplate.adoc, read 2026-12-05).
- Missing: any unit record, member records, the three programme streams as units or projects, and any
  identifier scheme for work items.

## 8. Proposal for the relaton org-unit record
- kind: `sdo` for DSA, `host` for SAE ITC, `project` for each work activity once published.
- identifiers: scheme `dsa`, notation `dsa` (the alliance itself); scheme `sae-itc`, notation
  `sae-itc` for the host. No unit-level notation is publishable yet.
- names: "Digital Standards Alliance", abbreviation DSA, in `en`.
- status assignments: `active` for the alliance, dated from the first published document (2025-03-15)
  since no founding date is published.
- parent: SAE ITC.
- secretariat: SAE ITC as the legal and operational host ("By providing a comprehensive legal
  framework … SAE ITC's tried and tested approach means its consortia can quickly impact their
  industry", checked 2026-12-05).
- members and roles: organizations, with classes `charter-member` and `member`, and the stakeholder
  categories manufacturer/oem, sdo, government/regulator, academia.
- liaison types: the third programme stream ("Liaison with Other Digital Initiatives") as a liaison
  function of the alliance itself, with no individual liaison records published.
- lifecycle events: "not established".
- source feed: the SAE ITC programme page, scraped; no API.

## 9. Open questions
- Does the DSA have a board, a chair, or working groups, and are they published anywhere? Not
  established from the SAE ITC page (checked 2026-12-05).
- Is there a document identifier scheme for DSA publications beyond `DSA WP <slug>:<year>`?
- Which body should be recorded as publisher — SAE ITC as copyright holder or DSA as publisher?
- Are the three programme streams formal units with chairs, or marketing categories?
- Does the DSA publish a work-item register with dates?
