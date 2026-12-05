# 3GPP — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

All web sources below were checked on 2026-12-05 unless another date is quoted from the page itself.

## 1. Sources consulted
- 3GPP "The Technical Specification Groups (TSGs)": https://www.3gpp.org/specifications-groups
- 3GPP "Closed Groups": https://www.3gpp.org/3gpp-groups/closed-groups
- 3GPP RAN WG2 page (scope, terms of reference, links): https://www.3gpp.org/3gpp-groups/radio-access-networks-ran/ran-wg2
- 3GPP "history of Officials for group: 3GPP RAN 2 ("R2")": https://www.3gpp.org/ftp/Specs/html-info/TSG-WG--R2--officials.htm
- 3GPP "Project Coordination Group (PCG)": https://www.3gpp.org/about-us/project-coordination-group
- 3GPP Working Procedures, 13 November 2026 (PDF, 44 pages): https://www.3gpp.org/ftp/Information/Working_Procedures/3GPP_WP.pdf
- Local code: /Users/mulgogi/src/relaton/relaton-3gpp/lib/relaton_3gpp/parser.rb, bibliographic_item.rb, data_fetcher.rb, release.rb
- Local data: /Users/mulgogi/src/relaton/relaton-data-3gpp/data (92,289 YAML files) and current.yaml (source "status_smg_3GPP_2023-03-31_08h28-CET.zip"), counted with rg
- Flavour: no metanorma-3gpp repository exists under /Users/mulgogi/src/mn (checked with ls and find on 2026-12-05)

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Project Coordination Group (PCG) | board (highest decision body) | standing | 3GPP (Organizational Partners) | "The PCG is the highest decision making body in 3GPP"; "The PCG has one ad hoc subgroup, responsible for the 3GPP Working Procedures" |
| Technical Specification Group (TSG): CT, RAN, SA | technical committee | standing | PCG | Closed TSGs: CN, GERAN, T; Article 11: "3GPP shall consist of a Project Co-ordination Group (PCG) and Technical Specification Groups (TSGs). The Technical Specification Groups may establish Working Groups if required." |
| Working Group (WG), e.g. RAN WG2, CT WG1, SA WG5 | working group | standing | TSG | RAN WG1 to WG5, RAN AH1; SA WG1 to WG6; CT WG1, WG3, WG4, WG6 |
| Ad hoc group, e.g. "RAN AH1" (ITU-R Ad Hoc) | ad hoc group | time-bound (not established) | TSG | Listed under TSG RAN |
| Sub Working Group (SWG) | sub-working group | time-bound (defined ToR) | WG | Article 36: "A Working Group may establish a Sub Working Group (SWG) with defined Terms of Reference. The Working Group shall appoint a SWG Chair (and optionally a Vice Chair)." |
| Work Item | work item (not a body) | time-bound | TSG / WG | Has one or more Rapporteurs (Article 39) |
| Mobile Competence Centre (MCC), with "MCC Task Forces" | secretariat | standing | 3GPP | Article 54 "Support Team"; relaton address "3GPP Mobile Competence Centre, c/o ETSI" |
| Organizational Partners (OPs), e.g. ETSI, CCSA, TTA | partner organization | standing | — | "3GPP OP" column on the officials page |
| Market Representation Partners (MRPs); Individual Members (IMs) | partner organization; individual member | — | — | Articles 7, 8; "Maintenance of the TSG voting list of Individual Members" (TSG tasks) |

## 3. Hierarchy and identification
- Chain: PCG → TSG → WG → SWG; "The TSGs periodically report to the Project Coordination Group (PCG)"; "Each TSG has the responsibility to prepare, approve and maintain the specifications within its terms of reference, may organize their work in Working Groups" (PCG page). Depth three, four with SWGs.
- References copied from pages: "TSG RAN", "RAN WG2", "RAN2", "CT WG1", "SA WG6", "RAN AH1"; the spec-status database uses the short codes "R2", "R1" to "R6", "C1", "C3", "C4", "C6", "S1" to "S6", plenary codes "RP" (RAN), "CP" (CT), "SP" (SA), "GP" (GERAN, closed), "N1" to "N5" (TSG T, closed).
- Code grammar in 3GPP's own URLs: `TSG-WG--R2--officials.htm`, `TSG-WG--R2.htm` (specifications), `TSG-WG--R2--wis.htm` (SIDs and WIDs); closed groups use `TSG-WG--np`, `--n1` to `--n5`, `--c5`, `--gp`, `--r6`, `--tp`, `--T1` to `--T3`.
- Document prefixes name the unit whose meeting tabled a document: "The latest terms of reference were approved at RAN#91-e in document RP-210785" (RAN plenary document); the full prefix convention is not stated on the fetched pages (not established).
- URI patterns: `https://www.3gpp.org/3gpp-groups/<tsg-slug>/<wg-slug>` (for example `/3gpp-groups/radio-access-networks-ran/ran-wg2`); FTP areas `https://www.3gpp.org/ftp/tsg_ran/WG6_legacyRAN`, `/ftp/tsg_cn`, `/ftp/tsg_geran`; officials history `https://www.3gpp.org/ftp/Specs/html-info/TSG-WG--<code>--officials.htm`.
- Register completeness: the TSG page lists every current TSG and WG with scope titles; the Closed Groups page lists closed TSGs and WGs with successors; SWGs are not listed (not established).
- Our data: 49 distinct editorial-group names; "prime" 85,711, "other" 9,641, "former" 0 occurrences; most frequent S5, C4, R4, C1, RP, S4, S2, S3, S1, C3, R3, R5, R2, R1, C6, S6, R6, CP, SP, GP, N1, N3, N4, N5, G1, G2, "G3new", T2, T3; the entry "Ritu" (12 records) is not identified on 3GPP pages (not established).

## 4. Lifecycle
- States in 3GPP's own words: "Closed Groups" (page title), "TSG CN was closed in March 2005, most of its work being transferred to the new TSG CT working groups", "TSG T was closed in March 2005, its work being transferred to TSGs RAN and CT. Terminal testing work went to RAN5", "TSG GERAN … On its closure, May 2016, the work was transferred to RAN6 (Closed in 2020, see below), with conformance test specifications going to WG RAN5", "WG RAN6 was closed, following RAN#88-e in June 2020. The GERAN work is transferred to TSG RAN", CT WG5 "On closure of the working group, maintanence of these specifications was transferred to TSG CT (plenary group) and future development was transferred to the Open Mobile Alliance".
- Who decides: TSGs create WGs and approve their terms of reference (Article 20); "The Chair of each TSG shall inform the PCG of all organizational changes concerning Working Groups and their officials. An up to date record of the 3GPP structure shall be maintained." (Article 49). Closure of a TSG itself: decided by the PCG or the Organizational Partners (not established from the fetched text).
- Officer terms: "Regular Elections for TSGs shall be held every two years in the first semester of odd numbered years"; "The TSG Chair and Vice Chairs shall be elected for a two year term of office" with a two-consecutive-term limit and exceptions; "Each TSG shall elect a maximum of three Vice Chairs"; "Each WG shall elect a maximum of two Vice Chairs"; Special Elections give a partial term; "Following election by the TSG, the TSG Chair and Vice Chairs shall be appointed by the PCG on the proposal of the TSG" (Article 22).
- Dates are published per officer: the RAN2 history gives "Elected / Re-elected", "Term of office ended" (a date or "(current)"), Name, Organization, 3GPP OP and Remarks such as "Elected at R2#123" and "Re-elected at RAN2#131 (second term)"; current entries "2025-08-30 (current) ZENG, Erlin CATT ETSI" and Secretary "(current) KIM, Kihun (3GPP Support)". Page note: "The 'elected' date is the date of the original election or of re-election. In the case of the Secretary, it is the date of appointment".
- Terms of reference are dated by meeting: "The latest terms of reference were approved at RAN#91-e in document RP-210785" (RAN2 page).
- Dissolved units remain published: Closed Groups page with "History of Officials" for each closed group (CN, CN1 to CN5, CT5, GERAN, RAN6, T, T1 to T3).
- Releases are a second time axis: "Release 21" down to "Release 1999" (navigation); relaton `Release` carries freeze meetings, project start and end, and a `defunct` flag (release.rb).

## 5. Functions a unit has for a document
- Spec-status database columns read by relaton: "WG prime", "WG other", "former WG" (parser.rb `parse_editorialgroup`), serialized as `ext/editorialgroup` entries with `type` prime, other or former; the function of a WG for a specification is therefore "prime responsibility", "shared responsibility" or "former responsibility".
- Rapporteur: "One or more persons shall be named as Rapporteur for the proposed Work Item, and the Rapporteur shall act as the prime contact point on technical matters and for information on progress throughout the drafting phases" (Article 39); the "temp-status" table columns `rapporteur` and `rapp org` become a person contributor with role "author" and an affiliation (parser.rb `parse_contributor`).
- TSG functions: "The TSGs shall prepare, approve and maintain the 3GPP Technical Specifications and Technical Reports" (Article 20); "Development, approval and maintenance of Technical Specifications and Technical Reports" (TSG page); PCG "final adoption of 3GPP Technical Specification Group work items, to ratify election results".
- Coordination: "The System Aspects TSG shall have a particular responsibility for the technical co-ordination of work being undertaken within 3GPP" (Article 42).
- Publisher: contributor organization "3rd Generation Partnership Project" with roles author and publisher (parser.rb); liaison statements are a published document type ("Liaisons Statements", "Liaisons in to PCG", "IETF/IEEE Coordination").
- Withdrawal: `withdrawn == "1"` in the spec-release table becomes document stage "withdrawn"; it is a document state.

## 6. Membership and posts
- Membership categories: Organizational Partners (Article 6), Market Representation Partners (Article 7), Individual Members (Article 8); "Maintenance of the list of Individual Members eligible to vote within the TSG (Voting Members)"; Article 35 "TSG and WG Voting Membership List".
- Posts: TSG Chair, TSG Vice Chairs (max three), WG Chair, WG Vice Chairs (max two), Secretary (appointed), Convenor (appointed by the TSG when a WG is created; the RAN2 history shows a "Convenor" period 1998 to 1999 before the first Chair), SWG Chair and optional Vice Chair, Work Item Rapporteur.
- Diversity rule: "A WG shall not have more than 1 elected leader (WG Chair or WG Vice Chair) from IMs with the same Corporate OP" (Article 22.2).
- Names, employers and the OP are published with validity in the officials history (RAN2: Chair, Vice Chair, Secretary sections; OP values seen: ETSI, CCSA, TTA). Current chairs named on the TSG page: "Peter Schmitt, Chair TSG CT", "Puneet Jain, Chair TSG SA", "Younsun Kim, Chair TSG RAN" (Calgary, Nov. 18, 2026).
- Voting-member lists per TSG with validity: the Working Procedures require them; whether they are public was not established.

## 7. What we hold today
- relaton-3gpp `BibliographicItem` (bibliographic_item.rb) adds `radiotechnology`, `common_ims_spec` and `release`; `editorialgroup` is the generic `RelatonBib::EditorialGroup` of `TechnicalCommittee` wrapping a `WorkGroup(name, type)`.
- `parser.rb#parse_editorialgroup` emits one entry for "WG prime" (type prime), one for "WG other" (other) when not "-", and one for "former WG" (former); the WG is identified by its short code only ("R2"), with no TSG parent; the TSG is never recorded.
- `data_fetcher.rb` reads the Access database "status_smg_3GPP.mdb" from the 3GPP FTP "/Information/Databases/Spec_Status/" (tables Specs_GSM+3G, Specs_GSM+3G_release-info, Releases, temp-status); current.yaml records the snapshot "status_smg_3GPP_2023-03-31_08h28-CET.zip".
- Data (v1.2.9 records): `ext/editorialgroup: [{name: R2, type: prime}]`; the rapporteur person appears as a contributor with role author and an affiliation organization (for example Ericsson) but without the role name "rapporteur".
- Flavour: there is no metanorma-3gpp flavour locally, so no Metanorma attribute carries a 3GPP unit.

## 8. Proposal for the relaton org-unit record
- kind: board (PCG), technical-committee (TSG), working-group, ad-hoc-group, sub-working-group, secretariat (MCC), partner-organization (OP, MRP). Standing: PCG, TSG, WG, MCC; time-bound: SWG, ad hoc group.
- identifiers: scheme `3gpp-wg-code` ("R2", "S5", "C4", "RP", "CP", "SP", "GP", "N1"), `3gpp-wg-name` ("RAN WG2", "CT WG1"), `3gpp-tsg` ("RAN", "CT", "SA", "CN", "GERAN", "T"), `3gpp-url-code` ("TSG-WG--R2") as used in the officials and specification URLs.
- names: "RAN2 – Radio Layer 2 and Radio Layer 3 RRC", "Radio Layer 2 and Radio layer 3 Radio Resource Control" (TSG page), English only.
- status with validity: active; closed, with the closing date and meeting where the page gives them ("March 2005", "May 2016", "following RAN#88-e in June 2020").
- parent: WG → TSG → PCG; SWG → WG; RAN AH1 → TSG RAN.
- members and roles: Chair, Vice Chair, Secretary, Convenor, SWG Chair, Rapporteur, each with elected date, term end or open, employer, "3GPP OP", and the remark meeting reference.
- document functions: prime-responsibility, other-responsibility, former-responsibility (the database's own three columns); rapporteur (person); author and publisher (3GPP).
- lifecycle events: creation of a WG with ToR approval and Convenor appointment (Article 20), closure with work transfer to named successors, election, re-election, appointment by the PCG, partial term after a Special Election.
- source feed: the spec-status database (WG responsibility and rapporteur), the TSG and Closed Groups pages, the officials history pages, the Working Procedures PDF.

## 9. Open questions
- Which unit does the code "Ritu" (12 records in our data) denote, and are "G3new" and "T2" current or legacy codes?
- Are TSG and WG voting-membership lists public, and in what format?
- Should releases (with freeze meetings and a defunct flag) be modelled as units, as time axes, or only as document attributes?
- Who records SWGs, and where are their terms of reference published?
- Since no Metanorma flavour exists for 3GPP, should the register still carry 3GPP units for the benefit of cross-references from other flavours?
