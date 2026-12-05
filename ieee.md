# IEEE-SA — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

All web sources below were checked on 2026-12-05 unless another date is quoted from the page itself.

## 1. Sources consulted
- IEEE SA "About the IEEE SA Standards Board (SASB)": https://standards.ieee.org/about/sasb/
- IEEE SA "About the New Standards Committee (NesCom)": https://standards.ieee.org/about/sasb/nescom/; "Standards Review Committee (RevCom)": https://standards.ieee.org/about/sasb/revcom/; "Board of Governors (BOG)": https://standards.ieee.org/about/bog/; "About Us": https://standards.ieee.org/about/
- "Society Liaisons to the IEEE SA Standards Board" (PDF, "Updated on 27 March 2026"): https://standards.ieee.org/wp-content/uploads/import/governance/sasb/liaison.pdf
- IEEE SA Standards Board Operations Manual, Clause 5 "Standards development": https://standards.ieee.org/about/policies/opman/sect5
- IEEE Technology Navigator, "Standards Coordinating Committees": https://technav.ieee.org/topic/standards-coordinating-committees
- IEEE 802 LMSC: https://www.ieee802.org/; Sub-Committees and Standing Committees: https://www.ieee802.org/802SC.shtml; Liaisons: https://www.ieee802.org/liaisons.shtml; 802.11 WG: https://www.ieee802.org/11/; officers: https://www.ieee802.org/11/officers.html
- Local code: /Users/mulgogi/src/relaton/relaton-ieee/lib/relaton_ieee/editorial_group.rb, balloting_group.rb, idams_parser.rb, xml_parser.rb, ieee_bibliographic_item.rb
- Local data: /Users/mulgogi/src/relaton/relaton-data-ieee/data (11,787 YAML files, counted with rg)
- Local flavour: /Users/mulgogi/src/mn/metanorma-ieee/lib/metanorma/ieee/front.rb, lib/isodoc/ieee/metadata.rb; spec/metanorma/base_spec.rb; /Users/mulgogi/src/mn/mn-samples-ieee/sources/p987.6/document.adoc

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| IEEE SA Board of Governors (BOG) | board | standing | IEEE SA | "directs the IEEE Standards Association (IEEE SA)"; may "establish and disband committees" |
| IEEE SA Standards Board (SASB) | standards board | standing | BOG ("Established and appointed by the IEEE SA Board of Governors") | "gives final approval to IEEE standards prior to publication" |
| New Standards Committee (NesCom) | oversight committee (project approval) | standing | SASB | Examines PARs and "makes recommendations to the IEEE SA Standards Board regarding approval" |
| Standards Review Committee (RevCom) | oversight committee (standard approval) | standing | SASB | "makes recommendations on the approval or disapproval of standards" |
| Audit Committee (AudCom), Patent Committee (PatCom), Procedures Committee (ProCom) | oversight committee | standing | SASB | Linked from the SASB page; AudCom accepts committee P&P |
| Awards Committee, Registration Authority Committee (RAC), Industry Connections Committee (ICCom), Entity Collaborative Activities Governance Board | board / committee | standing | BOG | Linked from the BOG page |
| Society (e.g., IEEE Power and Energy Society, IEEE Computer Society); Council (e.g., Nanotechnology Council, Sensors Council) | society / council | standing | IEEE (Technical Activities) | Not under IEEE SA; they "liaise" to the SASB (liaison PDF) |
| Standards Committee (e.g., "LAN/MAN Standards Committee of the IEEE Computer Society" C/LM; "Software & Systems Engineering Standards Committee" C/S2ESC) | standards committee (sponsor) | standing | Society or Council, or the SASB | Defined in SASB Bylaws 5.2.2 (Operations Manual 5.1); submits PARs, supervises projects, maintains standards |
| Standards Coordinating Committee (SCC) | standards committee (cross-society) | standing | SASB | "standing bodies within the IEEE … The IEEE SA Standards Board establishes SCCs"; "reports directly to the SASB" |
| Society standards board or committee (e.g., "Standards Activities Board of the IEEE Computer Society" C/SAB; "Standards Development Board" COM/SDB, VT/SDB; "Standards Development Committee" EMC/SDCom) | society standards board | standing | Society or Council | Intermediate layer between a Society and its standards committees |
| Society technical committee, department or panel (e.g., "Transformers" PE/TR, "Switchgear" PE/SWG, "Gyro Accelerometer Panel" AES/GA, "Industrial Power Conversion Systems Department" IAS/IPCSD) | technical committee | standing | Standards Committee / Society | The layer our data names most often |
| Working Group (WG), e.g. IEEE 802.11 Working Group | working group | standing (can hibernate) | Standards Committee or SCC | "If a Working Group (WG) was created for technical development work on a standard" (Operations Manual 5.1.2.1 n) |
| Task Group (TG), e.g. TGbn | task group | time-bound (per amendment project) | WG | 802.11 page: TGbn, TGbp, TGbq, TGbr, TGbt active; "Inactive Task Groups" |
| Study Group (SG); PAR Study Group; Topic Interest Group (TIG) | study group | time-bound | Standards Committee, WG | "A PAR Study Group is a subgroup of the Standards Committee or Working Group…" (5.2); 802.11 "AI Offload (AIO) SG", "UCM TIG" |
| Ad hoc committee (AHC); Chair's Advisory Committee (CAC) | ad hoc group | time-bound | WG / Standards Committee | 802.11 "Inactive Other Groups" lists AHCs; officers page lists CAC |
| Standing Committee (SC), e.g. 802 "IETF Standing Committee", 802.11 "PAR Review SC" | standing committee | standing | WG (LMSC) | 802SC page: ISO/IEC/JTC1/SC6, IETF, ITU, Public Visibility, Wireless Chairs, YANG, History SCs |
| Technical Advisory Group (TAG), e.g. 802.18 Radio Regulatory TAG | advisory group | standing | 802 LMSC | 802.18 and 802.24 |
| Balloting group (individual or entity) | ballot pool | time-bound (per ballot) | Standards Committee | relaton `BallotingGroup::TYPES` individual, entity; Operations Manual 5.2 "the type of Standards Association balloting group" |
| Industry Connections activity | industry program | time-bound | IEEE SA (CAG, ICCom) | metanorma-ieee sets working-group "IEEE SA Industry Connections activity" for industry-connection reports |

## 3. Hierarchy and identification
- Chain: IEEE SA BOG → SASB → NesCom, RevCom, AudCom, PatCom, ProCom, SCCs; Society or Council → society standards board → Standards Committee (or directly) → WG → TG, SG, TIG, SC, AHC. 802: IEEE Computer Society → LAN/MAN Standards Committee (C/LM, "IEEE 802 LMSC") → 802.1, 802.3, 802.11, 802.15, 802.18, 802.19, 802.24 → TGs and SGs. Depth four to six.
- No numeric unit identifiers are published. Identification is by name plus acronym: Society acronyms (PE, C, COM, EMB, VT, IAS, IM, AES, CTS, EMC, NTC, SEN, TEC, CRFID) and committee acronyms built as `<society>/<committee>`: "C/LM", "C/S2ESC", "C/SAB", "PE/TR", "PE/SWG", "PE/SPDHV", "COM/SDB", "EMB/11073", "IAS/IPCSD", "IM/ST" (for "TC9 – Sensor Technology"), "AES/GA" (liaison PDF).
- Working groups are named by project number: "IEEE 802.11" (page title "IEEE 802, The Working Group Setting the Standards for Wireless LANs"), "802.3 Ethernet Working Group", "802.15 Wireless Specialty Network (WSN) Working Group"; task groups by amendment index "TGbn - Ultra High Reliability (UHR)".
- Projects carry PAR numbers; "Only the NesCom Administrator has the authority to assign project numbers" (Operations Manual 5.2).
- URI patterns: `https://www.ieee802.org/<n>/` for 802 WGs; `https://sagroups.ieee.org/<group>/` for society committees (the SCC14 report at sagroups.ieee.org/quscom/… appeared in search results; the site was not fetched); `https://technav.ieee.org/topic/...`; committee rosters on standards.ieee.org. A single public register of all Standards Committees, SCCs and WGs: not established (the IEEE myProject list needs a login).
- Our data (10,166 of 11,787 records with an editorial group): 326 distinct free-text committee strings such as "LAN/MAN Standards Committee of the IEEE Computer Society" (1,307), "Transformers of the IEEE Power and Energy Society" (713), "IEEE-SASB Coordinating Committees" (353), "Entity Collaborative Activities Governance Board of the IEEE SA Board of Governors" (61); spelling variants exist ("IEEE Power & Energy Society" versus "IEEE Power and Energy Society"; the former name "IEEE Power Engineering Society"; "IEEE 11073 Standards Committee" versus "IEEE 11073TM Standards Committee").

## 4. Lifecycle
- States in IEEE's own words: 802 keeps a "List of Hibernating and Disbanded Working Groups and Study Groups" and a "Hibernating Working Group websites" page; 802.11 keeps "Inactive Task Groups" and "Inactive Other Groups (became)" with successors ("VHT SG ⇨ TGac & TGad", "PAD SG (was ISD SG) ⇨ TGaq") and an "Officer Honor Roll" for previous officers.
- Normal life cycle: a Study Group becomes a Task Group once its PAR is approved ("No formal activity shall take place after six months from the day of the first meeting of the Working Group or PAR Study Group without formal submittal of a PAR", Operations Manual 5.2); the Task Group becomes inactive when its amendment is published (802.11 lists TGax, TGbe and others as inactive).
- A Standards Committee lives while its P&P are accepted: P&P "in force for five years" must be resubmitted or extended, otherwise "subject to administrative withdrawal" (5.1.1); AudCom recommends, the SASB accepts.
- Re-parenting is a recorded event: "Any PAR that includes a change of the Standards Committee shall be submitted … accompanied by letters of agreement from both the Standards Committee ceding responsibility and the Standards Committee accepting responsibility" (5.2); co-Standards Committee projects have a "primary Standards Committee" (5.1.2.2).
- Scope versions are dated: WG scopes on the 802SC page carry "2026 Revision"; the 802SC page shows "Last Update: July 13, 2026".
- Who decides: the BOG establishes and disbands its committees; the SASB establishes SCCs; NesCom recommends PAR approval; the SASB gives final approval to standards; the Standards Committee creates its WGs and approves WG P&P (5.1.2.1 n).
- Dates: rosters are per year ("2026 Standards Board", "2026 RevCom Roster"); officer term dates are not published on the fetched pages (not established); disbandment dates for IEEE-SA-wide committees are not published (not established; 802 is the exception).

## 5. Functions a unit has for a document
- Relaton: `EditorialGroup` carries `society`, `balloting_group` (type individual or entity), `working_group` and `committee` (array of strings); the data fills only `committee` (0 records with society, working-group or balloting-group).
- Flavour: the committee chain is a contributor with role "authorizer" and description "committee" (front.rb `committee_contrib_org_prep`), publisher "Institute of Electrical and Electronic Engineers"; `:balloting-group-type:` defaults to individual.
- IEEE's own terms for document functions: "Sponsor" (the Standards Committee that submits the PAR and the draft, Operations Manual 5.1.2.1); "balloting group" (individual or entity); "IEEE SA ballot" and "IEEE Public Review"; "NesCom" recommendation on the PAR; "RevCom" recommendation on the standard; "SASB approval" (flavour date type `ieee-sasb-approved`); 802 distinguishes "Completed WG Ballots" and "Completed SA Ballots".
- Posts named on 802 pages: Working Group Chair, 1st Vice Chair, 2nd Vice Chair, Secretary, Treasurer, Technical Editor, Assigned Numbers Authority, Standing Committee chairs, Task Group chairs, Study Group chairs, TIG Chair, "Liaison officials to non-IEEE 802 organizations" (IETF, WFA, WBA, WAA, 3GPP, BT SIG) and "to IEEE 802 groups" (802.15, 802.18); "Chair's Advisory Committee (CAC)".
- Document-level relation types in relaton data (idams_parser.rb): standard_status, standard_modified (Active, Inactive; Draft, Withdrawn) describe the document, not the unit.

## 6. Membership and posts
- Individuals are the members: SASB "consists of no fewer than 18 or more than 26 voting members. They must be IEEE and IEEE SA members. In addition, an IEEE Technical Activities Board Liaison serves as a voting member"; NesCom "at least 12 but no more than 18 IEEE SA members"; RevCom "Members are composed of Standard Board members and other qualified volunteer engineers".
- Officers published per year: SASB "2026 Standards Board — Officers: Chair (Lei Wang), Vice Chair (Jon Rosdahl), Past Chair (David Law), Secretary, non-voting (Alpesh Shah); Members … Edward Au [TAB Rep.] …"; RevCom "2026 RevCom Roster — Chair (Keith Waters)".
- WG officers are published with affiliation and contact (802.11 officers page: "Robert Stacey (Intel) Working Group Chair"; "Jon Rosdahl (Qualcomm) Treasurer"); the 802.11 site has a "Members" page; previous officers are on an honor roll.
- Entities: "IEEE SA Entity Membership" exists (navigation), entity balloting groups exist, and "Entity Collaborative Activities Governance Board of the IEEE SA Board of Governors" appears in our data; rules for entity membership were not fetched (not established).
- Validity: rosters are dated by year only; term start and end dates are not published on the fetched pages (not established).

## 7. What we hold today
- relaton-ieee `EditorialGroup` (editorial_group.rb): `society`, `balloting_group` (BallotingGroup with `type` individual or entity and `content`), `working_group`, `committee` (required array of strings); serialized under `ext/editorialgroup`.
- `idams_parser.rb#parse_editorialgroup` is `@doc.editorialgroup { |committee| EditorialGroup.new committee: committee }`: only the free-text committee string from the IEEE IDAMS feed is captured; `society`, `working_group` and `balloting_group` are never filled by the fetcher.
- Data: 326 distinct strings of the shape "<committee> of the IEEE <Society>" or "<Society>" alone, with HTML entities ("&amp;") and spelling variants; no acronym, no parent object, no status.
- metanorma-ieee attributes: `society`, `balloting-group`, `balloting-group-type` (individual or entity, default individual), `working-group`, `committee` (with `_N` suffixes), plus the standoc `technical-committee-number`, `subcommittee`, `workgroup-number`; emitted as nested subdivisions "Society", "Balloting group" (subtype entity or individual), "Working group", "Committee" under role "authorizer" (base_spec.rb lines 165-190); isodoc/ieee/metadata.rb reads them back for the cover.
- Missing: an acronym or any identifier, the society board layer, TG and SG levels, hibernating and disbanded states, officer posts.

## 8. Proposal for the relaton org-unit record
- kind: board, standards-board, oversight-committee, standards-committee, coordinating-committee, society-standards-board, technical-committee, working-group, task-group, study-group, topic-interest-group, ad-hoc-group, standing-committee, advisory-group, ballot-pool. Standing: everything except task-group, study-group, topic-interest-group, ad-hoc-group and ballot-pool.
- identifiers: scheme `ieee-acronym` ("C/LM", "PE/TR", "COM/SDB", "EMB/11073"), `ieee-project` ("802.11", "P802.11bn") for WGs and TGs, `ieee-par` for projects; display name "IEEE 802.11 Working Group", "LAN/MAN Standards Committee of the IEEE Computer Society".
- names: English only; variant spellings recorded as name aliases with validity where the data shows the change (former "IEEE Power Engineering Society").
- status: active, hibernating, disbanded, inactive (the SDO's words), with validity from the "Last Update" or roster year where known.
- parent: Society or Council → standards board → Standards Committee → WG → TG or SG; SCC → SASB; 802 LMSC → IEEE Computer Society.
- secretariat: IEEE SA staff (program manager) where known; members: individuals with affiliation; posts: Chair, Vice Chair, Secretary, Treasurer, Technical Editor, Assigned Numbers Authority, Liaison official.
- document functions: sponsor (Standards Committee), balloting-group type, PAR recommendation (NesCom), standard recommendation (RevCom), final approval (SASB), with the `ieee-sasb-approved` date.
- lifecycle events: PAR approval and SG → TG transition, WG hibernation and disbandment, P&P acceptance and administrative withdrawal, change of Standards Committee (letters of agreement).
- source feed: IDAMS (committee strings), the Society Liaisons PDF (acronyms), 802 LMSC pages (WG structure, officers, disbanded lists), standards.ieee.org rosters.

## 9. Open questions
- Is there a public machine-readable list of Standards Committees, SCCs and Working Groups with acronyms (myProject requires a login), or is the Society Liaisons PDF the only published acronym list?
- Which unit should a document cite when our data holds "Transformers of the IEEE Power and Energy Society": the technical committee PE/TR, the standards committee, or the Society?
- Where are disbandment dates and former names of society committees recorded, outside IEEE 802?
- Should the SASB, NesCom and RevCom be register units with document functions (approval, recommendation) or only governing bodies?
- How should "IEEE-SASB Coordinating Committees" (353 records) be resolved: an SCC, a group of SCCs, or an unknown sponsor?
