# BIPM — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- Committees index, https://www.bipm.org/en/committees (checked 2026-12-05).
- Consultative Committees of the CIPM, https://www.bipm.org/en/committees/cc (checked 2026-12-05).
- CCTF, https://www.bipm.org/en/committees/cc/cctf (checked 2026-12-05).
- CIPM, https://www.bipm.org/en/committees/ci/cipm (checked 2026-12-05).
- CGPM, https://www.bipm.org/en/committees/cg/cgpm (checked 2026-12-05).
- Joint Committees, https://www.bipm.org/en/committees/jc (checked 2026-12-05).
- Local code: `~/src/relaton/relaton-bipm/lib/relaton_bipm/{data_outcomes_parser,committee,workgroup,editorial_group}.rb` and `acronyms.yaml`; `spec/relaton_bipm/data_outcomes_parser_spec.rb` lines 38–74.

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Conférence générale des poids et mesures (CGPM) | general-assembly | standing (meets every 4 years) | none | 28th meeting 13–15 October 2026 |
| Comité international des poids et mesures (CIPM) | executive-council | standing | CGPM | "made up of eighteen individuals, each of a different nationality" |
| Consultative Committee (CCAUV, CCEM, CCL, CCM, CCPR, CCQM, CCRI, CCT, CCTF, CCU) | technical-committee | standing | CIPM | **ten** on 2026-12-05 |
| CC Working Group / Task Group (CCTF-WGATFT, CCTF-WGGNSS, CCTF-WGMRA, CCTF-WGPSFS, CCTF-WGSP, CCTF-WGTAI, CCTF-WGTWSTFT, CCL-CCTF-WGFS) | working-group | standing, task-scoped | consultative committee | one is **joint between two CCs** (`CCL-CCTF-WGFS`) |
| Joint Committee (JCGM, JCTLM, JCRB) | joint-committee | standing | none (BIPM + other bodies) | see the JCGM file |
| CIPM Sub-Committee (CIPM-SC-FINANCE, -SC-GOVERNANCE, -SC-STRATEGY) | subcommittee | standing | CIPM | |
| CIPM Sectoral Task Group (CIPM-STG-CENV) | task-force | time-bound | CIPM | "Sectoral Task Group on Climate and Environment" |
| CIPM ad hoc Working Group (CIPM-WG-EMPLOYMENT) | working-group | time-bound | CIPM | styled "ad hoc" |
| CIPM Forum | forum | standing | CIPM | named in the CIPM-D-01 title; individual forums not enumerated |
| CGPM Working Group (WG-MS "Working Group of Member State Representatives") | working-group | standing | CGPM | |
| Election Commission (EC) | committee | time-bound (per election) | CGPM | listed under CGPM Working Groups |
| BIPM (the International Bureau) | secretariat | standing | CIPM/CGPM | |

The ten CCs and their full names, from `/en/committees/cc` on 2026-12-05: CCAUV "Consultative Committee for Acoustics, Ultrasound and Vibration"; CCEM "…for Electricity and Magnetism"; CCL "…for Length"; CCM "…for Mass and Related Quantities"; CCPR "…for Photometry and Radiometry"; CCQM "…for Amount of Substance: Metrology in Chemistry and Biology"; CCRI "…for Ionizing Radiation"; CCT "…for Thermometry"; CCTF "…for Time and Frequency"; CCU "…for Units".

## 3. Hierarchy and identification
- Units are identified by abbreviation only: `CGPM`, `CIPM`, `CCTF`, `CCTF-WGTAI`, `CIPM-SC-FINANCE`, `CIPM-STG-CENV`. There is no numeric register and no per-unit canonical URI pattern beyond the path `/en/committees/<two-letter-kind>/<abbrev>`, with kinds `cg`, `ci`, `cc`, `jc`, `cb`, `fo`, `di`. That path is a real, stable, citable URI — the strongest identifier of any body in this set.
- Working-group codes are `<parent>-WG<initials>`: `CCTF-WGATFT`, `CCTF-WGGNSS`, `CCTF-WGMRA`, `CCTF-WGPSFS`, `CCTF-WGSP`, `CCTF-WGTAI`, `CCTF-WGTWSTFT`. The joint one breaks the pattern deliberately: `CCL-CCTF-WGFS` names **both** parents in the code.
- `CCTF-WGSP` also spawns "Task Groups and Task Force recently created by the CCTF-WG-SP" — note the same body written `CCTF-WGSP` and `CCTF-WG-SP` on one page.
- Depth: CGPM → CIPM → CC → WG → Task Group (four to five levels).
- Documents are identified by body too, and the body is part of the document identifier: `CGPM Resolution 1 (2026)` with DOI `10.59161/CGPM2026RES1E`, `CCTF Recommendation 2 (2009)`, `CIPM Recommendation 1 (2005)`. The resolution DOI pattern is `<BODY><YEAR><TYPE><NUM><LANG>`.

## 4. Lifecycle
- **A dated, authoritative renaming is on the record, and it contradicts our code.** BIPM's CCTF page states: "The Consultative Committee for the Definition of the Second (CCDS) was set up in 1956. Its name was changed to Consultative Committee for Time and Frequency (CCTF) **by the CIPM in 1997**" (https://www.bipm.org/en/committees/cc/cctf, 2026-12-05).
- Our parser splits on a **different year and a different authority**. `relaton-bipm/lib/relaton_bipm/data_outcomes_parser.rb#cctf_org` (lines 296–311) applies `if Date.parse(date).year < 1999` → CCDS, else CCTF; the spec pins the same boundary with `"1998-11-11"` → CCDS and `"1999-11-11"` → CCTF (`spec/relaton_bipm/data_outcomes_parser_spec.rb` lines 50–56, 72–73). So the code asserts a 1999 cutover while BIPM states 1997 and names the CIPM as the deciding body. **This is a live discrepancy to resolve, not a style choice.**
- A second renaming is carried in our acronyms file but not dated: `acronyms.yaml` has `CCDS: {…, note: see CCTF}` with `CCTF: {…, note: formerly the CCDS}`, and the same pattern for `CCE: {…, note: see CCEM}` with `CCEM: {…, note: formerly the CCE}`. The direction is stated consistently in both pairs, but **no year is given for either renaming**, and the CCE → CCEM date is **not established** from BIPM's pages read on 2026-12-05.
- `acronyms.yaml` also holds entries for bodies that no longer appear on the CC page: `BIPM: en: "Joint Committees of the BIPM and other international organizations"`, `JCRB`, `JCTLM`, `INetQI`, `CCL-CCTF`, `CCL-CCTF-WGFS` — so it is a superset of the current register and mixes standing committees with one-off working groups.
- No state vocabulary is published: no `proposed`, `suspended`, `dissolved` labels for organs. All **not established**. There is no published list of discontinued CCs or WGs.
- The procedural authority is published and citable: **CIPM-D-01, "Rules of procedure for the CIPM Consultative Committees (CCs), Forums and Sectoral Task Groups (STGs), and their subgroups and workshops (2026)"**, linked from `/en/committees/cc` on 2026-12-05. It is the document that governs creation and dissolution of CC subsidiary bodies. Its content was not read.

## 5. Functions a unit has for a document
- The **author** of a BIPM outcome document is the body that adopted it, and our parser encodes exactly that: `contributors(date, body)` emits `publisher: BIPM` plus `author: <body>` for `CCTF`, `CGPM` and `CIPM` only (`data_outcomes_parser.rb` lines 255–275).
- `author_org` returns `nil` for every other body, so **CCAUV, CCEM, CCL, CCM, CCPR, CCQM, CCRI, CCT, CCU, JCGM and JCRB outcomes get no author at all** — they carry BIPM as publisher only. That is a gap in our data, not a BIPM fact.
- The outcome type is part of the document identity and is a controlled set in our parser: `Resolution → RES`, `Recommendation → REC`, `Decision → DECN`, `Statement → DECL`, `Declaration → DECL`, `Action → ACT` (`SHORTTYPE`, lines 4–12).
- CIPM "meets every year … and, among other matters, discusses reports presented to it by its Consultative Committees" — so a CC **reports and recommends**; the CIPM **decides**; the CGPM **resolves** at the top.

## 6. Membership and posts
- CIPM: eighteen individuals of different nationalities; "the presidents of the Consultative Committees are appointed by, and are normally members of, the CIPM" (CIPM page, 2026-12-05). This makes the CC presidency a **membership link** into the CIPM, not just a post.
- Posts published per body on 2026-12-05: CCTF President Dr N. Dimarcq (CNRS, Université Côte d'Azur, Observatoire Côte d'Azur, France), Executive Secretary Dr P. Tavella (BIPM, France). CIPM Interim President Dr P. Richard (METAS, Switzerland), Interim Secretary Mr H.A. Frøystein (Justervesenet, Norway). Both CIPM officers are styled **Interim** on 2026-12-05.
- The CC pages publish an "ALL MEMBERS" link, i.e. a real per-committee membership register. Whether it carries appointment dates is **not established** (not read).
- Membership is of **Member States** of the Metre Convention, with "Associates" as a second tier (navigation on every BIPM page, 2026-12-05).

## 7. What we hold today
- `relaton-bipm/lib/relaton_bipm/committee.rb` — `Committee < RelatonBib::LocalizedString` with `acronym` and `content`; validates the acronym against `ACRONYMS` and **warns** on an unknown one rather than failing (`Util.warn "Invalid acronym: …"`).
- `relaton-bipm/lib/relaton_bipm/workgroup.rb` — `WorkGroup(content:, acronym: nil)`, a flat string with an optional acronym.
- `relaton-bipm/lib/relaton_bipm/editorial_group.rb` — `EditorialGroup(committee: [], workgroup: [])`, two parallel arrays with **no nesting**, so a WG cannot point at its parent CC in the model.
- `relaton-bipm/lib/relaton_bipm/acronyms.yaml` — bilingual `en`/`fr` names for 24 acronyms, with free-text `note:` for renamings.
- `data_outcomes_parser.rb` parses `bipm-data-outcomes` directories `cctf,cgpm,cipm,ccauv,ccem,ccl,ccm,ccpr,ccqm,ccri,cct,ccu,jcgm,jcrb` — 14 bodies.
- The date-scoped CCDS/CCTF rule is the only lifecycle fact in the codebase, and its year is wrong against BIPM's own page (§4).
- Missing: no parent links, no WG-to-CC link, no status, no members, no posts, no formation dates, no CIPM-D-01 citation, no `CCEM`/`CCE` dates.

## 8. Proposal for the relaton org-unit record
- `kind`: `{scheme: bipm, concept: cgpm|cipm|consultative-committee|cc-working-group| cc-task-group|cipm-subcommittee|cipm-sectoral-task-group|cipm-ad-hoc-working-group| cgpm-working-group|joint-committee|bureau, shared: general-assembly|executive-council| technical-committee|working-group|task-group|subcommittee|task-force|joint-committee| secretariat, duration: standing|time-bound}`. Time-bound: task group, sectoral task group, ad hoc WG, election commission.
- `identifiers`: scheme `bipm-abbreviation` (`CCTF`, `CCTF-WGTAI`, `CIPM-SC-FINANCE`, `CCL-CCTF-WGFS`); scheme `bipm-url` with the canonical `https://www.bipm.org/en/committees/…` path as the **primary** URI — it is the one identifier here that is already a URI. Record both `CCTF-WGSP` and `CCTF-WG-SP` as assignments, one `canonical: false`.
- `names`: `en` **and** `fr` from `acronyms.yaml`; both are official.
- `status`: `{status: active, certainty: inferred, valid: {from: null}}` — no BIPM state vocabulary exists.
- **CCDS and CCTF are two identifiers of one unit.** Model one `Unit` with two identifier assignments: `{scheme: bipm-abbreviation, notation: CCDS, valid: {from: "1956", to: 1997}}` and `{scheme: bipm-abbreviation, notation: CCTF, valid: {from: 1997}}`, plus one `renaming` event `{date: {year: 1997}, decidedBy: CIPM, certainty: stated, previousIdentifier: CCDS, previousName: {en: Consultative Committee for the Definition of the Second, fr: Comité consultatif pour la définition de la seconde}}` and one `formation` event `{date: {year: 1956}, certainty: stated}`.
- `parent`: CIPM → CC → WG → task group, open intervals. `CCL-CCTF-WGFS` gets **two** parent intervals (CCL and CCTF), which is the same multi-parent requirement the CIE JTCs raise.
- `members`: `person` members with role `president` (with a simultaneous `membership` on CIPM), `executive-secretary` as a post held by a BIPM staff member, `member` for the eighteen CIPM individuals with `nationality` recorded.
- `liaisons`: JCGM, JCTLM, JCRB are joint committees, i.e. BIPM is one of several co-parents; model them as their own units with a `joint` liaison to each partner organization.
- Source feed: the 14 body pages plus `/en/committees/cc` and `/en/committees/jc`, with fetched-at; plus CIPM-D-01 for the procedure.

## 9. Open questions
- **Is the CCDS → CCTF renaming 1997 (BIPM's page) or 1999 (our code)?** BIPM's own statement and the named authority (CIPM) should win; the parser boundary needs correcting either way.
- What is the date of the CCE → CCEM renaming? `acronyms.yaml` records the fact with no year.
- Which CCs and WGs have been discontinued, and does CIPM-D-01 require a public record of that?
- Do the "ALL MEMBERS" pages carry appointment dates?
- Why are CIPM officers "Interim" on 2026-12-05 — is that a vacancy state worth modelling?
- Is `BIPM: en: "Joint Committees of the BIPM and other international organizations"` in `acronyms.yaml` a mis-keyed entry (a description filed under the wrong acronym)?
- Should `CIPM-STG-CENV` and `CIPM-WG-EMPLOYMENT` be `task-force` and `working-group` respectively, given the page styles the latter "ad hoc"?
