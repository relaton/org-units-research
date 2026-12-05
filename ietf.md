# IETF — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- Datatracker API root and endpoint index: https://datatracker.ietf.org/api/v1/ and
  https://datatracker.ietf.org/api/v1/group/ (checked 2026-12-05).
- Group resource schema: https://datatracker.ietf.org/api/v1/group/group/schema/ (checked 2026-12-05).
- One group record: https://datatracker.ietf.org/api/v1/group/group/?acronym=quic&format=json
  (checked 2026-12-05).
- Type vocabulary: https://datatracker.ietf.org/api/v1/name/grouptypename/ and state vocabulary:
  https://datatracker.ietf.org/api/v1/name/groupstatename/ (checked 2026-12-05).
- Role vocabulary: https://datatracker.ietf.org/api/v1/name/rolename/ (checked 2026-12-05).
- Events: https://datatracker.ietf.org/api/v1/group/changestategroupevent/?group=2161 (2026-12-05).
- Human page: https://datatracker.ietf.org/wg/quic/about/ (checked 2026-12-05).
- Local code: /Users/mulgogi/src/relaton/relaton/lib/relaton/ietf/ext.rb,
  /Users/mulgogi/src/relaton/relaton/lib/relaton/bib/converter/bibxml/from_rfcxml.rb,
  /Users/mulgogi/src/mn/metanorma-ietf/lib/metanorma/ietf/front.rb,
  /Users/mulgogi/src/mn/metanorma-ietf-data/lib/ietf/data/importer/group.rb (read 2026-12-05).

## 2. Kinds of units
The datatracker publishes 26 group types at `/api/v1/name/grouptypename/` (checked 2026-12-05); the
record counts below are from `?type=<slug>` queries on the same date.

| The SDO's own term (slug) | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Working Group (wg) | working-group | standing, charter-scoped | area | 1128 records |
| Research Group (rg) | working-group (research) | standing, charter-scoped | irtf | 40 records |
| Research Area Group (rag) | area (research) | standing | irtf | 2 records |
| Area (area) | area | standing | iesg | 17 records, 7 active |
| Area Group (ag) | area open meeting | standing | area | 14 records, e.g. tsvarea concluded |
| Directorate (dir) | review-body | standing | area | 11 records |
| Directorate (with reviews) (review) | review-team | standing | area | 15 records |
| Program (program) | program | time-bound | iab | 14 records |
| IAB ASG (iabasg) | advisory-group | standing | iab | 10 records |
| Team (team) | team | standing | area, iab | 54 records |
| Ad Hoc (adhoc), IAB Workshop (iabworkshop) | ad-hoc-group | time-bound | iab | 0 records today |
| Nomcom (nomcom) | nominating-committee | time-bound, one year | ietf | 35 records |
| IETF (ietf) | the SDO itself / root | standing | none | 4 records, incl. `iesg`, `iab`, `secretariat` |
| IESG (iesg) | steering-committee | standing | none used | 0 records of this type |
| IAB (iab) | board | standing | none used | 0 records of this type |
| IRTF (irtf) | research-task-force | standing | none | 2 records |
| IANA (iana) | registry-operator | standing | none | 1 record |
| Administrative Group (adm) | secretariat / trust | standing | none | 6 records, incl. `ietf-trust` |
| RFC Editor Group (rfcedtyp) | editor-function | standing | none | 3 records |
| Independent Stream Editor (ise), Editorial Stream WG (edwg), Editorial Stream Approval Group (edappr) | stream-governance | standing | none | 1 record each |
| Standards organization (sdo) | external-body | standing | none | 247 records |
| ISOC (isoc), Individual (individ) | external-body | standing | none | 3 and 1 records |

Type assignment is not one-to-one with the acronym: group 2 has acronym `iesg` but `type=ietf`, and the
IAB record (group 7) also carries `type=ietf` (checked 2026-12-05).

## 3. Hierarchy and identification
`parent` is a single self-referencing relation; there is no multi-parent and no depth limit. The
verified chains are `ietf` (id 1, parent null) → `iesg` (id 2) → area (`gen`, `ops`, `art`, `sec`,
`rtg`, `int`, `wit`) → working group, so a working group sits at depth 4; `ietf` → `iab` (id 7) →
program / IAB ASG at depth 3; `irtf` (id 3, parent null) → research group at depth 2 (all checked
2026-12-05). Review teams and directorates hang off an area: `httpdir` (type `review`) has parent
2412 = `wit`.

Identifiers: the primary key is the integer `id` (quic = 2161) and the secondary unique key is the
lowercase `acronym` (`quic`), with `resource_uri` `/api/v1/group/group/2161/`. Canonical human URIs
follow `https://datatracker.ietf.org/<type>/<acronym>/about/`, e.g. `https://datatracker.ietf.org/wg/quic/about/`
(checked 2026-12-05). The register is complete for IETF/IRTF/IAB activity: 1614 group records in total
(checked 2026-12-05). No ROR, ISNI or other external identifier is carried — not established.

## 4. Lifecycle
States (the datatracker's own words at `/api/v1/name/groupstatename/`, checked 2026-12-05), with the
number of groups in each state on that date: Active 471, Concluded 821, BOF Concluded 271, Replaced
20, Abandoned 18, BOF 5, Proposed 2, Unknown 6, Dormant 0.

- BOF → Proposed → Active is the chartering path; BOF → BOF Concluded and Proposed → Abandoned are
  the failures; Active → Dormant → Concluded and Active → Replaced are the ends.
- Transitions are recorded as events with an actor and a timestamp:
  `changestategroupevent` for `quic` gives "Group created in state BOF" 2016-06-10T16:06:03Z,
  "State changed to Proposed from BOF" 2016-08-22T14:50:28Z, and "Charter approved, group active"
  2016-10-04T16:35:07Z (checked 2026-12-05).
- `groupstatetransitions` is NOT the group state machine: all 12 rows reference document states of
  `draft-stream-ietf` type (`wg-doc`, `wg-lc`, `parked`, …) (checked 2026-12-05). A published
  group-state transition table: not established.
- A replaced unit keeps its record and acronym; the successor appears only in a `closing_note` event
  ("Replaced by OARH: https://datatracker.ietf.org/wg/oarh/about/" on `ohttp`, 2021-10-11) — there is
  no successor field (checked 2026-12-05).
- Charter approval dates are not a field of the group resource; the group page shows the charter
  document (`charter-ietf-quic-04`) with an "Approved" badge, and the date lives in the event log
  (checked 2026-12-05). Dormant exists as a state but is currently unused.

## 5. Functions a unit has for a document
The datatracker links a document to exactly one group (`/api/v1/doc/document/charter-ietf-quic/`
returns `"group": "/api/v1/group/group/2161/"`, checked 2026-12-05) and separates the stream in
`ext`. Functions the datatracker names: the chartered group that authors the draft (group plus
`stream` IETF/IRTF/IAB/Independent/Editorial/Legacy), the area directorate or review team that
reviews it, the IESG that approves publication, and the RFC Editor that publishes. Document state
(`draft-stream-ietf`: wg-doc, wg-lc, waiting-for-implementation, sub-pub) encodes the stage at which
the unit last acted (checked 2026-12-05). Secretariat, liaison and delegacy functions are carried as
roles on groups, not as document functions.

## 6. Membership and posts
Working groups have open membership: no member list is published, only a mailing list
(`quic@ietf.org`), archive and subscription URL (checked 2026-12-05). Posts come from
`/api/v1/name/rolename/` — 36 slugs (checked 2026-12-05), including chair, ad (Area Director),
secr (Secretary), delegate, techadv (Tech Advisor), liaiman (Liaison Manager), reviewer, member,
editor, lead, auth (Authorized Individual), exofficio, advisor, matman, recman, liaison, atlarge.
Roles are per group and per person with an e-mail address: `quic` carries two `chair` roles and one
`ad` role (checked 2026-12-05); the IESG record (group 2) carries 14 `ad`, 3 `delegate`, 2 `liaison`
and 1 `chair` (checked 2026-12-05). Role validity: `rolehistory` exists as an endpoint; per-role
validity dates on the current record: not established.

## 7. What we hold today
- `/Users/mulgogi/src/relaton/relaton/lib/relaton/bib/converter/bibxml/from_rfcxml.rb:355-370`
  turns each RFC `<workgroup>` into a contributor with `role type="author"` plus
  `description="committee"` and a `subdivision type="workgroup"` holding the WG **name** — no acronym,
  no identifier, no parent, no area.
- `/Users/mulgogi/src/relaton/relaton/lib/relaton/ietf/ext.rb:8-11` enumerates `area` as
  `apt gen int ops rtg sec tsv` plus the long forms, and `stream`. The list is stale: `apt` matches no
  group (0 records) and `art` and `wit` are missing although both are active areas (checked 2026-12-05).
- `/Users/mulgogi/src/mn/metanorma-ietf/lib/metanorma/ietf/front.rb:118-128` emits
  `editorialgroup/committee` from `:workgroup:` and one `ext/area` element per `:area:` value.
- `/Users/mulgogi/src/mn/metanorma-ietf-data/lib/ietf/data/importer/group.rb` already models a unit
  record (abbreviation, name, organization ietf|irtf, type wg|rg|area|team|program|dir|ag|bof,
  status active|concluded|bof|proposed, area, chairs, mailing list, charter_url, concluded_date) and
  `groups.yaml` holds 251 scraped records — a subset of the 1614 the datatracker publishes.
- Missing everywhere: state vocabulary beyond four values, parent reference, role/post records,
  lifecycle events with dates, directorates, teams, IAB and IESG as units, and any identifier scheme.

## 8. Proposal for the relaton org-unit record
- kind: map the 26 datatracker slugs to the shared vocabulary and keep the slug as the SDO-specific
  label; `ietf:wg:quic`, `ietf:rg:cfrg`, `ietf:area:wit`, `ietf:dir:dnsdir`, `ietf:team:systers`,
  `ietf:program:stackevo`, plus `ietf:body:iesg`, `ietf:body:iab`, `ietf:body:iana`.
- identifiers: scheme `datatracker`, notation the integer `id` (2161) as the stable key, and scheme
  `acronym`, notation `quic`, unique only within the register; add the canonical URI
  `https://datatracker.ietf.org/wg/quic/about/` as `org:identifier`.
- names: `name` ("QUIC") in `en`, plus the long form used by the datatracker in `description`.
- status assignments: one assignment per `changestategroupevent`, with `validity` from the event
  timestamp and the state slug; keep Abandoned, BOF, BOF Concluded, Dormant, Replaced and Unknown as
  first-class shared statuses.
- parent: one `org:subOrganizationOf` from the `parent` field; resolve to the record, not the URI.
- secretariat: the `secretariat` group record (name "Application Administrators", type `ietf`).
- members and roles: `org:Membership` with `org:role` taken from the 36 role slugs, person reference
  from the `person` field, and the group-scoped e-mail.
- liaison types: `sdo` (247 records) as external organization, and the `liaison`, `liaiman`,
  `liaison_contact` role slugs as the liaison roles.
- lifecycle events: `changed_state`, `info_changed`, `closing_note` (which carries the successor for
  Replaced units) and `milestone` events, each with actor and timestamp.
- source feed: `/api/v1/group/group/` paged, with `/api/v1/group/role/`, `/api/v1/group/groupevent/`
  and `/api/v1/group/groupmilestone/` per group.

## 9. Open questions
- Who decides each transition in the datatracker (the `by` field records the operator, not the
  deciding body, e.g. the IESG or the IAB) — not established from the API.
- Whether charter approval dates can be sourced from the API at all, or only from charter documents.
- Whether `Dormant` is still an intended state, given zero groups carry it (checked 2026-12-05).
- Whether the IETF NOC is a unit: acronym `noc` returns 0 records and
  https://www.ietf.org/about/noc/ is 404 (checked 2026-12-05) — "not established".
- Which record types may mint `ietf:` identifiers without overloading the acronym namespace.
