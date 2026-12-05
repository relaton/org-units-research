# WMO — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- Main bodies / governance, https://wmo.int/about-us/governance (checked 2026-12-05).
- Technical commissions, https://wmo.int/about-us/governance/technical-commissions (2026-12-05).
- INFCOM public page, https://wmo.int/main-bodies/infrastructure-commission-infcom (2026-12-05).
- SERCOM public page, https://wmo.int/main-bodies/services-commission-sercom (2026-12-05).
- INFCOM governance hub, https://community.wmo.int/site/knowledge-hub/governance/infcom (2026-12-05) — lists subsidiary bodies.
- SERCOM governance hub, https://community.wmo.int/site/knowledge-hub/governance/sercom (2026-12-05) — states the establishing resolution.
- Research Board, https://community.wmo.int/site/knowledge-hub/governance/research-board (2026-12-05, page "Last updated: 20 November 2026").
- Local code: no WMO parser exists under `~/src/relaton/` and no `relaton-data-wmo`; nothing found. The WMO authoring lives in `~/src/mn/metanorma-taste` (the `wmo` taste) and `~/src/mn/wmo-assets`.

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| World Meteorological Congress | general-assembly | standing (meets every 4 years) | none | "the Organization's highest decision-making body" |
| Executive Council | executive-council | standing | Congress | implements Congress decisions |
| Bureau | bureau | standing | Congress | "an informal consultative mechanism"; Officers + Secretary-General |
| Officers (President, three Vice-Presidents) | officer-post | standing, term-based | Congress | named on the governance page |
| Regional Association (RA I–VI) | regional-association | standing | Congress | six: I Africa, II Asia, III South America, IV North/Central America & Caribbean, V South-West Pacific, VI Europe |
| Technical Commission (INFCOM, SERCOM) | technical-commission | standing | Congress | **two**, down from eight |
| Standing Committee (SC-ON, SC-IMT, SC-WIPPS, SC-MINT; SC-MMO…) | standing-committee | standing | technical-commission | |
| Management Group | management-group | standing | technical-commission, Research Board | |
| Study Group | study-group | time-bound (question-scoped) | technical-commission | SERCOM lists "Study Group on Renewable Energy Transition" |
| Advisory Group (AG-GCW, AG-G3W, AG on the Hydrology…) | advisory-group | standing | technical-commission | |
| Working Group / Expert Team (ET-ABO, ET-ODQMS, ET-MU, ET-WISMD…) | expert-team | time-bound (task-scoped) | standing-committee, technical-commission | the hub puts ETs under a "Working groups" heading |
| Task Team (TT-GSRN, TT-AvData, TT-G3W-Data, TT-WISMD…) | task-team | time-bound | standing-committee | |
| Research Board | research-board | standing | Congress / Executive Council | established by Resolution 8 (Cg-18) |
| Scientific Steering Committee (SSC-EPAC, SSC) | scientific-steering-committee | standing | Research Board | |
| Affiliated Research Programme (WWRP, GAW, WCRP) | programme | standing | Research Board | |

## 3. Hierarchy and identification
- Units are identified by **abbreviation only**; there is no numeric register and no canonical URI.
- The technical commissions have long-form names with dated variants. On 2026-12-05 the governance page calls INFCOM the "Infrastructure Commission", its own page calls it the "Commission for Observation, Infrastructure and Information Systems (INFCOM)", and the search index still carries the older "Commission for Observation, Infrastructure and Information" (library.wmo.int record 66287). SERCOM is "Commission for Weather, Climate, Hydrological, Marine, and Related Environmental Services and Applications (SERCOM)" on its own page and "Services Commission" in navigation — the name has been extended at least once (an earlier form read "Weather, Climate, Water and Related Environmental Services and Applications"). Both forms are in circulation.
- Subsidiary-body codes are systematic and are the real identifiers: `SC-ON`, `SC-IMT`, `SC-WIPPS`, `SC-MINT`, `SC-MMO`, `AG-GCW`, `AG-G3W`, `ET-ABO`, `ET-ODQMS`, `ET-MU`, `ET-Metadata`, `ET-RFC`, `ET-SSU`, `ET-SWx`, `TT-GSRN`, `TT-AvData`, `TT-Class`, `TT-G3W-Data`, `TT-G3W-Networks`, `TT-G3W-Modelling`, `TT-WISMD`, `TT-WIGOSMD`, `SSC-EPAC`.
- The INFCOM hub lists 6 standing committees and advisory groups and roughly 55 expert teams and task teams; the SERCOM hub lists 6 standing committees, 1 study group, 8 advisory groups and about 25 expert/task teams. These hub lists are the closest thing to a register WMO publishes.
- Depth reaches four: Congress → technical commission → standing committee → task team.

## 4. Lifecycle
- **The eight-to-two restructuring was decided by the 18th Congress (Cg-18, 2019), not 2023.** The SERCOM hub states: "The Commission for Weather, Climate, Hydrological, Marine, and Related Environmental Services and Applications (SERCOM) was established by the eighteenth World Meteorological Congress in 2019"; INFCOM is "established by Congress through Resolution 7 (Cg-18)"; the Research Board was "Established by Resolution 8 (Cg-18)". Cg-19 (Geneva, 22 May – 2 June 2023) post-dates the reform. **The names of the eight former commissions and their individual dissolution dates are not established** from the pages read.
- No state vocabulary is published: no `proposed`, `suspended`, `dissolved` labels for organs. Subsidiary bodies instead have a **session-numbered life**: the Research Board page lists "Twelfth Session of the Research Board (RB-12)", "Eleventh Session (RB-11)", "Ninth (RB-9)", "Eighth (RB-8)", "Seventh (RB-7)", "Sixth (RB-6)", "Fifth (RB-5)", and the commissions meet "every two years".
- The Research Board page carries a "Past Activities" section listing retired task teams ("Task Team on COVID-19 Meteorological and Air Quality Factors", "Tiger Team on Hydrology", "Task Team on Social Science and Geophysical Science Integration") — so concluded bodies are retired silently, with no end date.
- The SERCOM hub links a page titled "Revision of subsidiary bodies of SERCOM", which is evidence that restructuring is a periodic published decision; its content was not read (2026-12-05).
- Who decides: Congress and the Executive Council for commissions; the commission Management Group for its own subsidiary bodies (the hub calls the ToR page "Terms of References of subsidiary bodies of INFCOM"). Exact instrument numbers per body: **not established**.

## 5. Functions a unit has for a document
- WMO's normative chain is explicit on the governance page: the technical commissions make "recommendations on international standards to be included in the Technical Regulations, Guides and Manuals **for the approval of Congress and the Executive Council**". So: a commission **drafts/recommends**; Congress or the Executive Council **approves**; the Secretariat publishes.
- The Research Board "translates the strategic aims of WMO and the decisions of the Executive Council and World Meteorological Congress into overarching research priorities" — an advisory/coordination function, not a document function.
- WMO resolutions are themselves numbered documents with a decision-making body in the identifier: the resolutions database at https://tools.wmo.int/wmo-resolutions/requests.php is searchable by body. The exact citation form was **not established** on 2026-12-05.
- No stage-typed function list (secretariat, drafting, reviewing, approving, issuing, liaising) is published per document.

## 6. Membership and posts
- "The Commission is composed of technical experts designated by WMO Members" (both commission pages, 2026-12-05) — individual experts, not organizations, and designated, not elected.
- "The members of the Commission elect its president and vice-president. Over their four-year term of service…" (SERCOM page, 2026-12-05) — so commission officers have a stated **four-year term**.
- Congress and the Executive Council are composed of Member representatives. The Officers are a President and three Vice-Presidents, named on 2026-12-05 as Abdulla Al Mandous (President), Daouda Konate (First VP), Eoin Moran (Second VP), Mrutyunjay Mohapatra (Third VP); they "act as representatives of the Organization and not of particular Members".
- The hubs publish "Contacts Directory — See details, membership and terms of reference" and "Members Represented on INFCOM", i.e. per-body membership lists exist behind the community site. Whether they carry validity dates is **not established**.
- Regional Associations are composed of the Members in the region; the governance page gives the six regions but no membership counts.

## 7. What we hold today
- **Nothing.** There is no WMO parser under `~/src/relaton/`, no `relaton-data-wmo` directory, and no `relaton/wmo` parser under `~/src/mn/relaton/lib/relaton/` on 2026-12-05.
- WMO authoring runs through the `wmo` taste in `~/src/mn/metanorma-taste`, whose committee model is a generic `CommitteeItem(name, abbrev, number, logo, category)` (`lib/metanorma/taste/committee_config.rb`), driven by a taste YAML. That is a presentation registry, not a unit register: no status, no dates, no parents, no members.
- Missing: everything — no commission register, no subsidiary-body register, no RA register, no session numbering, no establishment resolutions.

## 8. Proposal for the relaton org-unit record
- `kind`: `{scheme: wmo, concept: congress|executive-council|bureau|regional-association| technical-commission|standing-committee|management-group|study-group|advisory-group|expert-team| task-team|research-board|scientific-steering-committee|programme, shared: general-assembly| executive-council|bureau|regional-association|technical-commission|standing-committee| management-group|study-group|advisory-group|expert-team|task-team|research-board| scientific-steering-committee|programme, duration: standing|time-bound}`. Study group, task team and expert team are time-bound; the rest standing.
- `identifiers`: scheme `wmo-abbreviation` (`INFCOM`, `SERCOM`, `SC-MINT`, `ET-ODQMS`, `TT-WISMD`, `SSC-EPAC`); scheme `wmo-session` for the meeting series (`RB-12`, `INFCOM-4`). No numeric scheme exists.
- `names`: `en` from the page, plus the six WMO languages only where published — **not established** beyond `en` on the pages read. Record the long and short forms as two names, the short one `type: abbreviated`.
- `status`: `{status: active, certainty: inferred, valid: {from: null}}` for everything current; `{status: concluded, certainty: inferred}` for the bodies under "Past Activities". No WMO state name exists, so map nothing and say so.
- `events`: `formation` with `decidedBy: Congress`, `decision: "Resolution 7 (Cg-18)"` for INFCOM and `"Resolution 8 (Cg-18)"` for the Research Board, `date: {year: 2019}` — year precision only, because the resolution date was not read. SERCOM's `formation` cites "the eighteenth World Meteorological Congress in 2019" with no resolution number.
- `parent`: Congress → commission → standing committee → task team, as open intervals.
- `members`: `person` members with role `expert` and `appointedBy: <Member>`; `post` `president` and `vice-president` with a four-year term recorded as `valid` with `duration: P4Y` when the start is unknown.
- `liaisons`: **not established** from these pages (WMO/IOC joint work is historically JCOMM, which is one of the eight retired commissions — its status is **not established**).
- Source feed: the two governance hubs plus the three wmo.int pages, each with fetched-at; the resolutions database once a citation form is fixed.

## 9. Open questions
- What were the eight pre-2019 technical commissions, their abbreviations and their individual dissolution dates? (A search result named CBS, CI, CHy, CAS, CAeM, CCl, JCOMM, WCRP JSC as candidates, but no official list was read on 2026-12-05, so this stays **not established**.)
- What is the current long-form name of SERCOM and INFCOM — several variants are live at once.
- Is JCOMM (joint with IOC) dissolved, and if so when and by what instrument?
- Do the "Members Represented on INFCOM" pages carry validity dates?
- What is the canonical citation form for a Congress resolution, so a `rel:decision` can be a Relaton item?
- Do Regional Associations have standing subsidiary bodies, and are they in scope?
