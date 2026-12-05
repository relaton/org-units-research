# OIML — organizational units (including OIML-CS)

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- Structure index, https://www.oiml.org/en/structure (checked 2026-12-05).
- TCs and SCs (policy), https://www.oiml.org/en/structure/tc-sc (checked 2026-12-05).
- TCs/SCs/Projects register, https://www.oiml.org/en/tc-sc-pg/tc-sc (checked 2026-12-05).
- CIML, https://www.oiml.org/en/structure/ciml (checked 2026-12-05).
- Presidency, https://www.oiml.org/en/structure/ciml/presidency (checked 2026-12-05).
- Conference, https://www.oiml.org/en/structure/conference (checked 2026-12-05).
- OIML-CS management structure, https://www.oiml.org/en/oiml-cs/management-structure (checked 2026-12-05).
- Local code and data: `~/src/oimlsmart/publications/relaton-data-oiml/` (`README.adoc` lines 752–790, `data/*.yaml`, 5646 files); `~/src/oimlsmart/model-library-v0.33.1/oiml-cs/framework/` (`participants.prl`, `governance.prl`, `schemes.prl`, `documents/od-01/`, `pd-01/`, `pd-06/`); `~/src/mn/metanorma-oiml/lib/`.

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| International Conference on Legal Metrology | general-assembly | standing (meets every 4 years) | none | "highest decision-making body"; 17th Conference 2025 |
| International Committee of Legal Metrology (CIML) | executive-council | standing | Conference | "the functional decision-making body"; one Member per Member State; meets annually |
| CIML Presidency | officer-post | standing, term-based | CIML | President + two Vice-Presidents |
| Presidential Council | council | standing | CIML | President, two VPs, five members, a Secretary |
| Technical Committee (`TC8`) | technical-committee | standing | CIML | TC1–TC18 observed |
| Subcommittee (`TC8/SC1`) | subcommittee | standing | TC | not every TC has SCs |
| Project Group (`TC8/SC1/p9`) | project-group | time-bound (deliverable-scoped) | TC or SC | **always** carries a concrete publication task |
| BIML (International Bureau of Legal Metrology) | secretariat | standing | CIML | |
| Digitalization Task Group (DTG) | task-force | standing | CIML | with SG "Smart documents", SG "e-Learning", SG "Gui…" |
| Emerging Metrology Systems (CEEMS) | programme | standing | CIML | with a CEEMS Advisory Group |
| RLMO Round Table (RLMO-RT) | joint-forum | standing | none | with the RMOs |
| **OIML-CS Management Committee (MC)** | system-committee | standing | CIML | "responsible for the operation of the OIML-CS"; OD-01 governs it |
| **OIML-CS Review Committee** | subcommittee | standing | MC | reviews applications, recommends to the MC |
| **OIML-CS Maintenance Group** | working-group | standing | MC | "a permanent Working Group of the Management Committee"; amends B 18, drafts ODs and PDs |
| **OIML-CS Test Laboratories Forum** | forum | standing | MC | OD-02 governs it |
| **OIML-CS Board of Appeal (BoA)** | appeals-board | standing | CIML (appointed by) | independent of the MC; Chair + four members |
| **OIML Issuing Authority (IA)** | issuing-authority | standing, appointment-based | OIML-CS | a designated national body |
| **OIML Utilizer / Associate** | utilizer | standing, declaration-based | OIML-CS | |
| **OIML Test Laboratory (TL) / Manufacturer Test Laboratory (MTL)** | test-laboratory | standing, approval-based | OIML-CS | |

OIML-CS participants (IA, Utilizer, Associate, TL, MTL) are **accredited organizations inside a certificate system**, not committees. They belong in the same record type only if the type can carry an accreditation status, a scope of instrument categories, and a peer-assessment state.

## 3. Hierarchy and identification
- The TC/SC/PG notation is a **single path expression with a `/` separator**: `TC3/SC1`, `TC5/SC2`, `TC7/SC4`, `TC8/SC1`, `TC9/SC2`, `TC17/SC3`, and project groups as `TC1/p3`, `TC3/SC3/p7`, `TC5/SC2/p5`, `TC8/SC1/p9`, `TC8/SC1/p10`, `TC8/SC1/p12`, `TC9/SC2/p10` (register page, 2026-12-05). Note the project-group segment is lowercase `p` while the others are uppercase.
- No spaces anywhere: OIML writes `TC8/SC1`, not `TC 8/SC 1`. This differs from ISO (`ISO/TC 8`).
- TCs observed with no SCs: TC1 (Terminology, with `TC1/p3` directly under it), TC2 (Units of measurement, `TC2/p1`), TC4, TC6, TC13, TC14. So the hierarchy is genuinely irregular, and a project group may hang off a TC **or** an SC.
- Depth: CIML → TC → SC → PG (three to four levels).
- The TC names are short labels, not scoped titles: TC1 Terminology, TC2 Units of measurement, TC3 Metrological control, TC4 Measurement standards and calibration and verification devices, TC5 General requirements for measuring instruments, TC6 Prepackaged products, TC7 Measuring instruments for length and associated quantities, TC8 Measurement of quantities of fluids, TC9 Instruments for measuring mass and density, TC10 Instruments for measuring pressure, force and associated quantities, TC11 Instruments for measuring temperature and associated quantities, TC12 Instruments for measuring electrical quantities, TC13 Measuring instruments for acoustics and vibration, TC14 Measuring instruments used for optics, TC15 Measuring instruments for ionizing radiations, TC16 Instruments for measuring pollutants, TC17 Instruments for physico-chemical measurements, **TC18 Medical measuring instruments**. Eighteen TCs in all.
- No per-unit canonical URI and no numeric register ID are published.

## 4. Lifecycle
- **No state vocabulary for units.** OIML publishes no `proposed`, `active`, `suspended`, `dissolved` labels and no creation or dissolution dates for TCs, SCs or PGs. All **not established**.
- **The decision authority is stated twice and is the CIML**: "The CIML allocates the secretariats of TCs and SCs, and the convenerships of PGs to Member States" (structure/tc-sc, 2026-12-05), and among the CIML's typical decisions is "approval of changes to the OIML's technical work program" (structure/ciml, 2026-12-05).
- The procedure is published and citable: **B 6 "Directives for OIML technical work"** (structure/tc-sc, 2026-12-05). It was not read.
- **A project group is born and dies with its deliverable**, and the register names the deliverable: `TC8/SC1/p12` "New Guide: Fixed storage and transportable tanks…", `TC9/SC2/p11` "Revision of R 134:2006…", `TC16/SC1/p4` "New Recommendation: Instruments for measuring the vehicle exhaust soot particle number (PN)". So PG completion is inferable from the cited publication appearing, but OIML does not state it and keeps no PG archive.
- OIML-CS **does** publish a real status machine, but for certificates and participants, not for committees: a certificate-misuse case "walks the misuse_case state machine" and may end in "deregistration of the certificate by the BIML"; the MC's annual report must state "appointment, rejection and suspension of IAs and TLs" (OD-01 §8.2 d), transcribed in `model-library-v0.33.1/oiml-smart-core/entities/cs-operations.prl` and `oiml-cs/framework/documents/od-01/requirements.prl`.
- MC officer terms are **dated and published**: "Management Committee Chairperson Marc Schmidt (Netherlands) 2025-2027 (First term)"; Deputy Chairperson Katharina Gierschke (Germany) 2025-2027 (First term) (management-structure page, 2026-12-05). OD-01 fixes the term: "The Chairperson serves a three-year CIML-appointed term with one renewal (4.2.3)" and MC Members are designated for "up to four representatives" per Member State (4.2.1). Note the page says 2025–2027 (two years) while OD-01 says three years — a discrepancy to resolve.
- A member can be **reclassified**: "the country loses its vote within the Management Committee and is classified as an Observer … full membership and voting rights are regained when the Management Committee Member attends the next meeting" (OD-01 §7.1, transcribed in `od-01/requirements.prl`). This is a genuine, dated-able status transition on a *membership*, and it is the only suspension-like state in the whole OIML set.

## 5. Functions a unit has for a document
- OIML's own model is **one function only**: the authoring subcommittee. `relaton-data-oiml` encodes it as `contributor[role type="author"][role/description="committee"]` on `organization/subdivision` (README.adoc lines 752–790).
- The approval chain is stated: "After acceptance by a PG, draft publications are submitted to the **CIML for approval, where all Member States have voting rights**" (structure/tc-sc, 2026-12-05), and the CIML adopts "OIML Recommendations, Documents, other publications". The Conference then "confirm[s] (called sanction) the approval of OIML Recommendations" — so there are **three** document functions: PG drafts, CIML adopts, Conference sanctions.
- Secretariat and convenership are allocated per unit by the CIML to Member States, so a TC or SC carries a **secretariat** fact (a country) and a PG carries a **convener** (a country).
- OIML-CS document functions are different in kind: an IA **issues** an OIML certificate, a TL **performs the type evaluation** and issues the report, a Utilizer **accepts** it by Declaration, the BIML **registers** it and **invoices** the registration fee (PD-03, PD-06, PD-09, transcribed in `oiml-cs/framework/documents/pd-03/`, `pd-06/`, `pd-09/`; the fee rule is cited locally as "PD-05 §6.2" in `oiml-smart-core/entities/payment-records.prl`, though PD-05 itself is not in the local document set).
- Translation is a document function in our data: `contributor[role type="translator"]` with the translating body as `organization` (README.adoc "Other-language translations"; 10 languages).

## 6. Membership and posts
- Three member categories for technical work, verbatim from structure/tc-sc (2026-12-05): **P-Members** — "Member States willing to participate actively … P-members have voting rights"; **O-Members** — "Member States which wish to follow the work … without voting rights. Corresponding Members may also be O-Members"; **Liaison Organizations**. This is the same P/O shape as ISO, with the same words.
- Organization membership tiers: **Member States** and **Corresponding Members** (navigation, 2026-12-05). CIML Members are "one per Member State … designated by their government", with "a double role: they represent their country on the Committee, and they represent the OIML in their country". Corresponding Members attend as observers.
- CIML voting rules are published and are unusual: quorum "at least three-quarters of the total number of Member States"; decisions need "at least four-fifths of the number of CIML Members present or represented" and "at least four-fifths of the number of votes cast"; proxies allowed but "not more than two proxies … to one Member" (structure/ciml, 2026-12-05).
- Conference voting differs: "no proxy can be given to other countries"; quorum two-thirds; four-fifths of votes cast (structure/conference, 2026-12-05).
- Named posts on 2026-12-05: CIML President Dr Bobjoseph Mathew; First Vice-President Ms Renée Hansson; Second Vice-President Mr Bill Loizides. **Presidential Council members**: Mr Bai Qingyuan, Dr Katya Delak, Mr Robert Lambregts, Mr Humphrey Nkobeni, Dr Akihiro Ota; Secretary Mr Anthony Donnellan.
- OIML-CS posts on 2026-12-05: MC Chairperson Marc Schmidt (NL), Deputy Katharina Gierschke (DE), Executive Secretary Paul Dixon (BIML Assistant Director); Review Committee Chairperson Gulian Couvreur (CH); Maintenance Group Convener Alex Winchester (AU).
- Board of Appeal composition is fixed by OIML B 18 §13.1 and PD-01 §4.1/4.2: "a Chairperson and four members, all appointed by the CIML", three-year terms with one re-appointment, and "nobody serves in a case involving an OIML Issuing Authority or Test Laboratory of their own country" (`pd-01/requirements.prl`). This is the most completely specified post in the whole set.
- No member list with validity dates is published for TCs or SCs.

## 7. What we hold today
- `~/src/oimlsmart/publications/relaton-data-oiml/` holds 5646 YAML records. The editorial group is a contributor with `role type="author"` + `description: committee` and a **two-level** `subdivision` array preserving TC → SC (`README.adoc` lines 752–790).
- The composite code is split on `/`: `TC18/SC2` becomes `subdivision[ {name: "Technical Committee 18", identifier: {content: "TC18", type: "technical-committee"}}, {name: "Subcommittee 2", identifier: {content: "SC2", type: "subcommittee"}} ]` — confirmed against `data/` (a translation record for OIML R 114:1995). **Project groups (`…/p9`) are not modelled at all**; the parser would see no `/p` segment.
- The fallback rule is documented and lossy: "Codes that don't match `TC\d+` or `SC\d+` (e.g. `BIML`, `CEEMS`, `OIML-CS`, `RLMO-RT`) fall back to `type: technical-committee` with their literal text as both `name` and `identifier`" (README.adoc). So a task group, a programme and a certificate system all get typed `technical-committee`.
- Observed TC code counts in `data/*.yaml` on 2026-12-05: TC8 241, TC9 194, TC17 94, TC3 92, TC10 79, TC7 77, TC16 75, TC18 63, TC13 34, TC11 33, TC6 20, TC5 19, TC4 19, TC12 18, TC15 12, TC1 10, TC2 9, `TC` (bare) 7, TC14 3. All eighteen TCs appear in our data. The anomaly is the **seven records carrying the bare string `TC` with no number**, which the documented fallback types as `technical-committee` with the literal text `TC`.
- `~/src/mn/metanorma-oiml/lib/` contains only `metanorma-oiml.rb` plus `spec/`; there is no committee attribute handling in the flavour itself — the committee data comes from the relaton dataset, not from document attributes.
- Missing: no status, no dates, no members, no secretariat country, no convener, no project groups, no OIML-CS participant records, no Presidential Council, no Board of Appeal.

## 8. Proposal for the relaton org-unit record
- `kind`: `{scheme: oiml, concept: conference|ciml|ciml-presidency|presidential-council| technical-committee|subcommittee|project-group|biml|task-group|programme|joint-forum| cs-management-committee|cs-review-committee|cs-maintenance-group|cs-test-laboratories-forum| cs-board-of-appeal|cs-issuing-authority|cs-utilizer|cs-test-laboratory, shared: general-assembly| executive-council|officer-post|council|technical-committee|subcommittee|project-group| secretariat|task-force|programme|joint-forum|system-committee|subcommittee|working-group|forum| appeals-board|issuing-authority|utilizer|test-laboratory, duration: standing|time-bound}`. Time-bound: project-group (deliverable), and the certificate-system participants (appointment-based). Everything else standing.
- `identifiers`: **one scheme, `oiml-tc-path`, holding the whole path** — `TC8`, `TC8/SC1`, `TC8/SC1/p12`. Do not split it into three identifiers: the path *is* the identifier, and splitting is what makes our current data unable to reassemble a PG. Add derived non-canonical identifiers `oiml-tc` (`TC8`) and `oiml-sc` (`SC1`) for search only.
- `names`: `en` only. OIML publishes in English and French (`E`/`F` document instances exist in our data) but French TC names are **not established** from the pages read.
- `status`: `{status: active, certainty: inferred, valid: {from: null}}` for units; for PGs `{status: concluded, certainty: inferred, evidence: "deliverable published"}` when the cited publication exists — an inference, labelled as one.
- `events`: `formation`/`dissolution` with `decidedBy: CIML`, `date: null`, `decision: "B 6 Directives for OIML technical work"`, `certainty: stated` for the authority.
- `parent`: from the path segments, one open interval each. CIML → TC → SC → PG.
- `secretariat`: an OIML **Member State** per TC and SC, allocated by the CIML; `convener` a Member State per PG. Both are organization references to a national body, validity open.
- `members`: `p-member` and `o-member` (Member States) and `liaison` (organizations), matching ISO's vocabulary deliberately — the two SDOs use the same words.
- For OIML-CS participants, add fields the shared model lacks: `rel:accreditation` (status, peer-assessment reference), `rel:scope` as a set of instrument categories with the applicable Scheme (A or B, per `oiml-cs/framework/schemes.prl`), and a `rel:csStatus` drawn from appointment / rejection / suspension / deregistration (OD-01 §8.2 d, PD-06 §5.2–5.3).
- MC membership needs a `member` with a `rel:csStatus` of `observer` regainable on attendance (OD-01 §7.1) — a membership state transition with a stated trigger and no date.
- Source feed: the TC/SC/PG register page, the structure pages, the CIML/Presidency/Conference pages, the OIML-CS management-structure page, and B 18 / OD-01 / PD-01 once read.

## 9. Open questions
- What do the seven records with the bare identifier `TC` mean — a parse failure or a genuine generic attribution?
- What does **B 6** say about TC/SC/PG creation, dissolution and archiving, and does OIML keep a register of concluded project groups anywhere?
- What are the secretariat and convener assignments per TC, SC and PG, and are they published?
- Is the MC Chairperson term two years (page: 2025–2027) or three (OD-01 §4.2.3)?
- Are OIML-CS participants (IA, TL, Utilizer) in scope of the org-unit record, or a separate accreditation record type?
- Where is the register of Board of Appeal appointments, and does it carry the three-year terms?
- What is the French name for each TC, and does OIML publish them?
- Is PD-05 (cited in our own model library for the IA-to-BIML registration fee, PD-05 §6.2) in force, and where is its text? It is cited locally but absent from `model-library-v0.33.1/oiml-cs/framework/documents/`, which holds pd-01 to pd-04 and pd-06 to pd-09.
