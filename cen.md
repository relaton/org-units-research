# CEN and CENELEC — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- CEN BOSS, "Technical Structures" index, https://boss.cen.eu/technicalstructures/pages/ (page dated 2026-11-19), and its pages: Technical Board (BT) /pages/bt/; Technical Committee /pages/tc/ (2017-11-16); Subcommittee /pages/subcmte/ (2016-08-09); Technical Committee Working Group /pages/tcwg/; Joint CEN-CENELEC Technical Committee /pages/jointcenclctcs/; Workshop /pages/ws/; Liaison Organization /pages/liaison/ (2014-02-13). All fetched 2026-12-05.
- CEN-CENELEC, "CEN in Figures", https://www.cencenelec.eu/about-cen/cen-in-figures/, fetched 2026-12-05.
- CEN, "List of CEN Technical Bodies" (APEX application), https://standards.cencenelec.eu/ords/f?p=CEN:6, and "List of CEN Disbanded Technical Bodies", https://standards.cencenelec.eu/ords/f?p=205:6:::::FSP_DISB,FSP_LANG_ID:YES,25, fetched 2026-12-05.
- CEN/TC 250 record, https://standards.cencenelec.eu/ords/f?p=205:7:::::FSP_ORG_ID:6231, fetched 2026-12-05.
- CENELEC: the parallel register links seen in the same HTML (/ords/f?p=CENELEC:6 Technical Work, /ords/f?p=CENELEC:14 Coordination and Advisory Bodies) and the CENELEC BOSS WG page https://boss.cenelec.eu/technicalstructures/pages/tcwg (located by search) were not fetched.
- Local code: /Users/mulgogi/src/relaton/relaton/lib/relaton/cen/committees.yaml, scraper.rb, hit_collection.rb.

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Technical Board (BT) | technical board / programme board | standing | CEN Board ("reports to CEN Board, through the Vice-President Technical") | "Sets up and disbands Technical Committees" |
| Technical Committee (TC), reference CEN/TC n (e.g. CEN/TC 250 Structural Eurocodes) | technical committee | standing | BT | "established by the Technical Board (BT), with precise titles and scopes" |
| Subcommittee (SC), reference CEN/TC n/SC m | subcommittee | standing but "non-preferred" (BT 53/1999) | TC | "In principle, no new SCs are being established" |
| Working Group (WG), reference CEN/TC n/WG p | working group | time-bound: "On completion of its task, the WG is disbanded by decision of the parent body" | TC or SC | members are individual experts acting in a personal capacity |
| CEN-CENELEC Joint Technical Committee, reference CEN/CLC/JTC n (e.g. CEN/CLC/JTC 21 Artificial Intelligence) | joint technical committee | standing | CEN/BT and CENELEC/BT | one common delegation per country |
| CEN Workshop, reference CEN/WS NAME or CEN/CLC/WS NAME (e.g. CEN/CLC/WS SEP2, CEN/CLC/WS DSO) | workshop (open consensus body producing CWAs) | "Temporary group" | the CEN Member holding the secretariat | "open to the participation of any interested parties" |
| CEN/SS nnn (e.g. CEN/SS S08 Air quality, CEN/SS H10 Sewing machines) | not established — a body type kept in the register | not established | not established | not in the BOSS list of structures; the expansion of "SS" is not established |
| ASD-STAN (listed as a technical body "Aerospace", 2611 published standards) | external standards organization hosted as a CEN body | standing | not established | an associated body, not a CEN/TC |
| Liaison Organization | liaison (an organization, not a CEN unit) | by agreement | — | "Independent European or international European-based sectoral organization" (Guide 25) |
| Other structure kinds on the BOSS index: Joint work with ETSI; Joint ISO-CEN Coordinating Group of the Technical (Management) Boards | joint coordination group | standing | BT | CEN/CLC/ETSI/JWG eAcc appears in the register |
| Project Leader, Ad Hoc Group, Chairpersons' Advisory Group (CAG), Task Force, Editing Committee | sub-bodies of a TC/SC | time-bound | TC or SC | named in "Mode of working"; not separately registered |

## 3. Hierarchy and identification
- Chain: CEN Board → BT → TC → SC → WG; JTC under both BTs; Workshop under its secretariat member; WGs also directly under a TC.
- Identifier scheme: the reference notation, exact and case-stable: "CEN/TC 250", "CEN/TC n/SC m", "CEN/TC n/WG p", "CEN/CLC/JTC 21", "CEN/CLC/WS SEP2", "CEN/SS S08". Real register rows (2026-12-05): CEN/CLC/JTC 5 Space (210 published standards), CEN/CLC/JTC 21 Artificial Intelligence (20/35), CEN/CLC/JTC 26 Brain-computer Interfaces (no standards yet), CEN/SS C20, CEN/SS F05.
- Register: https://standards.cencenelec.eu/ords/f?p=CEN:6 with counts "CEN Technical Bodies 391 (Subcommittees 56 Working Groups 1658) Workshops 194 Total 585" and columns Committee, Title, Published Standards, Work programme, Business Plan. CEN in Figures gives "2324 (active) Technical Bodies" at the start of 2026: 322 CEN TCs, 165 CEN Workshops, 58 SCs, 1576 WGs, 21 CEN-CENELEC TCs, 27 CEN-CENELEC Workshops, 64 CEN-CENELEC WGs, 2 CEN-CENELEC-ETSI TCs, 5 CEN-CENELEC-ETSI WGs. The two counts differ because the register page shows one category per row; the counting rule is not established.
- Record URI: https://standards.cencenelec.eu/ords/f?p=205:7:::::FSP_ORG_ID:<id> (with a session checksum); the page shows reference, title, Scope, Secretariat (e.g. BSI), Chair's country (e.g. Germany), CCMC Programme Manager, Business Plan, Activity sector, and tabs Structure, Work programme, Published Standards.
- Machine-readability: the APEX pages are HTML; a data export is not established.

## 4. Lifecycle
- Status published per body: the register lists active bodies by default and has a "Disbanded" view (FSP_DISB=YES): 448 rows with status "Disbanded" and a dated free-text note, e.g. ASD/MAT "2011-05-06 EMA: Group disbanded following succeeded transfert of WIs to ASD-STAN TC. 2011-02-01 EMA: Group will be disbanded following creation of new ASD-STAN structure (BT C131/2010)." — the note carries the date, the successor ("WIs transferred to ASD-STAN TC") and the deciding document (BT C131/2010). Disbanded bodies stay in the register.
- TC disbandment: "Final decision for TC disbandment requires BT approval. When an NSB/NC proposes to disband a TC, it shall also make a proposal for allocation of the portfolio of existing deliverables to an active TC" (TC page, 8 DISBANDMENT).
- WG: disbanded by decision of the parent body on completion of the task (WG page).
- Other states (suspended, dormant) are not established for CEN; a JTC replaces pre-existing bodies ("If a pre-existing technical body is dealing solely with the intended joint work, it should be disbanded upon the creation of the Joint Technical Committee").
- Appointment: TC Chair appointed by the BT on nomination of the secretariat; secretariat appointed by the BT; SC chair and secretariat appointed by the parent TC (TC page 6.2–6.3, SC page 6.2–6.3).

## 5. Functions a unit has for a document
- Responsible technical committee: every EN names its TC on the cover ("this document was prepared by CEN/TC …"); our scraper takes the reference from the standard's page heading (scraper.rb:158–171).
- Drafting: WG drafts "in accordance with the work specifications ... provided by the parent body" (WG page); Editing Committee once work starts (TC page 3.4).
- Technical review and approval: TC/SC consensus and Committee Internal Balloting (CIB); formal vote at CEN level (TC page 3.6).
- Maintenance and interpretation: the TC "remains formally responsible should questions of amendment and interpretation arise" and reviews its ENs "at least every 5 years" (TC page 3.5, 3.7).
- Secretariat: a CEN Member (e.g. BSI for CEN/TC 250) with a CCMC programme manager.

## 6. Membership and posts
- TC/SC members are the CEN Members (national), "permanent members ... for as long as the CEN member retains its appropriate status", up to three delegates, one as head of delegation (TC page 6.1).
- Observers: European Commission and EFTA representatives; organizations under Guide 25; Associates, Affiliates and CSBs (TC page 5).
- Posts: Chairperson, Secretary, WG Convenor, Project Leader; WG members are individual experts in a personal capacity (WG page, 4).
- Member rosters per TC are in the expert area; whether public pages list P-members/O-members with validity is not established.

## 7. What we hold today
- relaton/cen/committees.yaml: 65 rows "REFERENCE: Title" covering CEN/CLC/JTC 1–21, CEN/CLC/WS …, CEN/Guides, CEN/SS A03–H99, ASD-STAN, TC 459 ECISS — a partial, hand-kept copy of the register.
- relaton/cen/scraper.rb:158–190: for a standard page, every committees.yaml key contained in the page code becomes a subdivision `type="technical-committee"` with `subtype` = the kind letters (e.g. JTC) and an identifier `type="number"`; the responsible TC is added as subdivision type "technical-committee" (or "subcommittee" if a parent was found) with subtype and number; all under one contributor with role author and description "committee".
- Missing: WG level, status, secretariat, chair's country, parent edge to BT, dates, disbanded note.

## 8. Proposal for the relaton org-unit record
- kind: `cen:bt` (board), `cen:tc`, `cen:sc`, `cen:wg` (time-bound), `cen:jtc`, `cen:ws` (time-bound workshop), `cen:ss` (kind unknown until the expansion of SS is established), `cen:joint-group` (ETSI / ISO coordination), `cen:liaison` (liaison type, not a unit kind).
- identifiers: scheme `cen-reference`, notation exactly as printed ("CEN/TC 250", "CEN/CLC/JTC 21", "CEN/CLC/WS SEP2"); scheme `cen-org-id` with the FSP_ORG_ID (e.g. 6231).
- names: en (register "En Fr De" switch exists; the fr and de titles were not collected).
- status assignments: active (default register view) with snapshot date; disbanded with the dated note as source and the successor TC parsed from the note ("transfert of WIs to …"), the decision reference (BT C131/2010) as `decidedBy`.
- parent: BT → TC → SC → WG; JTC → both BTs; WS → secretariat member.
- secretariat: the CEN Member by abbreviation (BSI); chair's country; CCMC programme manager.
- members: CEN Members as P-members by default; observers by category (EC, EFTA, Guide 25 organizations, Associates, Affiliates, CSBs); WG members as persons (experts).
- functions on documents: responsible-tc, drafted-by (WG), secretariat, interpretation-by.
- source feed: the APEX register pages (CEN:6 and the disbanded view) and the per-body records.

## 9. Open questions
- What does "SS" in CEN/SS stand for, and are CEN/SS bodies active standardizers or archival? Not established.
- Does the register expose a machine-readable export (CSV/JSON) or only HTML? Not established.
- Does the disbanded list give a structured date, or only the free-text note? Only free text was seen.
- What CENELEC-specific kinds exist (e.g. CENELEC Centres, Focus Groups) and does the CENELEC register (f?p=CENELEC:6) mirror the CEN one? Not established (not fetched).
- How should the two different counts (register 585 vs "2324 active technical bodies") be reconciled?
