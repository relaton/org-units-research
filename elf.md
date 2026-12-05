# EXPRESS Language Foundation (ELF) — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- Governance: https://expresslang.org/governance (checked 2026-12-05).
- Technical Committees: https://expresslang.org/technical-committees (checked 2026-12-05).
- Home (501(c)(3) status, language family): https://expresslang.org/ (checked 2026-12-05).
- Taste configuration (read 2026-12-05):
  /Users/mulgogi/src/mn/metanorma-taste/data/elf/config.yaml — `flavor: elf`, `owner: EXPRESS Language
  Foundation`, `publisher_abbr: ELF`, `base-flavor: iso`, doctypes standard and guide, fonts Source
  Sans 3.
- Sample sources (read 2026-12-05): /Users/mulgogi/src/mn/mn-samples-elf/sources/*/document.adoc
  (directive-document-requirements, directive-ipr-policy, directive-standardization, express-mapping).

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Board of Directors | board | standing | none | President, Vice-President, Secretary |
| Technical Coordination Committee (TCC) | coordination-committee | standing | none | TC chairs plus a Board representative |
| Technical Committee (TC) | technical-committee | standing | none | five, all marked "active" |
| Member | membership | standing | none | organizations and individuals; one member one vote |

ELF states the separation explicitly: "ELF separates corporate governance from technical governance: a
small Board holds legal responsibility for the Foundation, while its standards work is directed by its
members through open, consensus-based technical committees" (governance page, checked 2026-12-05).

## 3. Hierarchy and identification
Two independent chains: Board → TCC → Technical Committees for technical work, with the Board also
acting as final appeal (governance page, checked 2026-12-05). No TC has a parent TC and no
sub-committees are published. The five TCs are identified by name only, each with a published
standardization target (technical-committees page, checked 2026-12-05):

- TC EXPRESS — active — "Standardization: ISO/TC 184/SC 4 WG 11".
- TC EXPRESS-G — active — "Standardization: ISO/TC 184/SC 4 WG 12".
- TC EXPRESS-I — active — "Standardization: ISO/TC 184/SC 4 WG 21".
- TC OpenCDD — active — "Standardization: ISO/TC 184/SC 4 JWG 24 (with IEC)".
- TC Education — active — "Standardization: External outreach".

There is no acronym system, no numeric identifier and no per-TC page: canonical URIs would be
`https://expresslang.org/technical-committees` plus an anchor — not established as a per-unit URI.
The register is that one page and it is complete for TCs (five of five).

## 4. Lifecycle
One state word is published per committee: "active" (technical-committees page, checked 2026-12-05).
No other state, no transition table, no dates of formation and no disbandment record are published —
"not established". The decision procedure is published: the TCC "approves the formation of new
technical committees and their charters", and objections escalate "committee → TCC → Board"
(governance page, checked 2026-12-05). Time-bound bodies are not described; there are no provisional
or ad-hoc kinds. Records are transparent by rule: "Board minutes are public once accepted (bylaws
§11.05); committee records and dispositions are published" (checked 2026-12-05), so past constitutions
are in principle recoverable from minutes even though no unit history is published as such.

## 5. Functions a unit has for a document
- A TC drafts and maintains documents in its scope, e.g. TC EXPRESS covers "the EXPRESS modelling
  language … schema lifecycle standards (schema manifest, changes model)" and TC EXPRESS-I covers "the
  Part 21 exchange structure, Part 28 XML representation, SDAI language bindings" (checked 2026-12-05).
- The TCC gives "final approval for publication of committee documents after Last Call" (checked
  2026-12-05) — the approving function, separated from drafting exactly as in CalConnect.
- The Board "approves membership, adopts policies" and holds "final appeal authority" (checked
  2026-12-05) — an oversight function, not a document function.
- Public review is a mandatory stage: "All drafts are publicly reviewed per the ELF directives; every
  comment receives a published disposition" (checked 2026-12-05).
- In our corpus the directives themselves are attributed to the coordination body:
  `:technical-committee: TCB` on ELF 101–105 (documents 101, 102, 105 verified, read 2026-12-05).

## 6. Membership and posts
Membership is by organization or individual, open, with voting equality: "Composed of active committee
chairs", "Open to every member, one member one vote", "Consensus first, supermajority fallback"
(governance page, checked 2026-12-05). Non-members participate: "Non-members may comment on all work
through public channels; members direct and vote on outcomes" (checked 2026-12-05). Posts: President,
Vice-President, Secretary (Board), TCC chair, TC chair. Named post-holders and rosters with validity:
not established from the pages read (a Leadership page exists in the site navigation but was not read).

## 7. What we hold today
- Documents declare their unit with one attribute: `:technical-committee: EXPRESS` (6 documents) and
  `:technical-committee: TCB` (5 documents) across /Users/mulgogi/src/mn/mn-samples-elf/sources
  (grep, read 2026-12-05).
- Document identity is fully formed in the corpus: `:docidentifier: ELF 101:2026`, `ELF 102:2026`,
  `ELF 103:2026`, `ELF 104:2026`, `ELF 105:2026` for the directives and `ELF 5001:2024` …
  `ELF 5006:2025` for the technical standards (read 2026-12-05).
- The taste declares the publisher (`publisher: EXPRESS Language Foundation`, `publisher_abbr: ELF`)
  and the doctypes standard and guide, with an ISO base flavour (read 2026-12-05).
- Naming inconsistency to resolve: the site calls the coordination body "Technical Coordination
  Committee (TCC)" while the corpus writes `TCB` (read 2026-12-05).
- Missing: the five TCs as records, the TCC/TCB as a record, the ISO/TC 184/SC 4 standardization
  targets as relations, chairs, and any status beyond one word.

## 8. Proposal for the relaton org-unit record
- kind: `technical-committee` (TC EXPRESS, TC EXPRESS-G, TC EXPRESS-I, TC OpenCDD, TC Education),
  `coordination-committee` (TCC), `board`.
- identifiers: scheme `elf`, notation the TC name without spaces (`TC-EXPRESS`, `TC-EXPRESS-G`,
  `TC-EXPRESS-I`, `TC-OPENCDD`, `TC-EDUCATION`, `TCC`); no numeric identifier exists.
- names: the published name ("TC OpenCDD") in `en`.
- status assignments: `active` from the committee page; validity dates "not established".
- parent: TCC for every TC, Board for the TCC.
- secretariat: not established as a unit; the Board Secretary is a corporate post.
- members and roles: organizations and individuals, posts chair (TC), tcc-chair, board-president,
  board-vice-president, board-secretary, member, commenter (non-member).
- liaison types: `standardization-target` for the ISO/TC 184/SC 4 working groups (WG 11, WG 12,
  WG 21, JWG 24) and `external-outreach` for TC Education — a relation the register should carry
  because it is the bridge into the ISO register.
- lifecycle events: formation and charter approval by the TCC; publication approval after Last Call.
- source feed: the governance and technical-committees pages, scraped; the published bylaws and
  directives as the procedural source.

## 9. Open questions
- Which abbreviation is authoritative for the coordination body, TCC or TCB?
- Are there inactive or concluded TCs in ELF's history, and where are they recorded?
- Do the ELF directives define document-level roles (drafter, reviewer, approver) beyond the TCC
  publication approval? ELF 101 "Standardization and publication" was not read in full.
- Is the TC-to-ISO-WG mapping one-to-one and stable enough to mint `iso:wg:` cross-references?
- Who are the current TC chairs and the TCC chair?
