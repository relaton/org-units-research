# UN (UNECE and UN bodies sponsoring standards) — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- unece.org (including apps.unece.org) blocked automated retrieval on 2026-12-05 (HTTP 403 or a "Performing security verification" interstitial) for the pages named below. Facts marked "search extract" come from search-engine extracts of those pages, not from the fetched page text.
- UNECE, "Introduction — UN/CEFACT", https://unece.org/trade/uncefact/introduction (search extract).
- UNECE, "UN/CEFACT structure, mandate, terms of reference and procedures", https://unece.org/trade/documents/2024/03/session-documents/uncefact-structure-mandate-terms-reference-and-procedures and "Policies, Procedures and Terms of Reference", https://unece.org/trade/uncefact/policiesprocedures-and-termsreference (search extract).
- UNECE, "Working Party on Regulatory Cooperation and Standardization Policies (WP.6)", https://unece.org/trade/wp6 and its recommendations page https://unece.org/trade/standards/trade-and-uncefact/working-party-regulatory-cooperation-standardization-policies (search extract).
- UNECE, "Introduction — Inland Transport Committee", https://unece.org/transport/inland-transport-committee/introduction, and WP.5 terms of reference ECE/TRANS/WP.5/2023/09, https://unece.org/sites/default/files/2023-07/ECE-TRANS-WP5-2023-09e_0.pdf (search extract).
- UNECE, "Geneva UN Charter Centres of Excellence", https://unece.org/housing/charter-centres; the 2023 Guidelines, https://unece.org/sites/default/files/2023-12/Guidance%20for%20Centres%20of%20Excellence%20unedited.pdf (search extract).
- UN/CEFACT Recommendation 16 "UN/LOCODE Code for ports and other locations", https://www.digitalizetrade.org/implementation-instrument/uncefact-recommendation-16-unlocode-code-ports-and-other-locations; Plenary reports ECE/TRADE/C/CEFACT/2018/20 and ECE/TRADE/C/CEFACT/2019/24 on unece.org (search extract).
- UN Digital Library record of E.2006.37/ECE/1444 (Committee on Trade renamed after the ECE Reform), https://digitallibrary.un.org/record/575540 (search extract).
- Local code: /Users/mulgogi/src/relaton/relaton/lib/relaton/un/hit.rb, parser.rb, ext.rb, session.rb; /Users/mulgogi/src/mn/metanorma-un/lib/metanorma/un/converter.rb; /Users/mulgogi/src/mn/mn-samples-un/sources/*.adoc.

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| United Nations; General Assembly (A), Economic and Social Council (E), Security Council (S), Trusteeship Council (T) | governing organs (the SDO itself and its charter organs) | standing | — | codes from relaton un/hit.rb BODY map |
| Main Committees of the General Assembly (C.1–C.6), e.g. C.2 "Economic and Financial Committee", C.6 "Sixth Committee (Legal)" | main committee | standing (session-bound) | General Assembly | BODY map entries |
| Regional Commission: UNECE "Economic Commission for Europe" (ECE), ECA, ESCAP, ECWA | regional association / commission | standing | ECOSOC | UNECE is the "ECE" in document symbols |
| Sector committee: Committee on Trade; Inland Transport Committee (ITC); Committee on Housing and Land Management; Committee on Sustainable Energy (ENERGY); Committee on Agriculture (AGRI) | standards committee (intergovernmental) | standing | UNECE (commission) | ITC is "the highest policy-making body of UNECE in the field of transport" (search extract) |
| Working Party, e.g. WP.1 Road Traffic Safety, WP.5 Transport Trends and Economics, WP.6 Regulatory Cooperation and Standardization Policies, WP.15; "SC.1" Road Transport, "SC.2" Rail Transport | working party / subcommittee | standing | sector committee | codes WP.n and SC.n are the SDO's own identifiers |
| Governmental expert group / informal ad hoc group (document codes "GE", "AHG") | expert group | time-bound | working party | seen in symbols such as ECE/TRANS/WP.15/102-GE/inf.9e |
| UN/CEFACT — United Nations Centre for Trade Facilitation and Electronic Business, with its Plenary and Bureau | subsidiary intergovernmental body with a bureau | standing | UNECE Committee on Trade | "a subsidiary intergovernmental body of the UNECE Committee on Trade" (search extract) |
| UNECE secretariat (e.g. the UN/LOCODE secretariat function) | secretariat | standing | UNECE | maintains UN/LOCODE under Recommendation 16 |
| Geneva UN Charter Centres of Excellence (e.g. Vienna, Estonia, Toronto named in extracts) | designated partner institution | standing, by designation | Committee on Housing and Land Management | established under Guidelines; full roster not established |
| Preparatory Committee (PC), conference (CD, UNCTAD), programme (DP, UNEP, HS) in the BODY map | charter/standing UN bodies | varies | — | recorded because our documents cite them as the issuing body |

## 3. Hierarchy and identification
- Chain evidenced by document symbols: ECE → sector committee (TRADE, TRANS, HBP, AGAR/AGRI, ENERGY) → substructure (C/CEFACT, WP.5, WP.15, EX) → year → number, e.g. "ECE/TRADE/C/CEFACT/2019/24", "ECE/TRANS/WP.5/2023/09", "ECE/TRANS/WP.15/102-GE/inf.9e", "ECE/HBP/2020/11", "ECE/EX/2020/14".
- Working-party codes are stable identifiers used in page paths (unece.org/trade/wp6) and in committee pages (ITC introduction). A per-unit register with parent, chair and dates was not established because the pages could not be fetched.
- Canonical URIs: unece.org/trade/wp6 is a resolvable page; a general URI scheme for all UNECE substructures is not established.
- Completeness: the ITC introduction page enumerates ITC subsidiary bodies (search extract showed SC.1, WP.1, SC.2 before truncation). A single register for all UNECE working parties is not established.

## 4. Lifecycle
- A status vocabulary for UN bodies (active, suspended, dissolved) is not established from the sources read. Bodies change by ECOSOC or commission decision; the Committee on Trade was "renamed Committee on Trade following the adoption of the ECE Reform" (E.2006.37/ECE/1444, search extract) — a renaming event with a year (2006), with the former name (Committee for Trade, Industry and Enterprise Development) in the same source.
- UN/CEFACT's original terms of reference TRADE/R.650 were approved by the Working Party on Facilitation of International Trade Procedures ("now WP.4") — evidence that WP.4 was renumbered or replaced; the date and the successor relationship are not established.
- Expert groups and ad hoc groups are time-bound by mandate (their documents carry "GE" and "inf." markers); start and end dates are not published as data — not established.
- Decision authority: ECOSOC for commissions; UNECE (the commission) for its committees; the Technical Board equivalent does not exist here.

## 5. Functions a unit has for a document
- Issuing body: the document symbol's organ segment (ECE/TRADE/C/CEFACT/… = a UN/CEFACT Plenary document; ECE/TRANS/… = an ITC substructure document). Our relaton parser writes `docnumber` = the symbol and a `docidentifier type="UN"`.
- Deliberation: WP.6 has adopted "19 UNECE recommendations ... since 1970" (search extract) — the adopting function; Recommendation 16 is maintained by the UNECE secretariat (revision of the 1998 edition reported to the Plenary, ECE/TRADE/C/CEFACT/2018/20).
- Session facts: our model records `session/number`, `session-date`, `item-number`, `item-name`, `agenda-id`, `collaborator` and `distribution` (GEN/LTD/DER/PRO) — the document's path through a body's session, which is the UN way of recording "which body did what, when".
- Secretariat: the UNECE secretariat serves UN/CEFACT; the Centres of Excellence support the Committee on Housing and Land Management in implementing the Geneva UN Charter on Sustainable Housing.

## 6. Membership and posts
- Member States of the commission sit on committees and working parties (intergovernmental); UN/CEFACT is open to a broader participation — the exact categories (member, observer, liaison) are not established from the fetched sources.
- Centres of Excellence are institutions (universities, agencies) in member States designated under the Guidelines; "designation as a Centre of Excellence" is the mechanism (UNECE press release on Toronto, search extract).
- Chairs, vice-chairs and bureau members are elected per session; whether rosters are published as data with validity is not established.

## 7. What we hold today
- relaton un/hit.rb: a frozen `BODY` hash of 36 codes → English names (A, E, S, T, ACC, CAT, CCPR, CEDAW, CERD, CRC, CD, DC, DP, HS, TD, UNEP, TRADE, CEFACT, C.1–C.6, PC, AEC, AGRI, AMCEN, AMCOW, ECA, ESCAP, ECE, ECWA, UNFF, ENERGY, FAO, UNCTAD) used to expand the body segment of a symbol.
- relaton un/parser.rb and session.rb: docidentifier (type "UN"), docnumber (symbol), session (number, agenda_id), distribution, job_number, link to documents.un.org. No contributor and no organizational unit are written.
- metanorma-un converter.rb:29–40: `:committee:`, `:committee-type:`, `:committee_N:` → `editorialgroup/committee[@type]` (standoc editorial group), e.g. ":committee: United Nations Centre for Trade Facilitation and Electronic Business (UN/CEFACT)" (spec examples rec42.adoc, plenary.adoc) and ":committee: Centre for Trade Facilitation and Electronic Business" (mn-samples-un ECE_TRADE_C_CEFACT_2019_22_REV1.adoc, ECE_AGAT_2020_INF1.adoc).
- Missing: the organ chain parsed from the symbol, WP.n/SC.n identifiers, session-bound validity, and any UNECE register record.

## 8. Proposal for the relaton org-unit record
- kind: `un:organ` (charter organ), `un:main-committee`, `un:regional-commission`, `un:committee` (sector committee), `un:working-party`, `un:subcommittee` (SC.n), `un:expert-group` (time-bound), `un:subsidiary-body` (UN/CEFACT), `un:secretariat`, `un:centre-of-excellence` (designation).
- identifiers: scheme `un-symbol-organ` with the symbol segment (`WP.6`, `WP.15`, `C/CEFACT`, `HBP`); scheme `un-body-code` for the BODY map codes (`ECE`, `ENERGY`, `C.2`); scheme `un-locode` is a location code, not a unit, and must not be reused for units.
- names: en (and fr for UNECE documents where published); the BODY map is en-only.
- status assignments: active by evidence of sessions; renaming as an event with the previous name and the year of the renaming decision (Committee on Trade, 2006); dissolution inferred only with `certainty: inferred` and the snapshot date.
- parent: UN → ECOSOC → UNECE → committee → working party → expert group; UN/CEFACT under the Committee on Trade; Centres of Excellence under the Committee on Housing and Land Management.
- functions on documents: issued-by (organ segment of the symbol), deliberated/adopted-by (WP.6 recommendations), secretariat (UNECE secretariat for UN/LOCODE), session (number, date, agenda item).
- source feed: UNECE committee pages and UN Digital Library symbol metadata; access needs a non-automated fetch path (bot protection).

## 9. Open questions
- Which UNECE page lists every committee and working party with code, parent, chair and mandate dates? Not established (unece.org blocked on 2026-12-05).
- What are the UN/CEFACT sub-groups below the Plenary and Bureau, and their status vocabulary? Not established.
- Who decides UN/LOCODE changes (secretariat alone, or a Plenary recommendation), and where is the change log published? Not established from the sources read.
- Is the "AGAT" segment in ECE/AGAT/2020/INF/1 a UNECE body code, and what does it stand for? Not established (it is absent from our BODY map).
- Should the General Assembly main committees (C.1–C.6) be in the same register as UNECE bodies?
