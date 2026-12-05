# OGC — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- OGC, "Committees that Drive Innovation", https://www.ogc.org/our-committees/, fetched 2026-12-05.
- OGC, "Standards Working Groups (SWGs)", https://www.ogc.org/standards/technical-committee/standards-working-groups/, fetched 2026-12-05.
- OGC, "Domain Working Groups (DWGs)", https://www.ogc.org/standards/technical-committee/domain-working-groups/, fetched 2026-12-05.
- OGC site WordPress REST API for the SWG list, https://www.ogc.org/wp-json/wp/v2/standards-working-gr (X-WP-Total 62) and the area taxonomy /wp-json/wp/v2/standards-working-groups-tag, fetched 2026-12-05.
- OGC site menus (Membership categories; Governance: Board, Team, Bylaws, Committees, Policies & Procedures), read from the HTML of the pages above, 2026-12-05.
- OGC 05-020r27 "Technical Committee Policies and Procedures" (edition 27.0, issued 2019-05-29, published 2019-06-03, external id http://www.opengis.net/doc/pol/tcpnp/27.0), local copy /Users/mulgogi/src/mn/mn-samples-ogc/sources/05-020r27/document.xml (line numbers below are of the tag-stripped text).
- Local code: /Users/mulgogi/src/relaton/relaton/lib/relaton/ogc/scraper.rb, ext.rb; /Users/mulgogi/src/mn/metanorma-ogc/lib/metanorma/ogc/front.rb; /Users/mulgogi/src/mn/mn-samples-ogc/sources.

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Open Geospatial Consortium (OGC); Board of Directors | the SDO and its board | standing | — | the Board hears final appeals (05-020r27, line 750) |
| Strategic Member Advisory Committee (SMAC) | advisory committee of a membership class | standing | Board | "a forum for Strategic members to guide and influence OGC's planning" |
| Planning Committee (PC) | planning committee / approval board | standing | Board | "approves Technical Committee recommendations for the adoption and release of OGC standards"; recommends and votes on Board appointments |
| Technical Committee (TC) | technical committee (the whole voting membership) | standing | PC / Board | "made up of all members of the OGC with voting privileges available to Voting members and above"; the TC Chair (TCC) facilitates |
| OGC Architecture Board (OAB) | architecture board | standing | TC (elected) | "maintains consistency of the OGC Standards Baseline"; "Membership of the OAB is by election" |
| Standards Working Group (SWG), e.g. OGC API – Features SWG (FeatAPI SWG), CityGML SWG | standards working group (drafting and maintenance) | "By default, OGC SWGs are persistent until the SWG elects to become inactive or disband" (line 373); a charter may set otherwise | TC | "consist of OGC members. They consider revisions to existing OGC Standards and bring new ones forward for adoption" |
| Domain Working Group (DWG) | domain / requirements working group | standing; time-bound — not established | TC | "do not work on OGC Standards process submissions, candidate standards, or revisions to existing OGC Standards" |
| Ad-hoc group / submission team | exploratory group (writes a charter) | time-bound | TC | "For a Standards Working Group (SWG) charter, the ad-hoc is the submission team" (line 332) |
| Sub-group chair posts: Chair, Co-chair, Convener, WG Chair | posts | follows the group | SWG/DWG | Chair and Co-chair "must be from different Member organizations" (line 396) |
| OGC Innovation Program bodies (Testbeds, Pilots, Building Blocks, Initiatives) | project programmes | time-bound | OGC | site menu; relation to the TC not established here |

## 3. Hierarchy and identification
- Chain: Board → PC → TC → SWG / DWG (sub-groups and sub-committees "support the TC's work"); the OAB is elected by the TC; the SMAC sits beside the PC.
- Formation path (05-020r27, lines 326–345): ad-hoc meeting → draft Charter (mission, scope, roles, responsibilities) → TCC comments → member comment period → TC vote to approve formation → TC recommendation → PC approval of the new sub-group.
- Identifier scheme: none for units. A working group is named with its abbreviation in parentheses — register titles such as "3D GeoVolumes SWG (3DGeoVol SWG)", "OGC API – Processes SWG (OAPIProc SWG)", "Features API SWG (FeatAPI SWG)"; slugs such as `citygml-swg-citygml-swg`. Documents carry a number ("14-065r2", "05-020r27") but no unit code.
- Canonical URI: https://www.ogc.org/standards-working-gr/<slug>/ (e.g. https://www.ogc.org/standards-working-gr/features-api-swg-featapi-swg/); the REST record id is an integer (e.g. 19925).
- Register: the SWG page says "filter the 57 groups by area"; the REST endpoint returns 62 records (checked 2026-12-05; the difference is not explained). DWGs: "38 groups" by area (Community, Science and Technology). Each record carries title, description, area tags and dates (date, modified).

## 4. Lifecycle
- States in the SWG's own words (05-020r27): "persistent", "inactive", "disband"; "the SWG will be dissolved" if no Chair can be found (line 407). "Inactive Subgroups" (line 321–322): "The TCC will provide a list to the TC at least once a year of those subgroups that have not met in the previous 12 months. The TC will then vote to determine if these groups should be continued, disbanded or possibly combined with more active groups."
- Who decides: the TC (by vote) for continuation, disbandment or combination; the PC approves creation on TC recommendation; Chair/Co-chair elected by the SWG's voting members without TC or PC approval.
- Member-level state inside a SWG: a voting member who misses two consecutive votes "shall be deemed as inactive" and does not count toward quorum; may switch to "Observer" (line 412).
- Dates: the register gives date and modified per SWG page but no charter date, inactive date or disbandment date; whether disbanded SWGs remain listed is not established.

## 5. Functions a unit has for a document
- SWG: edits a candidate standard and processes Change Request Proposals ("A primary function of a Standards Working Group (SWG) is to edit a candidate standard …", document.xml line 1747 of the local 05-020r27 copy); maintains the standard after adoption.
- TC: votes adoption of OGC standards; PC: approves release; OAB: evaluates candidate standards for compliance with the OGC Modular Specification.
- DWG: authors requirements and discussion documents (not standards).
- Joint activity: an OGC SWG may be chartered jointly with an Authoritative SDO such as ISO/TC 211 (line 744) — a liaison type rather than a function.
- Our model writes a fixed subdivision "technical" under a contributor role "committee" for every document (relaton ogc/scraper.rb:70–86).

## 6. Membership and posts
- Membership classes (site): Commercial, Nonprofit/NGO, Government, Academic, Individual; voting classes in the P&P: "Strategic, Principal, and Technical Committee Members" (line 92), one vote per Member organization.
- SWG membership: "OGC members"; charter members become "voting members" (line 391); "Observer" status exists (line 412). DWG participation rules were not read.
- Posts: TCC; SWG Chair and Co-chair; Convener (chairs the charter phase); WG Chair (agenda duty, line 164). Whether the public page names the current chair per SWG: the REST content fields do not include a chair; the HTML page per SWG was not read.

## 7. What we hold today
- relaton ogc/scraper.rb:70–86: hard-codes the contributor — role author with description "committee", organization "Open Geospatial Consortium" (abbr. OGC) with a subdivision type "technical-committee" and the name "technical". The real SWG is never recorded.
- metanorma-ogc front.rb:83–91: `metadata_committee_types` = committee, subcommittee, workgroup; `:committee:` defaults to "technical"; `:workingGroup:` → `:workgroup:`; samples set `:committee: technical` (14 samples) or `Technical Committee` (1), with `:workingGroup:` empty.
- The resulting XML is `<editorialgroup><committee>technical</committee><workgroup/></editorialgroup>` (mn-samples-ogc/sources/14-065r2/document.xml).
- Missing: SWG name and abbreviation, the DWG, chair/co-chair, charter state (persistent or not), TC/PC/OAB roles for a document.

## 8. Proposal for the relaton org-unit record
- kind: `ogc:board`, `ogc:smac`, `ogc:pc`, `ogc:tc`, `ogc:oab`, `ogc:swg` (standing by default, charter may make it time-bound), `ogc:dwg`, `ogc:ad-hoc` (time-bound), `ogc:program` (Innovation Program).
- identifiers: scheme `ogc-slug` (register slug `features-api-swg-featapi-swg`), scheme `ogc-wg-abbrev` ("FeatAPI SWG"), scheme `ogc-rest-id` (19925); any register id is ours.
- names: en (title as published, abbreviation in parentheses).
- status assignments: active / inactive / disbanded, each with the TC vote as `decidedBy`; creation from charter approval; snapshot date from the REST record's modified date.
- parent: SWG and DWG → TC; OAB → TC (elected); PC → Board.
- members: organizations by membership class with vote eligibility; persons as chair, co-chair, convener, observer; the two-miss inactivity rule as a member-status event.
- liaison types: joint SWG with an Authoritative SDO (ISO/TC 211).
- functions on documents: edited-by (SWG), adopted-by (TC), released-by (PC), evaluated-by (OAB).
- source feed: the SWG and DWG list pages via the WordPress REST API plus the charter PDFs.

## 9. Open questions
- Why does the SWG page say 57 groups while the REST endpoint returns 62 records? Not established.
- Is there a DWG register with the same record shape, and how many DWGs exist today? 38 per the page; the API type for DWGs was not located.
- Do disbanded SWGs stay in the register with a status, or are records removed? Not established.
- Where are charters (with the persistence clause) published per SWG, and is the current chair listed? Not established.
- Should the OGC Innovation Program bodies (Testbeds, Pilots) be units or project records? Open.
