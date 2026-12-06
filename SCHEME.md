# Shared scheme for organizational units, third design

This file states the scheme that the per-body research settled. It follows the second design posted on relaton/relaton#661 and changes it where the research showed the earlier design to be wrong or incomplete. One file per body stands beside it; every fact in those files carries its source and the date on which it was checked (2026-12-05), and a fact that could not be established is written as "not established".

## 1. What the research showed

Thirty-two bodies were examined: ISO, IEC, ITU (T and R), IEEE-SA, 3GPP, IETF, CalConnect, IHO, IALA, WMO, CIE, BIPM, JCGM, OIML and OIML-CS, SAC (GB), JISC (JIS), the United Nations and UNECE, BSI, NIST, CSA Group, CEN and CENELEC, OGC, PLATEAU (MLIT), and the smaller consortia for which tastes exist (M3AAWG, the PDF Association, MBxIF, EVS, ELF, Enosema, SWF, DSA, Ribose). Eight findings change the design.

**Parents are a set, not a single value.** CIE's `JTC 08 (D1/D2/D3/D4/D6/D8)` has six parents; BIPM's `CCL-CCTF-WGFS` has two; ITU-R's `JTG 1-6-8-9` has four. A record with one `parent` cannot express any of them.

**The composition of a standing body changes by period while the body keeps its identity.** ITU-T reconstitutes its study groups per study period (2022 to 2024, 2025 to 2028); IALA works to a four-year work programme (2023 to 2027); CIE to a quadrennium; WMO to the period between congresses; BIPM to the four years between a CGPM; a SAC technical committee to a five-year term (每届任期5年) followed by a reappointment (换届). Membership, posts and scope therefore carry validity even where the status never changes.

**Few bodies publish a state, and those that do name it differently.** ISO publishes `Active` and `Suspended` with no dissolution date. IETF publishes nine states and records each transition as an event with an actor and a timestamp. IEC lists `Disbanded`, `Transformed` and `Obsolete` with the decision in a remark. ITU publishes study periods and the lists `Terminated` and `Concluded`. IEEE 802 keeps `Hibernating`, `Disbanded` and `Inactive`. 3GPP publishes `Closed` with the date, the transfer of work and the history of every officer. CEN's register keeps 448 disbanded bodies with a dated note naming the successor and the decision of the Technical Board. OGC's procedures name `persistent`, `inactive` and `disband`. SAC names the stages from 筹建 to 注销. IHO, OIML, JISC, BSI, CSA, NIST and CalConnect publish no state at all.

**Renamings and mergers are stated by the deciding body and are citable.** BIPM: "Its name was changed to Consultative Committee for Time and Frequency (CCTF) by the CIPM in 1997". ITU-T: WTSA-24 consolidated SG 16 and SG 9 into SG 21 for 2025 to 2028. WMO: the eight technical commissions became two by Resolution 7 and Resolution 8 of the eighteenth Congress (2019). IALA: the Council at its 78th session renamed ENAV to DTEC. IEC: "Decision N° 105 taken at the CA of 1999-06-14/15" merged TC 52 into TC 91. CEN: a disbanded body's note cites the BT decision. IETF: `changestategroupevent` for `quic` gives "Group created in state BOF" on 2016-06-10 and "Charter approved, group active" on 2016-10-04.

**Identification falls into three forms.** A reference string with a positional path (`ISO/TC 1/SC 2/WG 3`, `IEC TC 100/TA 15/WG 2`, `ITU-T WP1/15` and `Q2/15`, `OIML TC8/SC1/p12`, `CEN/TC 250/WG 1`, `BSI GEL/20/17`, `SAC/TC 46/SC 4`); an acronym (`HSSC`, `CCTF`, `INFCOM`, `ET-ODQMS`, `quic`, `ARM`, `TC-VCARD`); and a numeric key, which ISO (`45432`), IEC and CEN (`FSP_ORG_ID`), 3GPP (`TSG-WG--R2`) and the IETF datatracker publish. IEC's directives forbid the reuse of a technical committee number after disbandment, and allow the reuse of a subcommittee designation only when the committee is wholly restructured.

**What a body did to a document has more names than the model has functions.** BIPM records the body that adopted an outcome as its author. 3GPP records a working group as `prime`, `other` or `former`. ISO, IEC and CEN record the national body that holds the secretariat. SAC records the proposer (提出单位), the authority in charge (业务指导单位) and the issuer (发布部门). JIS records the drafting organization (原案作成団体). BSI records the international body that a committee mirrors. IETF and ITU record persons as rapporteurs and editors.

**Some kinds are not units of the body at all.** The national committees of ISO, IEC and CIE are member organizations. JISC's 認定産業標準作成機関 and the associations that issue Chinese group standards are organizations with an accreditation that has a validity. NIST's "(Acting)" and "Vacant" are states of a post.

**Our own data is thinner than the bodies publish.** IALA's data carries one committee under three codes, with nothing that says they are one body: `ENAV` in 48 records, `e-NAV` in 37 and `DTEC` in 20. CIE's 1139 records carry no committee field. IEEE carries 326 distinct free-text committee strings. The ITU-T data names eleven study groups and no working party. OIML project groups are lost because the code `TC8/SC1/p12` is split at the slashes and the third part has no home. Four defects in the code were found and filed: relaton/relaton#664 (the CCDS to CCTF boundary is 1999 where BIPM states 1997), relaton/relaton#665 (outcomes of the consultative committees other than CCTF, CGPM and CIPM carry no author), relaton/relaton#666 (the declared IETF areas omit the active `art` and `wit` and list an `apt` that the datatracker has never had) and metanorma/metanorma-itu#914 (the role is written `raporteur`).

## 2. Shared concepts for kinds

Each body's own term is kept as a local kind and mapped to one shared concept. The shared concepts are grouped in families, so that a query can generalize to a family.

| Family | Shared concepts | Duration |
|---|---|---|
| Governance | general-assembly, council, executive-council, governing-board, bureau, technical-management-board, policy-level-committee, standards-board, oversight-committee, secretariat, board, standing-committee, steering-committee, management-group, committee, society | standing |
| Technical bodies | technical-committee, joint-technical-committee, subcommittee, joint-subcommittee, technical-area, project-committee, systems-committee, evaluation-group, standards-committee, workshop, study-group, working-party, question, working-group, standards-working-group, domain-working-group, task-group, expert-team, rapporteur-group, project-team, maintenance-team, project-group, reportership, focus-group, ad-hoc-group, division, area | standing, period-bound or time-bound, by concept |
| Advisory and review | advisory-group, policy-advisory-panel, review-body, architecture-board, advisory-board, forum | standing |
| Coordination | coordination-committee, coordination-group, joint-committee, standards-coordinating-committee | standing |
| Regional | regional-association, regional-commission, regional-group | standing |
| Programmes | program, team, platform, consortium, project, laboratory, office | standing or time-bound |
| Facilities | data-centre, user-facility | standing |

Standing, period-bound and time-bound are the three durations. A technical committee, a council and a consultative committee stand until dissolved. A study group, a working party and a division are reconstituted at each period. A working group, a project committee, a reportership, a focus group and a task group end with their task.

Posts (chair, president, convenor, secretary, executive secretary) are `org:Post`, with a holder and a term, and not units. The thirteen concepts `board`, `standing-committee`, `steering-committee`, `management-group`, `committee`, `society`, `advisory-board`, `division`, `area`, `standards-working-group`, `domain-working-group`, `laboratory` and `office` were added on 2026-12-06, after the first implementation pass found them in the research files; the same addendum lists the local words that are aliases of a concept and the classes of rows that are not units at all (relaton/relaton#661, the comment after the rulings). National bodies and members are `org:Organization` with a member role. An accredited standards developer is an `org:Organization` with an accreditation that carries a validity.

## 3. Shared status, with each body's values

| Shared status | Values it receives |
|---|---|
| proposed | IETF Proposed, BOF; SAC 筹建 (founding) |
| active | ISO Active; IETF Active; OGC persistent; SAC 成立 (established); ITU focus group in operation |
| suspended | ISO Suspended; IEEE 802 Hibernating |
| dormant | IETF Dormant; OGC inactive |
| concluded | IETF Concluded; ITU Terminated, Concluded; IEC Disbanded; IEEE Disbanded; 3GPP Closed; OGC disband; CEN Disbanded; CalConnect closed; SAC 注销 (number cancelled) |
| abandoned | IETF Abandoned, BOF Concluded |
| replaced | IETF Replaced; IEC Transformed, Obsolete; ITU merger; CEN note naming a successor; SAC 注销 on a merger; IALA ENAV to DTEC; BIPM CCDS to CCTF; WMO Cg-18 restructuring |
| unknown | IETF Unknown |

## 4. Changes to the record

The record of the second design gains four attributes and changes one.

- `parent` becomes `parents`, a set of references, each with its own validity. The ancestors of a unit are computed from the set, and a unit with several parents has several paths.
- `identifiers[].notation` keeps the body's notation whole, `TC8/SC1/p12`, and is the identifier; a `path` decomposes it only where the notation is positional. The path never becomes the identity.
- `period` is added to every assignment of a status, a membership, a post or a scope. It names the term of the body in the body's own words, as `2025-2028` for an ITU-T study period or `2023-2027` for an IALA work programme, and it is absent where the body has no terms.
- `accreditation` is added to the organization: the body that accredits, the validity and the instrument.
- `functions` gains the values found in the data: `author` (the body that adopted the document), `prime`, `other` and `former` (3GPP), `secretariat`, `proposer`, `authority`, `issuer` (SAC), `drafting-organization` (JIS), `mirror-of` (BSI), beside `rapporteur` and `editor` for persons.

An event carries `decidedBy` and `decision` wherever the body states them: `CIPM` in 1997, `WTSA-24`, `Cg-18 Resolution 7`, `BT C131/2010`, `SMB Decision N° 105`, `TCC` for a CalConnect committee.

## 5. Example

```yaml
id: https://relaton.org/units/itu-t/sg/21
kind: { scheme: itu-t, concept: study-group, shared: study-group, duration: period-bound }
identifiers:
  - { scheme: itu-t-reference, notation: SG21, valid: { from: "2024" } }
parents:
  - { ref: https://relaton.org/units/itu-t, valid: { from: "2024" } }
names:
  - { language: en, text: Study Group 21, valid: { from: "2024" } }
status:
  - { status: active, period: 2025-2028, valid: { from: "2024" }, source: { feed: "ITU-T study group pages", at: 2026-12-05 } }
events:
  - { type: merger, date: 2024, decidedBy: WTSA-24, predecessors: [SG9, SG16], certainty: stated }
sources:
  - { feed: "Study Group 9 and Study Group 17 history pages", at: 2026-12-05 }
```

The predecessors keep their own records as `concluded`, with the event that names the successor.

## 6. Order of work

1. The vocabularies as versioned schemes with the mappings of Section 2 and Section 3, and the per-body files as their evidence.
2. `Relaton::Org::Unit` in Lutaml with the five changes of Section 4; SHACL, JSON Schema, OWL and the JSON-LD context generated from it.
3. The identifier grammars in pubid, one per scheme, with the positional forms parsed.
4. Parsers in the order of the registers that exist: ISO open data, IETF datatracker, CEN APEX, IEC list, 3GPP, ITU per period, OGC; then the bodies without a register, from their published decisions.
5. The query surface of the second design, with the path query over a set of parents.

## 7. Rulings that remain open

- Whether the per-body files are published in a repository of this organization, and whether it is public.
- Whether a unit with several parents has one record or one record per path.
- Whether a body that publishes no state is recorded as `active` with `certainty: inferred`, or with no status assignment.
- Whether national bodies are held in the same register as the units, or referred to ROR.
