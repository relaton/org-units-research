# ISO — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- ISO Open Data feed, `iso_technical_committees.jsonl`, 810 records, downloaded 2026-12-05 from https://isopublicstorageprod.blob.core.windows.net/opendata/_latest/iso_technical_committees/json/iso_technical_committees.jsonl (local copy `/tmp/org-units/work/iso_tc.jsonl`, 2,136,618 bytes).
- ISO committee pages `https://www.iso.org/technical-committees.html` and `https://www.iso.org/committee/45050.html` — both returned a Cloudflare JavaScript challenge on 2026-12-05, so no HTML register was readable; only the feed was inspected.
- Local code: `~/src/relaton/relaton-iso/lib/relaton_iso/scrapper.rb` (`fetch_workgroup`, lines 323–343), `~/src/mn/metanorma-iso/lib/isodoc/iso/metadata.rb` (lines 160–240), `~/src/mn/metanorma-iso/lib/metanorma/iso/front_contributor.rb` and `cleanup.rb` (lines 149–160), `~/src/mn/mn-samples-iso/sources/directives/part2/document.adoc` (lines 16–23).

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Technical committee (`ISO/TC n`) | technical-committee | standing | none (root) | 270 records in the feed |
| Subcommittee (`ISO/TC n/SC m`) | subcommittee | standing | TC, JTC | 501 records |
| Joint technical committee (`ISO/IEC JTC n`, `IEC/ISO JTC n`) | joint-technical-committee | standing | none (root) | 4 records; two parent orders both occur |
| Joint subcommittee (`IEC/ISO JTC 3/JSC 3A`) | joint-subcommittee | standing | JTC | 1 record; the only `JSC` shape in the feed |
| Project committee (`ISO/PC n`) | project-committee | time-bound (dissolved at deliverable) | none (root) | 3 records: ISO/PC 245, ISO/PC 335, ISO/PC 343 |
| Joint systems committee (`IEC/ISO JSyC BDC`, `IEC/ISO JSyC Metaverse`) | joint-systems-committee | standing | none (root) | 2 records; IEC holds the secretariat administratively |
| Working group (`…/WG n`) | working-group | time-bound | SC, TC | **absent from the feed** — see §3 |
| Technical Management Board (`iso-tmb`) | policy-level-committee | standing | none | not in the feed; named "Technical Management Board - groups" in `mn-samples-iso/site/documents/guide/document.xml` |
| Policy level committees (CAB, CASCO, COPOLCO, DEVCO) | policy-level-committee | standing | none | CASCO/COPOLCO/DEVCO/CAB not established from the feed |

Kind is carried only implicitly, in the grammar of `reference` (§3); there is no `type` field.

## 3. Hierarchy and identification
- `id` is an opaque integer: `ISO/TC 1` is `45432`, `ISO/IEC JTC 1` is `45020`, `ISO/IEC JTC 1/SC 6` is `45072`, `ISO/PC 245` is `562919`, `IEC/ISO JTC 3/JSC 3A` is `12010875`. The integer carries no structure and is not derivable from the reference.
- `reference` is the human notation: `ISO/TC 1`, `ISO/IEC JTC 1/SC 6`, `ISO/PC 245`, `IEC/ISO JTC 3/JSC 3A`, `IEC/ISO JSyC BDC`.
- `parentId` / `childrenId` give one level only: 279 roots, 531 children, 702 records with `childrenId: null`, 108 with a list. All 531 parents resolve inside the feed (0 dangling).
- Depth observed is 0–1 (TC → SC). Deeper chains exist in principle (SC → WG) but are not published.
- `sortKey` duplicates `reference`. `title` and `scope` both carry `en` and `fr` (scope as HTML).
- No canonical URI is published in the feed; `https://www.iso.org/committee/<id>.html` is the evident web pattern but the page could not be read on 2026-12-05 (Cloudflare challenge), so the pattern is **not established**.
- Completeness: 810 records = 270 `ISO/TC n`, 501 `ISO/TC n/SC m`, 29 `ISO/IEC JTC n/SC m`, 3 `ISO/IEC JTC n`, 3 `ISO/PC n`, 1 `IEC/ISO JTC n`, 1 `IEC/ISO JTC n/JSC nA`, 2 JSyC. Working groups, the Technical Management Board, the policy level committees and every dissolved unit are missing.

## 4. Lifecycle
- `status` has exactly two values in the feed: `Active` (793) and `Suspended` (17). No `Dissolved`, no `Proposed`, no `Abandoned`, no `Merged` value exists.
- `creationDate` is present on all 810 records and ranges from `1947-01-01` to `2026-11-09`. Many early records carry a round `1947-01-01`, so precision varies.
- **No dissolution date and no status-change date is published.** A unit that stops being Active either becomes `Suspended` (still listed) or disappears from the feed entirely.
- The 17 `Suspended` units on 2026-12-05 are ISO/TC 18, 19, 74, 77, 191, 222, 290 and ISO/TC 48/SC 4, 72/SC 3, 72/SC 4, 89/SC 1, 89/SC 2, 114/SC 1, 114/SC 7, 114/SC 11, 114/SC 12, 131/SC 2.
- Who decides transitions, and whether dissolved units stay in the register: **not established** from the feed. A merger leaves no `successor`/`predecessor` pointer.

## 5. Functions a unit has for a document
- Author (the committee that prepared the document): role `author` with `role/description = "committee"` — `mn-samples-iso/site/documents/guide/document.xml` and `lib/isodoc/iso/metadata.rb` line 183.
- Authorizer (the committee that approved it): role `authorizer`, same description (`metadata.rb`, `editorialgroup`, line 222).
- Secretariat: a separate contributor with `role/description = "secretariat"`, carrying an `organization/subdivision[@type = 'Secretariat']` (`metadata.rb` line 232; `front_contributor.rb` line 26). In the feed, `secretariat` is `{id, acronym}` of a national body, e.g. `{id: 1619, acronym: "SCC"}` for IEC/ISO JSyC BDC and `{id: 1663, acronym: "KATS"}` for IEC/ISO JSyC Metaverse.
- Publisher: ISO (or ISO/IEC) as `publisher`.
- Liaison: the feed carries `committeeLiaisons` (targets by committee `id` and `reference`, e.g. `{"id": 54960, "reference": "ISO/TC 215"}`) and `organizationLiaisons`, but **no liaison category** (the A–D classes are not in the feed).

## 6. Membership and posts
- `pMembers` (participating, voting) and `oMembers` (observers) are arrays of national bodies as `{id, acronym}`, e.g. `pMembers: [{"id": 1619, "acronym": "SCC"}]`; `oMembers` is `null` for several records. `null` and `[]` are both used, so absence is ambiguous.
- No member validity dates, no chairs, no conveners, no secretaries of committees are published. Only the `secretariat` national body is given, with no validity.

## 7. What we hold today
- `relaton-iso/lib/relaton_iso/scrapper.rb#fetch_workgroup` scrapes one `RelatonBib::WorkGroup` per document with `name`, `identifier` (the full text), `type` (`"TC"` or the letters matched by `/^[A-Z]+/`) and `number` (the first integer). It never parses a parent chain, so `ISO/TC 1/SC 2` collapses into one group and the SC number is lost when the TC number comes first.
- `metanorma-iso` attributes: `:technical-committee-number:`, `:technical-committee:`, `:subcommittee-number:`, `:subcommittee:`, `:workgroup-type:`, `:workgroup-number:`, `:workgroup:`, `:secretariat:`, plus `:technical-committee-agency[-abbr]:`-shaped agency attributes (`front_contributor.rb#committee_org_prep_agency`).
- `isodoc/iso/metadata.rb` reads the modern shape: `contributor[role/@type='author']` + `role/description='committee'` + `organization/subdivision[@type='Technical committee'|'Subcommittee'|'Workgroup']` with `identifier[@type='full']`.
- `cleanup.rb#editorial_group_types` writes `@subtype` `TC`/`SC`/`WG` onto `subdivision`.
- Missing: no TC register is held at all; no status, no dates, no membership, no liaisons, no secretariat history; WGs exist only as free text on a document.

## 8. Proposal for the relaton org-unit record
- `kind`: `{scheme: iso, concept: tc|sc|jtc|jsc|pc|jsyc|wg|tmb|policy-committee, shared: technical-committee|subcommittee|joint-technical-committee|joint-subcommittee| project-committee|joint-systems-committee|working-group|policy-level-committee, duration: standing|time-bound}`. PC and WG are time-bound; all others standing.
- `identifiers`: scheme `iso-reference` (`ISO/IEC JTC 1/SC 6`), scheme `iso-id` (`"10320021"`), plus `sortKey` as a non-canonical sort label.
- `names`: `en` and `fr` from `title`; `scope` as a separate `rel:scope` with language.
- `status`: `active` and `suspended` only, each with `valid.from = null` (no date is published) and `source: {feed: iso-open-data, at: "2026-12-05"}`. A third value `dissolved` is inferred, never stated: record it only when a snapshot drops a unit, with `certainty: inferred` and the snapshot pair as evidence.
- `parent`: from `parentId`, one interval with no end. `childrenId` is a cache, not authority.
- `secretariat`: an organization reference resolved through the national-body `id`; validity not published, so `valid` stays open and `source` names the snapshot.
- `members`: `p-member` and `o-member` from `pMembers`/`oMembers`, validity open, and normalize `null` to an explicit empty list so absence is not ambiguous.
- `liaisons`: `committeeLiaisons` → `rel:Liaison` with `rel:liaisonType = unspecified` (the A–D category is not in the feed); `organizationLiaisons` likewise.
- `events`: `formation` dated from `creationDate`, `certainty: stated`. No other event is stated.
- Source feed: `iso-open-data`, snapshot at, SHA-256 of the file, record count.

## 9. Open questions
- Is there a canonical URI per committee, and is `https://www.iso.org/committee/<id>.html` it?
- Where is the working-group register, and what is the canonical WG notation (`…/SC 4/WG 12` is the shape used inside the ISO/TC 184/SC 4 STEPmod repository, e.g. `WG12-CR_1` in `~/src/mn/iso-10303-stepmod-wg12/readme.md`; the canonical form is not established)?
- Does ISO publish dissolution and merger decisions anywhere machine-readable (TMB resolutions)?
- Are `oMembers: null` and `oMembers: []` the same fact?
- Which liaison categories (A–D) apply, and from which register do they come?
- Are the policy level committees (CASCO, COPOLCO, DEVCO, CAB) in scope of the same record type?
