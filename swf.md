# Spatial Web Foundation (SWF) — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- What is the SWF: https://spatialwebfoundation.org/swf/what-is-the-swf/ (checked 2026-12-05).
- The Spatial Web Standards: https://spatialwebfoundation.org/swf/the-spatial-web-standards/
  (checked 2026-12-05).
- Site navigation of https://spatialwebfoundation.org/ (checked 2026-12-05): What is SWF, Power of
  Standards, The Spatial Web Standards, The Challenge, News, Contact, FAQ — no board, committee or
  working-group page is published.
- Taste configuration (read 2026-12-05):
  /Users/mulgogi/src/mn/metanorma-taste/data/swf/config.yaml — `flavor: swf`, `owner: Spatial Web
  Foundation`, `publisher: Spatial Web Foundation`, `publisher_abbr: SWF`, `base-flavor: ribose`,
  doctypes standard and guide.
- Local corpus (read 2026-12-05):
  /Users/mulgogi/src/mn/SWF-Corpus_and_IEEEP2874-D2/metanorma.yml,
  /Users/mulgogi/src/mn/SWF-Corpus_and_IEEEP2874-D2/sources/ieee-p2874/p2874.adoc,
  /Users/mulgogi/src/mn/SWF-Corpus_and_IEEEP2874-D2/sources/ieee-p2874/sections/00-participants.adoc.
- /Users/mulgogi/src/mn/mn-samples-swf exists but contains only a `.git` directory — no sources
  (checked 2026-12-05).

## 2. Kinds of units
SWF publishes no organizational units of its own. The units that appear in its documents belong to the
IEEE process through which its standard was developed.

| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| (SWF) Board / committee | board / committee | not established | none | no such page is published |
| IEEE P2874 Spatial Web Working Group | working-group | project-bound (PAR to approval) | IEEE committee | the drafting body |
| IEEE Society ("Computer Society") | society | standing | IEEE | `:society:` in the document header |
| IEEE Standards Committee ("C/AISC - Artificial Intelligence Standards Committee") | technical-committee | standing | IEEE society | `:committee:` in the document header |
| Balloting group | ballot-body | time-bound, per ballot | working group | a separate participant list in the standard |
| Standards board | approval-body | standing | IEEE | a separate participant list in the standard |

## 3. Hierarchy and identification
SWF's own hierarchy: not established — the site publishes no structure. The evidenced chain is IEEE's:
IEEE → Computer Society (society) → C/AISC Artificial Intelligence Standards Committee (committee) →
Spatial Web Working Group (working group), with a balloting group and the IEEE SA Standards Board
beside it as approval bodies (p2874.adoc header and 00-participants.adoc sections "Working group",
"Balloting group", "Standards board", read 2026-12-05). Identifiers are names plus the IEEE project
number: the document is IEEE P2874, `:docnumber: 2874`, `:draft: 2`, approved as "IEEE 2874-2025"
(standards page, checked 2026-12-05). No acronym identifies the working group; there is no SWF unit
register, no per-unit URI and no machine-readable feed.

## 4. Lifecycle
No SWF state vocabulary and no transitions are published — "not established". The IEEE project
lifecycle is visible only through the document: draft stage (`:docstage: draft`, `:draft: 2`,
`:revdate: 2023-01-16`), then approval — "On May 29th 2025 IEEE SA has officially approved the
2874-2025 Spatial Web standard" (standards page, checked 2026-12-05). The working group's formation is
described as "deemed a 'public imperative'" (checked 2026-12-05) with no date given. Whether the
working group is concluded after approval: not established.

## 5. Functions a unit has for a document
- The working group drafts: "The formation of the IEEE P2874 Spatial Web Working Group was deemed a
  'public imperative'" and the group produced the specification (checked 2026-12-05).
- The balloting group and the Standards Board appear as participant classes in the standard itself,
  i.e. the reviewing and approving functions are recorded per document (00-participants.adoc, read
  2026-12-05).
- SWF's own function is initiation and curation: "SWF developed an Introduction to the Spatial Web
  Protocol, Architecture and Governance" and "Several types of Implementation standards are under
  development for HSML, HSTP, and UDG" (standards page, checked 2026-12-05).
- The standards work is framed as a collaboration: "SWF and IEEE SA are collaborating on a
  socio-technical governance and system standard" (checked 2026-12-05).

## 6. Membership and posts
SWF describes itself as "a community of developers, creators, scientists, and innovators" with no
membership scheme, categories or roster published (checked 2026-12-05) — "not established". The only
published posts are the working group's, inside the standard's Participants annex: Chair, Vice Chair,
Past Chair, Secretary, Technical Editor (00-participants.adoc, read 2026-12-05), with named holders
such as Gabriel Rene (Chair) and George Percivall (Vice Chair). Validity dates for these posts: not
established.

## 7. What we hold today
- The IEEE draft in our corpus carries the full chain as document attributes:
  `:society: Computer Society`, `:committee: C/AISC - Artificial Intelligence Standards Committee`,
  `:working-group: Spatial Web Working Group`
  (/Users/mulgogi/src/mn/SWF-Corpus_and_IEEEP2874-D2/sources/ieee-p2874/p2874.adoc:9-10, read
  2026-12-05) — three separate attributes, each an uncontrolled string.
- The collection declares the organization loosely: `collection: name: IEEE P2874, organization:
  Spatial Web Foundation / IEEE` (metanorma.yml, read 2026-12-05).
- Participant roles are captured as an annex, not as bibliographic data: `item:: name::: … role::: Chair`
  pairs under "=== Working group", "=== Balloting group", "=== Standards board"
  (00-participants.adoc, read 2026-12-05).
- The SWF taste declares publisher and doctypes only (standard, guide) and holds no unit list
  (read 2026-12-05); /Users/mulgogi/src/mn/mn-samples-swf holds no sources (checked 2026-12-05).
- Missing: any SWF unit record, the working group as a unit, chairs as records, and the six standard
  work items as projects.

## 8. Proposal for the relaton org-unit record
- kind: `working-group` for the IEEE P2874 group, `technical-committee` for C/AISC, `society`,
  `ballot-body`, `approval-body`; for SWF itself only `sdo` until a structure is published.
- identifiers: scheme `ieee` for the P2874 working group (`ieee:wg:p2874`) and the committee
  (`ieee:committee:c/aisc`), with the SWF record holding scheme `swf` and no notation beyond `swf`.
- names: "Spatial Web Working Group", "C/AISC - Artificial Intelligence Standards Committee",
  "Computer Society", in `en`.
- status assignments: `active` until the approval date, then `concluded`-or-`active` "not established";
  the only firm dates are the document's draft date 2023-01-16 and approval 2025-05-29.
- parent: working group → C/AISC committee → Computer Society → IEEE.
- secretariat: not established; IEEE SA holds the operational function.
- members and roles: persons with posts chair, vice-chair, past-chair, secretary, technical-editor,
  plus balloting-group member and standards-board member as participation classes.
- liaison types: SWF ↔ IEEE SA as a `collaboration` between two bodies, which is the relation that
  actually produced the document.
- lifecycle events: PAR/project formation, draft, ballot, approval (2025-05-29), publication.
- source feed: IEEE SA pages for the working group, plus the SWF site for the collaboration statement.

## 9. Open questions
- Does SWF have a board, a technical committee or working groups of its own, and are they published
  anywhere? Not established from the site (checked 2026-12-05).
- Is the IEEE P2874 working group still active after the 2025 approval, or was it disbanded?
- Who owns the six in-development implementation standards (HSML, HSTP, UDG, Federated Governance,
  Domain Architectures, Agent Framework) — SWF, IEEE, or both?
- Should SWF documents be modelled as SWF publications with an IEEE drafting body, or as IEEE
  publications?
- What is the identifier series for future SWF publications, given no SWF document identifier exists?
