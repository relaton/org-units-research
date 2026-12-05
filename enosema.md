# Enosema Foundation — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- About (governance structure, bodies and roles): https://enosema.org/about (checked 2026-12-05).
- Standards registry: https://enosema.org/standards (checked 2026-12-05).
- Registry feed: https://enosema.org/standards/feed.xml (checked 2026-12-05).
- One document record and its Relaton XML: https://enosema.org/standards/docs/efs-2510/2026/ and
  https://enosema.org/standards/docs/efs-2510-2026.rxl (checked 2026-12-05).
- Taste configuration (read 2026-12-05):
  /Users/mulgogi/src/mn/metanorma-taste/data/enosema/config.yaml — `flavor: enosema`, `owner: Enosema
  Foundation`, `publisher: Enosema Foundation`, `publisher_abbr: EFS`, `base-flavor: iso`, doctypes
  standard, guide, directive.

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Board of Directors | board | standing | none | President, Vice-President, Chief Financial Officer |
| Technical Coordination Board (TCB) | coordination-committee | standing | none | appointed by the Board; owns the ES Directives process |
| Technical Committee | technical-committee | standing | none | currently one, "Terminology" in the records |
| Central office | secretariat | standing | none | supports the committees and publishes standards |
| Founders | founder-body | standing | none | named individuals, not a unit with a function |

The published wording: "Enosema consists of a board and members of the organization. Our members are
organized into a central office with multiple technical committees" and "Technical work at Enosema is
performed by the Technical Committee" (about page, checked 2026-12-05).

## 3. Hierarchy and identification
Three levels: Board → Technical Coordination Board → Technical Committee, with the central office as a
supporting body rather than a level in the chain (about page, checked 2026-12-05). No sub-committees
are published and no working groups are described. Units are identified by name only — "Technical
Coordination Board (TCB)", "Technical Committee" — with no acronym for the TC itself; the acronyms in
 circulation (EFS, EFG, EFR) identify **document categories**, not units: "15 Documents 4 Categories",
with Standards 8, Directives 5, Guides 1, Reports 1 (registry page, checked 2026-12-05). Real document
identifiers from the registry: EFS 2510:2026, EFS 2516:2026, EFS 2522:2026, EFS 2525:2026, EFG 2519:2026,
EFR 2528:2026 (checked 2026-12-05). Canonical document URIs follow
`https://enosema.org/standards/docs/<id>/<year>/` with `.rxl`, `.bib`, `.csl.json` and `.xml` beside
them (checked 2026-12-05). A per-unit URI: not established.

## 4. Lifecycle
No state vocabulary, no transitions and no unit dates are published — "not established". The only
procedural statement is that the TCB "develops, maintains, and executes the ES standardization and
publication processes defined in the ES Directives", with the directives "published in the Enosema
Standards Registry" (about page, checked 2026-12-05), so the lifecycle rules exist as documents (five
Directives in the registry, checked 2026-12-05) but were not read for this survey. Document-level
dates are published: the registry shows publication years per document and an Atom `feed.xml` with
`published` and `updated` timestamps, e.g. EFR 2528 published 2026-11-13 (checked 2026-12-05).

## 5. Functions a unit has for a document
The Relaton XML of EFS 2510:2026 is the most explicit record of the eleven organizations surveyed
(https://enosema.org/standards/docs/efs-2510-2026.rxl, checked 2026-12-05). It carries five distinct
functions as contributor roles:

- `<role type="author"><description>committee</description>` with organization "Enosema Foundation" and
  `subdivision type="Technical committee" subtype="TC"` named "Terminology" — the drafting unit.
- `<role type="author">` for Enosema Foundation itself and for the two named editors.
- `<role type="authorizer"><description>Agency</description>` for Enosema Foundation — the
  authorizing function.
- `<role type="authorizer"><description>committee</description>` for the **International Organization
  for Standardization** with `subdivision type="Technical committee" subtype="TC"` named "Terminology"
  — the external committee whose work the document builds on, recorded with the same shape.
- `<role type="publisher">` for Enosema Foundation (abbreviation EFS).

So drafting, authorizing and publishing are already three separate roles, and the subdivision has both
a `type` ("Technical committee") and a `subtype` ("TC") but no identifier and no parent.

## 6. Membership and posts
Membership is by organization or individual: "Enosema serves organizations and individuals alike with a
need in defining terminology, terminology models and concept models" (about page, checked 2026-12-05).
Posts published: President, Vice-President, Chief Financial Officer (Board), TCB members appointed by
the Board, technical committee members who are "volunteers who are experts in a selected domain"
(checked 2026-12-05). Named founders: Reese Plews (President, CEO of Plews Consulting Co. Ltd.) and
Ronald Tse (about page, checked 2026-12-05). A member roster with validity: not established.

## 7. What we hold today
- The taste declares publisher and doctypes only: `publisher: Enosema Foundation`,
  `publisher_abbr: EFS`, doctypes standard, guide, directive (read 2026-12-05). It carries no unit list.
- The document records carry the unit twice, in the ISO-style shape: subdivision `type="Technical
  committee" subtype="TC"` with the name "Terminology", once under Enosema and once under ISO
  (efs-2510-2026.rxl, checked 2026-12-05).
- Document identity is complete and published: `EFS 2510:2026` style, in four categories (EFS
  standards, Directives, EFG guides, EFR reports), with Relaton XML, CSL-JSON and BIB available per
  document (checked 2026-12-05) — the most mature publication of the eleven.
- Missing: any unit record, the TCB as a record, the central office as secretariat, member and post
  records, and unit identifiers.

## 8. Proposal for the relaton org-unit record
- kind: `technical-committee` for the TC, `coordination-committee` for the TCB, `board`, `secretariat`
  for the central office.
- identifiers: scheme `enosema`, notation a slugged name (`terminology`, `tcb`, `board`,
  `central-office`) — provisional, because no acronym system is published; add the external reference
  to the ISO committee as a separate identifier (the ISO TC for terminology) rather than reusing the
  name "Terminology" for both bodies.
- names: "Technical Committee — Terminology" in `en`; the about page publishes no other language.
- status assignments: `active` from the fact that documents are being published; no other state and no
  validity dates are published — "not established".
- parent: TCB for the TC, Board for the TCB.
- secretariat: the central office, which "functions to support the activities of technical committees,
  including for the publication of standards".
- members and roles: organizations and individuals; posts president, vice-president, chief-financial-
  officer, tcb-member, tc-member, editor.
- liaison types: the ISO committee recorded as an `authorizer`-style external body should become a
  `source-committee` relation with its ISO identifier, so the same document resolves into both
  registers.
- lifecycle events: publication events per document (the Atom feed already carries them); unit-level
  events "not established".
- source feed: https://enosema.org/standards/feed.xml plus the per-document `.rxl` files, which give a
  ready-made, time-stamped feed.

## 9. Open questions
- Is there exactly one technical committee today, or several with only one visible in the records?
- Where are the ES Directives that define the roles, and do they name drafter/reviewer/approver?
- Should the ISO committee attribution be an Enosema record, an ISO record, or a relation between the
  two registers?
- Are TCB appointments dated anywhere public?
- Why the registry lists 15 documents in four categories while the taste declares three doctypes
  (standard, guide, directive) — is `report` a fourth taste doctype in effect?
