# IEC (including ISO/IEC JTC 1) — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

All web sources below were checked on 2026-12-05 unless another date is quoted from the page itself.

## 1. Sources consulted
- IEC "Technical committees and subcommittees" (list of TC/SCs, facts and figures, disbanded table): https://www.iec.ch/technical-committees-and-subcommittees
- IEC "List of Committees" (IEC Committees and Shared Committees): https://www.iec.ch/management/list-committees
- IEC "A systems approach" (SEG and SyC definitions): https://www.iec.ch/standards-development/systems-approach
- IEC style guide, "Technical committees references" (page updated 2023-09-19): https://styleguide.iec.ch/?docs=iec/typographic/tc-references
- ISO/IEC Directives, Part 1, 21st Edition, 2026 (full text on the IEC site): https://www.iec.ch/standards-development/isoiec-directives-part-1/21edition
- IEC TC 100 dashboard (Oracle APEX application 103, committee selected by FSP_ORG_ID=1297): https://www.iec.ch/dyn/www/f?p=103:26:::::FSP_ORG_ID:1297 (Votes) and page 23 (Projects)
- Local code: /Users/mulgogi/src/relaton/relaton-iec/lib/relaton_iec/data_parser.rb, iec_bibliographic_item.rb, xml_parser.rb, tc_sc_officers_note.rb
- Local data: /Users/mulgogi/src/relaton/relaton-data-iec/data (32,835 YAML records, counted with rg)
- Local flavour: /Users/mulgogi/src/mn/metanorma-iec/lib/metanorma/iec/front.rb, validate.rb; spec/metanorma/base_spec.rb

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Technical committee (TC) | technical committee | standing | IEC (SMB establishes, Directives 1.5.1) | 117 active (list page facts and figures); numbered in sequence, numbers never reused (1.5.8) |
| Subcommittee (SC) | subcommittee | standing | TC | 104 active; established by two-thirds of P-members, ratified by the SMB (1.6.1) |
| Project committee (PC) | project committee | time-bound | IEC (SMB) | "Project committees are disbanded once the standard has been published" (list page); K.6 |
| Systems committee (SyC), joint systems committee (JSyC) | systems committee | standing | IEC (SMB, Directives P.2.1) | Named, not numbered: "SyC AAL", "SyC BDC" (IEC/ISO JSyC BDC), P.2.8 |
| Standardization Evaluation Group (SEG, JSEG) | evaluation group | time-bound | IEC (SMB) | "limited life, normally of 18 to 24 months" (1.2.8.1); SEG 15, 16, 17 listed |
| Working group (WG), joint WG (JWG) | working group | time-bound | TC, SC, PC, SyC, JTC/SC | 850 (facts and figures); disbanded six months after last project (1.12.4); not in the public list |
| Project team (PT), maintenance team (MT) | project team / maintenance team | time-bound | TC/SC (per project) | 171 PT and 558 MT (facts and figures); "PT 63448", "MT 61947" on the TC 100 project list; no definition in the Directives |
| Technical Area (TA) | technical area (subdivision of a TC) | not established | TC 100 only | "TC 100/TA 15/WG 2" (TC 100 votes); TA 1 to TA 21 all disbanded (list); not defined in the Directives |
| Joint technical committee (JTC), e.g. ISO/IEC JTC 1 | joint technical committee | standing | ISO and IEC (common decision of both TMBs, 1.3.1.1) | One organization holds "administrative responsibility" (1.3.1.2); also ISO/IEC JTC 4, JTC 5, IEC/ISO JTC 3 |
| JTC subcommittee (JSC), e.g. IEC/ISO JTC 3/JSC 3A | joint subcommittee | standing | JTC | Shown as "JSC 3A" on the list |
| CISPR and CIS/A … CIS/I | special committee with subcommittees | standing | IEC | "International special committee on radio interference"; our data writes "CISPR/CIS/A", the list writes "CIS/A" |
| Advisory committees (ACOS, ACEA, ACEC, ACEE, ACSEC, ACTAD, ACDC), MSB, CAB, IB, GA, PresCom and others | board / advisory committee | standing | IEC | From the "List of Committees" page; "IEC Committees" and "Shared Committees" (J-SCTF, JTAB, WSC) columns |
| SMB SG 12 Methodology Group (MG), ad hoc group, advisory group | advisory group | time-bound | SMB / committee | Directives 1.2 and 1.13; disbanded when tasks complete |

## 3. Hierarchy and identification
- Parent chain: IEC → TC → SC → WG (or PT/MT); TC 100 → TA → WG ("Nomination of a Convenor for TC 100/TA 15/WG 2", TC 100 votes page); IEC → SyC (flat); IEC → SEG (flat); ISO+IEC → JTC → SC → WG (ISO/IEC JTC 1/SC 25 shows a work programme, so WGs exist below JTC SCs). Depth is two to four.
- Display references copied from the list page: "TC 1", "SC 3C", "PC 126", "PC 130", "SyC AAL", "SyC Smart Energy", "SEG 15", "CIS/A", "ISO/IEC JTC 1", "ISO/IEC JTC 1/SC 29", "IEC/ISO JTC 3", "IEC/ISO JTC 3/JSC 3A", "ISO/IEC JTC 4". The list writes SCs without the parent ("SC 3C"); our data writes "TC 86/SC 86B".
- Style guide forms (checked 2026-12-05): "IEC TC 114: Marine energy – Wave, tidal and other water current converters", "IEC SC 65E", "JWG 5", "ISO/IEC JTC 1/SC 25", "TC 4/WG 30".
- Identifier rules in the Directives: TC numbers are sequential and "shall not be allocated to another technical committee" after disbandment (1.5.8); SC designations are not reused unless the TC is completely restructured (1.6.3); a PC takes "the next available number in the technical committee/project committee sequence" (K.2), which is why PC 126, PC 127 and PC 130 to PC 133 sit inside the TC number range; SyCs have "a labelling assignment distinct from the TC numbering systems" (P.2.8).
- Internal identifier: the dashboard selects a committee by `FSP_ORG_ID` (TC 100 = 1297; the search-index title "TC 100/TA 18 Dashboard" shows FSP_ORG_ID 22351). The committee number is also the prefix of working documents ("100/4232/CD" on the TC 100 votes page; Directives Annex I example "64/1007A/CD").
- URI pattern: `https://www.iec.ch/dyn/www/f?p=103:<page>:::::FSP_ORG_ID:<id>` (pages 22, 23 and 26 fetched). A stable per-committee URI on the Drupal site: not established.
- Register completeness: the list page gives active TCs, SCs, PCs, CISPR subcommittees, SyCs and JTC 1 with publication and work-programme counts, plus a disbanded table; WGs, PTs and MTs are counted but not listed there (they appear on each committee dashboard).
- Our data (32,828 of 32,835 records carry one subdivision): 256 distinct names such as "TC 1", "TC 86/SC 86B", "TC 100/TA 20", "ISO/IEC JTC 1", "ISO/IEC JTC 1/SC 29", "PC 118", "SEG 4", "SyC SM", "SMB", "ACOS", "ISO/CASCO", "IECEE-CTL".

## 4. Lifecycle
- States published on the list page, in its own words: active units have no status column; the disbanded table has Status "Disbanded" (most rows), "Transformed" and "Obsolete".
- The Remark column carries the successor and sometimes the decision and date: "Work taken over by TC 2"; "Transformed into TC 108"; "TC 52 has been merged into TC 91 (Decision N° 105 taken at the CA of 1999-06-14/15 in Geneva and Decision N° 106/10 taken at the CA of 1999-10-21 in Kyoto)"; "Transformed to TC 112 in 2005-05 (see SMB/3019/QP and SMB/3019A/RV)"; PC 118 "SMB/6617/R DECISION 2018/03". Dates are therefore occasional, not systematic.
- Inconsistency observed: "SyC COMM" is listed as Disbanded on the TC/SC list with a long remark, and still appears under IEC Committees on the "List of Committees" page.
- Who decides (Directives): the SMB establishes and disbands TCs (1.5.1), transforms an SC into a TC (1.5.2), establishes and disbands SEGs and SyCs (1.2.8.1, P.2.1) and establishes PCs (1.10); a TC establishes SCs by two-thirds vote, ratified by the SMB (1.6.1); a committee establishes WGs, advisory and ad hoc groups (1.12, 1.13, 1.14).
- Automatic endings: PC disbanded once its standards are published (K.6); WG disbanded six months after its last project unless justified (1.12.4); SEG limited to 18 to 24 months (1.2.8.1).
- Re-establishing a disbanded committee follows the new-TC process (1.5.12). Maintenance of documents of a disbanded TC is assigned by the SMB to existing committees, and of a disbanded SC to its parent TC (1.5.13, K.7). Disbanded TCs and SCs stay in the register (the disbanded table); WGs do not.

## 5. Functions a unit has for a document
- Relaton data: the responsible committee is a contributor with role "author" and description "committee"; publishers are taken from the reference prefix ("IEC", "ISO", "CISPR", "IEEE", "ASTM" in `ABBREVS`, data_parser.rb).
- Document-level ext fields (iec_bibliographic_item.rb): `secretary` (a person's name), `function` (emc, safety, environment, quality-assurance: a class of document, not a committee function), `interest-to-committees`, `cen-processing`.
- Directives terms for "which body did what": secretariat prepares drafts and manages projects (1.9.2); the Chair decides to circulate an enquiry draft (2.5.7); Project Leader (2.1.8), Project Editor (2.1.9), WG Convenor (1.12.1); liaisons category A, B and C (1.17.2); JTC "administrative responsibility" (1.3.1.2); "lead" under Annex B modes 2 and 4; horizontal documents approved by the SMB (Annex M).
- Committee workflow documents seen on the TC 100 votes page: "Nomination of a Convenor for TC 100/TA 15/WG 2", "Nomination of a Technical Area Manager for TA 15", "P-member approval of a Category A liaison with NFC Forum".
- Posts named on IEC pages: Chair, Chair elect, Vice-Chair, Secretary, WG Convenor, WG Secretary, Technical Area Manager (TC 100 only).

## 6. Membership and posts
- Member categories: National Committees (IEC term; ISO says Member Bodies) as P-members or O-members of each committee (Directives 1.7.1); WG Experts appointed by P-members, category A liaisons and category C organizations (1.12.1); SyC R-members, "for a term of two years and can be renewed" (P.4.3.1.1); SEG open to everyone (1.2.8.2); liaisons A, B and C (1.17.2).
- Status changes with dates: a persistently inactive P-member becomes an O-member and may regain P-membership after 12 months (1.7.4). The SyC COMM remark records such changes in prose ("NC NL has been changed to O-member as of January 2023").
- Posts and tenures (Directives): Chair up to six years, extensions up to three, maximum nine (1.8.1); Vice-Chair up to three years per term, maximum nine (1.8.3); WG Convenor up to three-year terms, re-appointable without limit (1.12.1); secretariat allocated to a National Body that appoints the Secretary (1.9.1); change of secretariat needs 12 months' notice (1.9.3).
- Published membership lists with validity: per-committee dashboard "Structure" tab exists in the navigation; its content was not retrieved, so publication of P/O membership with dates is not established.

## 7. What we hold today
- relaton-iec `data_parser.rb#editorialgroup` writes `technical_committee: [{ name: reference, type: "technicalCommittee", number: first integer }]` from the IEC API field `committee.reference`; every kind is forced into one technical committee entry.
- relaton-data-iec (schema v1.5.6) serializes it as contributor → organization "International Electrotechnical Commission" → `subdivision type="technical-committee"` with `name` ("TC 100", "TC 86/SC 86B", "ISO/IEC JTC 1/SC 29") and `identifier content` ("100", or the display string for joint committees); there is no parent, no scheme and no status.
- `iec_bibliographic_item.rb` carries `function`, `updates_document_type`, `secretary`, `interest_to_committees`, `cen_processing`; `FUNCTION` is `%w[emc safety enviroment quality-assurance]` (typo "enviroment"), while the flavour validates `environment` (metanorma-iec validate.rb).
- metanorma-iec uses the standoc generic attributes `technical-committee`, `technical-committee-number`, `technical-committee-type`, `technical-committee-agency`, `subcommittee*`, `workgroup*` (with `_N` suffixes) and emits subdivisions "Technical committee", "Subcommittee", "Workgroup" with identifiers such as "A 1" and a `type="full"` chain "A1 11/B1 21/C1 31" (base_spec.rb lines 135-170).
- Missing: SyC, PC, SEG, TA, CISPR and JTC as kinds; a parent edge; any lifecycle fact; secretariat and members as unit facts.

## 8. Proposal for the relaton org-unit record
- kind: tc, sc, project-committee, systems-committee, evaluation-group, working-group, project-team, maintenance-team, technical-area, joint-technical-committee, joint-subcommittee, special-committee, advisory-committee, board; standing for TC, SC, SyC, JTC, boards; time-bound for PC, SEG, WG, PT, MT.
- identifiers: scheme `iec-reference` ("TC 1", "SC 3C", "TC 86/SC 86B", "PC 126", "SyC AAL", "SEG 15", "ISO/IEC JTC 1/SC 29"); `iec-number` ("100") for TC, SC, PC; `iec-org-id` ("1297") from the dashboard; `jtc-reference` with the ISO-side reference for joint committees.
- names: English title from the list ("Terminology", "Audio, video and multimedia systems and equipment"); French title exists on IEC pages but was not retrieved (not established).
- status: active, disbanded, transformed, obsolete (the SDO's words), each with validity where the Remark gives a date, otherwise dated from the SMB decision document named in the Remark.
- parent: chain from the reference (TC 86/SC 86B → TC 86); SyC and SEG parent IEC; JTC parents ISO and IEC.
- secretariat and members: P-members and O-members as national bodies with validity; posts Chair, Vice-Chair, Secretary, Convenor with term dates.
- liaisons: categories A, B and C (Directives 1.17.2), reviewed at least annually (1.17.7).
- lifecycle events: formation (SMB decision), disbandment, merger ("merged into TC 91"), transformation ("Transformed into TC 108"), transfer of documents (1.5.13), with `decidedBy` SMB or TC and the decision reference.
- source feed: the TC/SC list page (active and disbanded tables), the "List of Committees" page, per-committee dashboard pages keyed by FSP_ORG_ID.

## 9. Open questions
- Does the IEC web API or an open data feed expose committees with P/O membership, secretariat and dates, as the ISO open data feed does? Not established.
- Is the Technical Area a defined kind (it appears only under TC 100) and are current TAs published anywhere besides the dashboard?
- Which body decides a "Transformation" versus a "Disbanded" outcome, and is the date recorded in a decision document we can parse?
- How should the two list spellings ("CIS/A" and "CISPR/CIS/A") and the two SC spellings ("SC 3C" and "TC 86/SC 86B") be normalised into one identifier grammar?
- Should ISO/IEC JTC 1 and its SCs be owned by the ISO register, the IEC register, or both with a shared unit URI?
