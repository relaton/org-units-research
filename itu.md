# ITU (ITU-T and ITU-R) — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

All web sources below were checked on 2026-12-05 unless another date is quoted from the page itself.

## 1. Sources consulted
- ITU-T Study Groups, Study Period 2025-2028 (active, terminated, previous periods): https://www.itu.int/en/ITU-T/studygroups/Pages/default.aspx
- ITU-T Study Groups, Study Period 2022-2024: https://www.itu.int/en/ITU-T/studygroups/2022-2024/Pages/default.aspx
- ITU-T Groups (definitions of TSAG, Study Groups, Regional Groups, Focus Groups, JCAs, IRGs, SCV, CTO Group, IPR Ad hoc Group, Concluded Groups): https://www.itu.int/en/ITU-T/groups/Pages/default.aspx
- ITU-T Focus Groups (ITU-T A.7, current and completed groups): https://www.itu.int/en/ITU-T/focusgroups/Pages/default.aspx
- ITU-T SG15 pages: https://www.itu.int/en/ITU-T/studygroups/2025-2028/15/Pages/default.aspx, .../mandate.aspx; ITU-T lists application keyed by Group and Period: https://www.itu.int/net4/ITU-T/lists/sgstructure.aspx?Group=15&Period=18, .../mgmt.aspx?Group=15&Period=18, .../loqr.aspx?Group=15&Period=18
- ITU-T SG9 legacy page (WTSA-24 consolidation statement): https://www.itu.int/en/ITU-T/studygroups/2022-2024/09/Pages/default.aspx
- ITU-T SG17 "Short history of Study Group 17": https://www.itu.int/en/ITU-T/studygroups/2025-2028/17/Pages/history.aspx
- ITU-R Study Groups (2023-2027 study period): https://www.itu.int/en/ITU-R/study-groups/Pages/default.aspx; Disbanded Groups: https://www.itu.int/en/ITU-R/study-groups/Pages/Disbanded-Groups.aspx
- Resolution ITU-R 4 publication page (version status): https://www.itu.int/pub/R-RES-R.4/en
- Local code: /Users/mulgogi/src/relaton/relaton-itu/lib/relaton_itu/editorial_group.rb, itu_group.rb, recommendation_parser.rb, scrapper.rb, xml_parser.rb, data_parser_r.rb
- Local data: /Users/mulgogi/src/relaton/relaton-data-itu/data (21,703 records) and /Users/mulgogi/src/relaton/relaton-data-itu-r/data (5,425 records), counted with rg
- Local flavour: /Users/mulgogi/src/mn/metanorma-itu/lib/metanorma/itu/front_contrib.rb, front.rb, front_id.rb; spec/metanorma/base_spec.rb

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Study Group (SG), ITU-T and ITU-R | study group | standing, reconstituted per study period | ITU-T (WTSA); ITU-R (Radiocommunication Assembly, per Resolution ITU-R 4) | ITU-T 2025-2028: SG2, 3, 5, 11, 12, 13, 15, 17, 20, 21; ITU-R: SG 1, 3, 4, 5, 6, 7 |
| Working Party (WP), e.g. WP1/15, WP 5D | working party | standing within a study period | SG | ITU-T SG15: WP1/15, WP2/15, WP3/15; ITU-R WPs 1A, 1B, 1C, 3J, 3K, 3L, 3M, 4A, 4B, 4C, 5A, 5B, 5C, 5D, 6A, 6B, 6C, 7A, 7B, 7C, 7D |
| Question (Q), e.g. Q2/15 | work question | time-bound (per study period) | WP / SG | Structure list marks continuations: "Q3/15 … Continuation of Q1/15 and Q3/15" |
| Rapporteur group | rapporteur group | time-bound | Question / WP | "Rapporteur group meetings" page; not enumerated on fetched pages |
| Telecommunication Standardization Advisory Group (TSAG) | advisory group | standing | ITU-T | "acts as an advisory body to the TSB Director"; has its own WP ("Documents for WP2/TSAG") |
| Regional Group | regional group | standing | SG | "Within ITU-T Study Groups, regional groups aim to ensure…" |
| Focus Group (FG) | focus group | time-bound | SG | "follow ITU-T A.7 … usually short-lived"; "established by ITU-T SG5 in October 2026"; completed list published |
| Joint Coordination Activity (JCA) | coordination group | standing or time-bound (not established) | ITU-T with ITU-R and ITU-D | "coordinate standardization work across ITU-T Study Groups" |
| Intersector Rapporteur Group (IRG) | rapporteur group (cross-sector) | not established | ITU-R, ITU-T, ITU-D | "IRGs (WTSA-12 Res.18) study cross-sector topics" |
| Standardization Committee for Vocabulary (SCV); ITU-R Coordination Committee for Vocabulary (CCV) | vocabulary committee | standing | ITU-T; ITU-R | ITU-R page lists CCV Chair and Vice-Chairs |
| Conference Preparatory Meeting (CPM); Chairs and Vice-Chairs Meeting (CVC) | conference preparatory group; chairs meeting | time-bound (WRC cycle); not established | ITU-R | ITU-R related groups |
| Task Group (TG), e.g. TG 1/5; Joint Task Group (JTG), e.g. JTG 1-6-8-9 | task group; joint task group | time-bound | SG; several SGs | Only on the ITU-R Disbanded Groups page |
| World Telecommunication Standardization Assembly (WTSA); Radiocommunication Assembly (RA); World Radiocommunication Conference (WRC) | assembly; conference | standing body, episodic meetings | ITU-T; ITU-R | WTSA-24 consolidated SG9 and SG16; "RA-23 (Dubai) confirmed 'IMT-2030'" |
| Radiocommunication Advisory Group (RAG); Radio Regulations Board (RRB) | advisory group; board | standing | ITU-R | Linked from the ITU-R page |
| TSB (Telecommunication Standardization Bureau), BR, BDT | secretariat (bureau) | standing | ITU | relaton `bureau` values T, D, R |

## 3. Hierarchy and identification
- ITU-T chain: SG → WP → Question → Rapporteur group (SG15 structure page: WP1/15 contains Q2/15, Q3/15, Q4/15; WP2/15 contains Q5/15 to Q8/15; WP3/15 contains Q10/15 to Q12/15). Depth three to four. Focus groups and regional groups hang directly under an SG; JCA and IRG hang under ITU-T with cross-sector participation.
- ITU-R chain: SG → WP → TG or JTG (Disbanded Groups page: "Task Group 1/5 (TG 1/5)" under Study Group 1; "Joint Task Group 1-6-8-9"). Depth three.
- Reference notation copied from pages: "ITU-T SG15", "SG15", "WP1/15", "Q2/15", "TSAG", "FG-AIEnergy", "FG-AINN"; "Study Group 5 (SG 5)", "Working Party 5D" / "WP 5D", "TG 1/5", "JTG 1-6-8-9", "CCV", "CPM", "CVC", "RAG", "RRB".
- Period is part of identity: ITU-T publishes "Study Period 2025-2028" (Period=18 in the lists application), "2022-2024", "2017-2021", "2013-2016", "2009-2012", "2005-2008", "2001-2004", "1997-2000"; ITU-R announces outputs "2023-2027 study period" and its leadership query carries `studyperiod=M-00000291`.
- URI patterns: SG page `https://www.itu.int/en/ITU-T/studygroups/<period>/<sg>/Pages/default.aspx`; lists `https://www.itu.int/net4/ITU-T/lists/{sgstructure,mgmt,loqr,representatives,editors}.aspx?Group=<sg>&Period=<n>`; ITU-R short links `https://www.itu.int/go/ITU-R/sg5`, `/go/ITU-R/ra`, `/go/ITU-R/rag`, `/go/ITU-R/wrc`, `/go/ITU-R/ccv`.
- Register completeness: SG, WP and Question structures are published per period; rapporteur groups are not enumerated on the fetched pages (not established).
- Our data: 16,278 ITU-T records, 15,092 with a subdivision, 11 distinct names ("ITU-T Study Group 15", "… 21", "… 11", "… 2", "… 17", "… 13", "… 12", "… 5", "… 3", "… 20", "Telecommunication Standardization Advisory Group"); 4,213 ITU-R records in relaton-data-itu and 5,425 in relaton-data-itu-r carry no unit at all.

## 4. Lifecycle
- ITU-T states in its own words: current SGs listed per study period; "Terminated Study Groups" (Study Group 4, 6, 7, 8, 9, 10, 16, 19, SSG); "Concluded Groups"; Focus Groups "in operation since 2026-10" versus "Focus Groups that completed their activities".
- Mergers are stated with the deciding body and the period: "WTSA-24 consolidated ITU-T SG16 with ITU-T SG9 into new ITU-T SG21 for the study period 2025-2028" (SG9 page); "In 2001, TSAG agreed to merge Study Groups 7 and 10 to form Study Group 17 (7 + 10 = 17). The chairs of the two Study Groups became co-chairs…" (SG17 history); "WTSA-08 changed the title of Study Group 17 to Security"; "A major change was made at WTSA-04 when the remaining work on data networks was transferred to ITU-T Study Group 13".
- Transition dates: published per period (years) and per officer (dates); the exact date a termination took effect is not published on the fetched pages (not established).
- ITU-R states: "Disbanded Groups" page lists SG 8, SG 9, SG 10, SG 11, "Study Group 2 (Former Study Group 12)", WPs, TGs, JTGs and the "Special Committee on Regulatory/Procedural Matters (SC)", without dates; Resolution ITU-R 4 has versions "Res.4-9 (2023) In force (Main)" and Res.4-8 (2019) back to Res.4-4 (2003) "Superseded".
- Who decides: WTSA for the ITU-T study-group structure (SG9 page); TSAG for the 2001 merger (SG17 history); an SG establishes its focus groups (focus group page). The ITU-R deciding body for SG structure is the Radiocommunication Assembly through Resolution ITU-R 4 (page title and version list; the resolution text was not retrievable).
- Dissolved units remain published: terminated SG lists, previous-period pages, the SG9 and SG17 history pages, and the ITU-R Disbanded Groups page.

## 5. Functions a unit has for a document
- Relaton: the SG is a contributor with role "author" and description "committee", organization "International Telecommunication Union", subdivision name "ITU-T Study Group 17", `type="technical-committee"`, `subtype="study-group"`; publisher "International Telecommunication Union"; `ext/editorialgroup/bureau` T, D or R (editorial_group.rb `BUREAUS`).
- ITU's own terms: SG15 "is responsible in ITU-T for the development of standards for…" (mandate page); "Lead study group roles: Lead study group on access network transport, … home networking, … optical technology" (cross-SG lead function); "Recommendations under the SG15 responsability (Resolution 2 Annex C)"; Questions "under study" with named "Rapporteur" and "Associate rapporteur"; per-SG "Editors" list; "Rapporteurs" are also named per Question in the loqr list.
- ITU-R: Study Groups "develop the technical bases for decisions taken at World Radiocommunication Conferences and develop global standards (Recommendations), Reports and Handbooks"; liaison rule "Resolution ITU-R 9".
- Document status "In force" versus "Withdrawal" is read from the ITU API (recommendation_parser.rb); it is a document state, not a unit state.
- metanorma-itu emits a person with `:role: rapporteur` as `<role type="editor">raporteur</role>` (front.rb line 159, misspelt).

## 6. Membership and posts
- ITU-T membership: "representatives of the ITU-T membership develop Recommendations" (SG page); member categories (Member States, Sector Members, Associates) are not named on the fetched pages (not established). Focus Groups are "open to organizations outside ITU's membership".
- ITU-R membership: "More than 5 000 specialists, from administrations, the telecommunications industry as a whole and academic organizations throughout the world".
- Posts published with names and affiliations: ITU-T SG15 management team lists "Chair" (Glenn Parsons, Ericsson Canada) and "Vice-chair" entries with employer and contact; Question lists name "Rapporteur" and "Associate rapporteur" with affiliation; ITU-R leadership roles are "Chair", "Vice-Chair", "Acting Chair", "Acting Vice-Chair" for "ITU-R Study Group 1 … 7", "ITU-R Working Party 1A … 7D", the CPM and the CCV.
- Validity: ITU-R leadership is selected per study period (`studyperiod` parameter); ITU-T rosters are per period (`Period=18`); the SG17 history page tabulates "Study Period / Designation / Name / Chair / Vice-chairs / Number of Questions" from 1969-1972 onward, with officer dates such as "2001-16/9/2001".
- Member lists with validity per SG: not established from the fetched pages.

## 7. What we hold today
- relaton-itu `EditorialGroup` (editorial_group.rb): `bureau` in %w[T D R], `group`, `subgroup`, `workgroup`, each an `ItuGroup` with `type` in %w[tsag study-group work-group], `name`, `acronym` and a `Period` (start, finish years). Its `to_xml` serializes `group` into the `subgroup` and `workgroup` elements (lines 41-42), so a nested chain cannot round-trip.
- `recommendation_parser.rb#fetch_workgroup` fills only `group` from the ITU API field `sg`; the type is inferred from the name ("Study Group" → study-group, "Telecommunication Standardization Advisory Group" → tsag, else work-group); no period, no parent, no working party.
- `data_parser_r.rb` (ITU-R) parses no committee; `scrapper.rb` writes publisher ITU.
- The v1.5.6 data therefore holds "ITU-T Study Group 15" with `subtype="study-group"` and nothing below; ITU-R records have no unit.
- metanorma-itu attributes: `bureau`, `group`, `group-type`, `group-acronym`, `group-year-start`, `group-year-end`, `subgroup*`, `workgroup*` (front_contrib.rb `metadata_committee_types` = bureau, sector, group, subgroup, workgroup); emitted as subdivisions "Bureau", "Group" (subtype study-group, identifier SG17), "Subgroup", "Workgroup" under role "author"/description "committee" (base_spec.rb lines 1249-1360). `group-year-start` defaults to the current biennium and `group-year-end` to start+2, feeding `ext/studyperiod` (front.rb lines 78-82, 166-171).
- Missing: WP and Question levels, period on the unit, rapporteur as a post, terminated status, ITU-R SG and WP for Recommendations.

## 8. Proposal for the relaton org-unit record
- kind: study-group, working-party, question, rapporteur-group, regional-group, focus-group, advisory-group (TSAG, RAG), coordination-group (JCA, IRG), vocabulary-committee (SCV, CCV), conference-preparatory-group (CPM, CVC), task-group, joint-task-group, assembly (WTSA, RA), conference (WRC), board (RRB), secretariat (TSB, BR, BDT). Standing: SG, WP, TSAG, boards; time-bound: Question, FG, TG, JTG, CPM.
- identifiers: scheme `itu-t-sg` ("SG15"), `itu-t-wp` ("WP1/15"), `itu-t-q` ("Q2/15"), `itu-r-sg` ("SG 5"), `itu-r-wp` ("WP 5D"), `itu-r-tg` ("TG 1/5"), `itu-r-jtg` ("JTG 1-6-8-9"), `itu-fg` ("FG-AIEnergy"); acronym fields "SG", "TSAG", "RAG", "RRB".
- names: English titles ("SG15 - Transport, access & home"; "RAN" style abbreviations do not apply); French and other UN languages exist on ITU pages but were not retrieved (not established).
- status with validity: active within a study period (valid from and to the period years); terminated (valid to the last period listed); concluded (focus groups, with the "completed" list); disbanded (ITU-R).
- parent: SG → WP → Question; FG → establishing SG (with the establishing month); JCA and IRG → ITU.
- secretariat: TSB (ITU-T), BR (ITU-R); members and roles: Chair, Vice-chair, Acting Chair, Acting Vice-Chair, Rapporteur, Associate rapporteur, Editor, each with elected or appointed date, term end or "(current)", and affiliation (employer).
- liaison types: ITU-T A.x liaisons to other bodies (for example IEEE 802 "Liaison statements from ITU-T SG15 to IEEE 802 LMSC - SG15-LS22") and Resolution ITU-R 9 collaboration; the type vocabulary is not established.
- lifecycle events: period constitution (WTSA year), merger (SG9 + SG16 → SG21, 2024; SG7 + SG10 → SG17, 2001), title change (SG17 → "Security", WTSA-08), work transfer (SG17 → SG13, WTSA-04), question continuation.
- source feed: ITU-T lists application per Group and Period (structure, management, questions, representatives, editors), SG pages, focus group page, ITU-R study-group, disbanded and leadership pages.

## 9. Open questions
- Does the ITU-T lists application expose a machine-readable export (the pages carry an "Export:" control) and a period index mapping Period numbers to years?
- Where are rapporteur groups and ITU-R working parties for a given period enumerated, and are past-period structures kept online for ITU-R as they are for ITU-T?
- Which status vocabulary should a Question carry when the structure list says "Continuation of Q1/15 and Q2/15": same unit renamed, or a new unit with two predecessors?
- Should ITU-D bureaux and groups be in scope, and should the three bureaux be modelled as secretariats or as units?
- How should a 2019 ITU-T document resolve its SG when our data has only the current name "ITU-T Study Group 17" and no period?
