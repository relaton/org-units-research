# IALA — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- The Organization / IGO transition, https://www.iala.int/the-igo-project (checked 2026-12-05).
- Council, https://www.iala.int/about-iala/council (checked 2026-12-05).
- Committee structure, https://www.iala.int/committee-dashboards/committee-structure (checked 2026-12-05).
- Committees index, https://www.iala.int/about-iala/committees (checked 2026-12-05).
- ARM, https://www.iala.int/about-iala/committees/arm; ENG, …/eng; VTS, …/vts (all 2026-12-05). The DTEC page is not at `…/committees/dtec` (404 on 2026-12-05).
- Local code and data: `~/src/relaton/relaton-data-iala/data/*.yaml` (records carry `ext.committee`), `~/src/relaton/relaton-iala/lib/`, `~/src/mn/relaton/lib/relaton/iala/`, `~/src/mn/mn-samples-iala/sources/`.

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| General Assembly | general-assembly | standing | none | meets after the Convention entry into force; 1st session Singapore, February 2025 |
| Council | council | standing | none | governing body; 23 elected members plus a President and a Vice President |
| Technical committee (ARM, DTEC, ENG, VTS) | technical-committee | standing, work-plan-scoped | none | work programme 2023–2027 |
| Working Group (WG1, WG2…) | working-group | standing within a work plan | technical-committee | numbered, not named, in the identifier |
| Forum (ENG WG3 "Heritage Forum") | forum | standing | technical-committee | a working group styled as a forum |
| Task Force (MASS-TF) | task-force | time-bound | none | listed beside the four committees on the dashboard |
| Policy Advisory Panel (PAP) | policy-advisory-panel | standing | none | agrees the committee Work Programmes (ARM ToR §1.3) |
| Secretariat | secretariat | standing | none | |

The four current committees are **ARM** (Aids to Navigation Requirements and Management), **DTEC** (Digital Technologies), **ENG** (Engineering and Sustainability) and **VTS** (Vessel Traffic Services). The ARM page is headed "ARM (Aids to Navigation Requirements and Management)" and its terms of reference call it "the AtoN Requirements and Management Committee (ARM)"; the ENG page uses both "Engineering and Sustainability" and "AtoN Engineering & Sustainability Committee".

## 3. Hierarchy and identification
- Units are identified by an uppercase abbreviation only: `ARM`, `DTEC`, `ENG`, `VTS`, `MASS-TF`. There is no numeric register and no published canonical URI; each committee has a page by slug and a dashboard by slug.
- Working groups are identified by number within the committee: `WG1 – Navigational Requirements`, `WG2 – Information Services and Portrayal`, `WG3 – Risk management` (ARM, 2026-12-05); ENG has `Working group 1 – Physical AtoN`, `2 – Radionavigation Services`, `3 – Heritage Forum`, `4 – Sustainability`. The ENG page's own ToR section still says "four Working Groups to deliver the 2018 – 2022 work plan" and then lists three, so the ENG WG count is inconsistent on the page.
- VTS "is structured into three working groups" but their names are not given on the page (2026-12-05) — **not established**.
- Depth is two: committee → working group. No deeper nesting was found.
- **A real renaming is on the record**: "The 78th session of the IALA Council approved the proposal to rename the ENAV committee as the DTEC committee", from "e-Navigation Information Services and Communications" to "Digital Technologies" (committee-structure page, 2026-12-05). The date of the 78th Council session is **not established**.

## 4. Lifecycle
- IALA publishes **no lifecycle vocabulary** for its organs on any page read. No state names, no creation or dissolution dates, no record of concluded working groups. All **not established**.
- The one evidenced transition is the ENAV → DTEC renaming, decided by the Council at its 78th session. The deciding body is therefore the Council for renaming; whether the same holds for creating and disbanding committees is **not established**.
- Committee lifetime is expressed through a work programme with a four-year horizon ("IALA Committee Work Programme 2023–2027", linked from the committees index), and the ENG ToR is pinned to the expired "2018–2022" period — evidence that work-plan periods, not unit lifetimes, are what IALA dates.
- Retired committee codes survive only in our own corpus, not in any IALA register (see §7).

## 5. Functions a unit has for a document
- The corporate chain is stated on the VTS page: a committee produces "draft standards recommendations, guidelines and other documents for submission to Council for approval before they can be published or forwarded to external organisations" (2026-12-05). So the document functions are: **drafting** (committee/working group) and **approval** (Council); publication follows Council approval.
- IALA's own document taxonomy names the intermediate states: "Input documents", "Working papers (WP) … documents to be carried over to a subsequent meeting", "Output documents … completed and agreed by the Committee" (VTS page, 2026-12-05).
- Our data records only one function: `contributor[role type="author"][role/description="committee"]` with `organization/subdivision/name = "<committee> Committee"` and a parallel `ext.committee: <CODE>` (`relaton-data-iala/data/c0103-1-3.0.yaml`). No approver and no secretariat role is recorded for IALA.

## 6. Membership and posts
- Council: 23 elected members plus a President and a Vice President, "elected by the Member States of the Organization during a General Assembly", meeting twice a year; the current Council was elected at the Singapore General Assembly in February 2025 (iala.int/about-iala/council, 2026-12-05). Council seats are held by **Member State organizations**, and the page names both, e.g. Brazil — "Marine Aids to Navigation Center 'Almirante Moraes Rego'" (President); India — Directorate General of Lighthouses and Lightships (Vice President); United Kingdom — Trinity House (Treasurer) & Northern Lighthouse Board.
- Committee officers are named persons with a nationality: ARM Chair Guttorm Tomren (Norway), Vice Chair Natasha McMahon (Canada); ENG Chair Alwyn I. Williams (GRAD), Vice Chair Michel Cousquer (CEREMA); VTS Chair Monica Sundklev (Sweden), Vice Chair Trond Ski (Norway) (2026-12-05). No term dates are published.
- Committee membership is not enumerated on the pages read; IALA states it "will include a list of participants with their contact information in the report of this meeting", i.e. per-meeting, not as a standing register with validity.
- Since 2024 the membership category is **Member State** of an intergovernmental organization, with 50 ratifications/acceptances/accessions listed on 2026-12-05.

## 7. What we hold today
- `relaton-data-iala/data/*.yaml` carries `ext.committee` as a bare code and a `subdivision/name` as free text. The observed code distribution across the data on 2026-12-05 is: `ENG` 242, `ARM` 109, `VTS` 108, `ENAV` 44, `DTEC` 20, `EEP` 8, `AIS` 2, `e-NAV` 37, `Pre-Conference Seminar` 2.
- That distribution is the finding: **the same committee appears under three codes** — `ENAV` (44), `e-NAV` (37) and `DTEC` (20) — with no record that they are one unit renamed. `EEP`, `AIS` and `Pre-Conference Seminar` are not committees at all and are typed as `committee` by the fallback.
- `~/src/mn/relaton/lib/relaton/iala/` has no committee model: `ext.rb`, `item.rb`, `bibdata.rb` carry no editorial-group attribute, so the code lives only as an untyped `ext` key.
- Missing: no register, no working-group level at all, no status, no dates, no members, no posts.

## 8. Proposal for the relaton org-unit record
- `kind`: `{scheme: iala, concept: general-assembly|council|committee|working-group|forum| task-force|policy-advisory-panel|secretariat, shared: general-assembly|council| technical-committee|working-group|forum|task-force|policy-advisory-panel|secretariat, duration: standing|time-bound}`. Task-force is time-bound; the rest standing.
- `identifiers`: scheme `iala-committee` (`ARM`, `DTEC`, `ENG`, `VTS`), scheme `iala-working-group` (`ARM/WG1`, `ENG/WG3` — the slash composition is our construction; IALA writes "WG1" inside a committee page and publishes no composed form, so mark the composed notation `canonical: false`).
- `names`: `en` only. `fr` for IALA is **not established**.
- `status`: no IALA vocabulary, so `{status: active, valid: {from: null}, certainty: inferred, source: {feed: iala-web, at: "2026-12-05"}}` for the four committees and MASS-TF.
- **Three identifier assignments on one unit** for DTEC: `ENAV` (validity from null to null), `e-NAV` (a corpus spelling variant, not an IALA identifier — record it as a corpus alias with `canonical: false`), `DTEC` (current). One `renaming` event, `decidedBy: Council`, `decision: "78th session of the IALA Council"`, `date: null`, `certainty: stated`.
- `parent`: Council → committee → working group, one open interval each.
- `members`: Council seats as `member` (Member State) plus a `post` (`president`, `vice-president`, `treasurer`) held by the named national authority; committee officers as `post` (`chair`, `vice-chair`) held by a person, with `nationality` as a plain attribute.
- `liaisons`: **not established** from these pages.
- Source feed: the four committee pages, the committee-structure page and the Council page, each with fetched-at; plus the IALA work programme PDF once parsed.

## 9. Open questions
- What are the VTS working groups, and does DTEC have a readable page (the `/committees/dtec` slug 404s)?
- When was the 78th Council session, i.e. what is the ENAV → DTEC renaming date?
- Are `EEP`, `AIS` and `Pre-Conference Seminar` committees, events, or something else?
- Does the 2024 IGO transition re-found the committees (new units) or continue them (same units)? This decides whether 2024-08-22 is a `formation` or a `renaming` event for IALA itself.
- Is there a Basic Documents clause that dates the establishment of each committee?
- Does IALA publish a member register for committees with validity?
