# BSI — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- BSI Standards Development portal, committee pages (read through a reader service; direct HTTP requests redirect in a loop), all checked 2026-12-05:
  - SPSC — Standards Policy and Strategy Committee, https://standardsdevelopment.bsigroup.com/committees/50002034
  - L/1 (electrotechnical coordination committee), https://standardsdevelopment.bsigroup.com/committees/50001580
  - GEL/9 — Railway Electrotechnical Applications, https://standardsdevelopment.bsigroup.com/committees/50001569
  - GEL/9/2 — Rolling stock, https://standardsdevelopment.bsigroup.com/committees/50002309
  - Other committee pages located by search only (not fetched): GEL/3, GEL/20, GEL/50, DEF/1, ART/1,
    ICT/4, IST/33, IST/38, NFE/8, B/540/8, CPIN/1, FMW/1, ZZ/1 (committees/50079215, "Generic
    committee reference used for BSI Standards Solutions"), and the proposal projects 9026-13198
    ("New national mirror committee EVS/1") and 9026-14206 ("Proposal for a new national committee on
    Responsible AI").
- Local code and documents: /Users/mulgogi/src/relaton/relaton/lib/relaton/bsi/scraper.rb; /Users/mulgogi/src/mn/metanorma-bsi/README.adoc (lines 165–177); /Users/mulgogi/src/mn/metanorma-bsi/spec; /Users/mulgogi/src/mn/mn-samples-bsi/reference-docs/standards/bs-0/30342351.xml ("Committee reference SPSC"); /Users/mulgogi/src/mn/mn-samples-bsi/sources.mnconvert/standards/bs-6004-2012/document.adoc ("Committee reference GEL/20/17").

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Standards Policy and Strategy Committee (SPSC) | policy and strategy board for standards | standing | BSI Board ("advising and reporting to the Board") | "establishes supporting sector, policy and strategy or technical committees, approves their constitutions and terms of reference, appoints their chairmens" |
| Sector policy and strategy committee (e.g. "Construction & Built Environment Sector Policy and Strategy Committee"; Electrotechnical Standardization Strategic Advisory Council, ESSAC) | sector steering committee | standing | SPSC | L/1 reports to ESSAC |
| Technical committee, reference SECTOR/number (e.g. GEL/20, IST/33, DEF/1, B/555, SVS/1) | technical committee | standing | SPSC or a sector committee | the page Overview states the parent ("Under the direction of the Standards Policy and Strategy Committee") |
| Subcommittee / lower tier, reference SECTOR/number/number (e.g. GEL/9/2, B/540/8, GEL/20/17, SVS/1/4, TDW/4/7) | subcommittee | standing | technical committee | GEL/9/2: "Under the direction of GEL/9" |
| Mirror committee (national mirror of an ISO/IEC/CEN/CENELEC body, e.g. B/540/8 "Mirror committee for ISO/TC 163") | technical committee (function: mirror) | standing | technical committee | the portal's Overview names the mirrored body ("UK input to CLC/SC 9XB and IEC/TC 9") |
| Coordination committee (L/1: "act as a co-ordination committee for all electrotechnical committee activity") | coordination committee | standing | sector committee | dispute resolution between committees |
| Generic committee reference (ZZ/1) | placeholder unit for a service line | standing | — | used for BSI Standards Solutions projects |
| Panel (the task brief names "panels") | working group / panel | time-bound | technical committee | existence on the portal not established in the pages read |
| BSI roles: Committee Chair, Committee Manager (External), Associate Committee Manager, BSI Contact | posts | follows the committee | — | listed under "Committee members" and "BSI roles" |

## 3. Hierarchy and identification
- Chain: BSI Board → SPSC → (sector policy/strategy committee) → technical committee → subcommittee (→ panel). The parent is stated in free text of each Overview; the code's segments mirror the depth (GEL/9 → GEL/9/2).
- Identifier scheme: the committee reference, letters for the sector (GEL electrotechnical, B built environment, IST/ICT information and communications, DEF defence, ART artificial intelligence, SVS, VRG, FSH, TDW, HCS, IMS, NFE, GSE, STI, GME, FMW, CPIN, EVS, DLT) and a numeric path. Real examples from local BSI documents: "Committee reference SVS/1/4", "VRG/1", "DEF/1", "B/555", "FSH/12/4", "TDW/4/7", "HCS/1/2", "GEL/20/17", "SPSC"; BSI documents also print "Committee reference ISO/TC 210" and "CEN/TC 389" where the work is done in an international committee.
- The "-/-" style the brief mentions was not found in any committee reference read; what it denotes is not established.
- Canonical URI: https://standardsdevelopment.bsigroup.com/committees/<numeric id> (e.g. 50002309). The numeric id is the portal key; the committee reference is the published notation.
- Register: the portal's category browse (Agriculture and Food … Unclassified documents) lists committees per sector; a complete export is not established.

## 4. Lifecycle
- Establishment: SPSC "establishes supporting sector, policy and strategy or technical committees, approves their constitutions and terms of reference, appoints their chairmens" (SPSC page). New committees appear first as proposal projects ("Proposal for a new national committee on Responsible AI", project 9026-14206; "New national mirror committee EVS/1", project 9026-13198 — search extracts).
- Changes: committees are shown with their standards activity in three tabs, In Progress, Published, Withdrawn — these are document states, not unit states. Document stages are "Proposal; Drafting; Public comment; Comment resolution; Approval; Published standard", with dates such as "Withdrawn begins : 2021-11-25" for BS 0:2016.
- Dissolution, merger or retirement of a committee, and whether retired references stay resolvable: not established from the pages read. BS 0-2:1997 "Recommendations for committee procedures" (withdrawn 2005-12-13) is the rulebook that would define them; its text was not read.
- Membership changes: not established; the portal shows current nominating organizations only.

## 5. Functions a unit has for a document
- "Committee reference XXX/n" printed in the frontispiece relation block ("The following BSI references relate to the work on this document: Committee reference DEF/1; Draft for comment 20/30387670 DC") — the committee responsible for the document (metanorma-bsi README.adoc:165–177).
- In the CEN/CENELEC and ISO/IEC process the BSI committee is the mirror that "determines the national vote/comments on draft ISs and final votes" (B/540/8 page, search extract) — the commenting and voting function.
- BSI staff functions: Committee Manager, Associate Committee Manager, BSI Contact; member function: Committee Chair. Portal headings "Message Committee" and "Become a committee member" show the participation channel.
- Our relaton record: the Shopify metafield `global.committee` is written as the subdivision name under a contributor `role type="author"` with description "committee" (scraper.rb:229–242).

## 6. Membership and posts
- Members are organizations: "Nominating organizations" (e.g. Aegis Engineering Systems Ltd, British Cables Association, Light Rail Safety Standards Board, Rail Delivery Group (Passenger Train Operators), University of Birmingham) for GEL/9/2; the SPSC lists only "Committee Manager".
- Posts seen: Committee Chair, Committee Manager (External), Associate Committee Manager, BSI Contact.
- Liaisons: "Liaisons with other committees" with the role and the foreign body — "Convenor - CLC/SC 9XB/WG 19", "Convenor - CLC/SC 9XB/WG 34", "UK Expert - IEC/TC 9/AHG 17" (GEL/9/2 page).
- Persons are not named on the public page; validity intervals of memberships are not published.

## 7. What we hold today
- relaton-bsi scraper.rb: Shopify GraphQL `metafield(namespace: "global", key: "committee")` → `Bib::Subdivision(type: "technical-committee", name: <value>)` under the BSI organization, in a contributor with role author and description "committee" (lines 229–242). The metafield value is the committee reference, not a title: cassettes hold "SES/1/5" (bs_en_iso_14044_2006_a2.yml), "FSH/12/4" (excomm_full.yml) and "ZZ/1" (flex_0.yml). No identifier, no parent.
- metanorma-bsi: no committee model in lib (grep for committee/editorialgroup in lib returns nothing); the only carrier is the free-text `:bsi-related:` list, rendered as "Committee reference DEF/1;Draft for comment 20/30387670 DC" and stored as a `docidentifier` in specs (spec lines 97, 273, 834).
- Missing: the reference parsed into sector path, the parent chain, the mirrored international body, the committee title, nominating organizations, posts and liaisons.

## 8. Proposal for the relaton org-unit record
- kind: `bsi:policy-committee` (SPSC), `bsi:sector-committee`, `bsi:technical-committee`, `bsi:subcommittee`, `bsi:mirror-committee` (a function flag on a technical committee, not a kind), `bsi:coordination-committee`, `bsi:generic-reference` (ZZ/1).
- identifiers: scheme `bsi-committee-reference`, notation `GEL/9/2` (the notation is case- and slash-exact); scheme `bsi-portal-id`, notation `50002309`; parent inferred from the reference path only when the parent reference exists in the register, otherwise stated from the Overview text.
- names: en (title as printed, e.g. "Railway Electrotechnical Applications - Rolling stock").
- status: active by presence on the portal; proposal state from a project page; dissolution not published — record only with `certainty: inferred`.
- parent: by reference path (GEL/9/2 → GEL/9 → SPSC); mirrored bodies as `mirrors` links (`iec:tc:9`, `clc:sc:9xb`).
- members: nominating organizations with the BSI role (Committee Manager (External), Associate Committee Manager, Chair); liaisons with role (Convenor, UK Expert) and target foreign body.
- functions on documents: responsible-committee (from the frontispiece "Committee reference"), national-vote (mirror function on IEC/CEN ballots).
- source feed: the committee pages of standardsdevelopment.bsigroup.com.

## 9. Open questions
- What does a "-/-" segment in a committee reference mean, and which references carry it? Not established.
- Is there a public list or export of all BSI committee references with titles and parents? Not established.
- How are dissolved or merged committees announced, and are old references kept? Not established (BS 0-2 committee procedures not read).
- Should the Shopify metafield `global.committee` (which holds the reference, e.g. "FSH/12/4") be mapped to a unit identifier instead of a subdivision name? Our scraper writes it as a name today.
- Do panels exist as separately referenced units on the portal? Not established.
