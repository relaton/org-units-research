# CSA Group — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- CSA Group, "Standards Development Process" fact sheet (CSAGroup-StandardDevelopmentStages-FactSheet.pdf,
  host d1lbt4ns9xine0.cloudfront.net/csa_core/ccurl/958/302/), downloaded and read 2026-12-05; no
  publication date printed in the text.
- CSA Group, "Transit" area-of-focus page, https://www.csagroup.org/standards/areas-of-focus/transit
  (published 2024-05-07, modified 2024-07-09), read 2026-12-05 (direct HTTP returns 403; read through
  a reader service).
- CSA Group site menu "Areas of Focus" (14 sectors), read from the same page HTML, 2026-12-05.
- Boilerplate of a CSA standard front matter: SCC standards database record for CAN/CSA-C22.2 No.
  60601-1-9:15 (R2019), https://scc-ccn.ca/standardsdb/standards/4027804 (search extract only).
- CSA Standards Nuclear Program paper, https://proceedings.cns-snc.ca/index.php/pcns/article/download/6650/6649/6685
  (search extract only).
- Local code: /Users/mulgogi/src/mn/metanorma-csa/lib/isodoc/csa/metadata.rb;
  /Users/mulgogi/src/mn/mn-samples-csa/sources/csa-dso/document.adoc; there is no CSA parser under
  /Users/mulgogi/src/relaton/relaton/lib/relaton/ (no csa directory).

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| CSA Group (Canadian Standards Association) — "Standards" business line, organized in Areas of Focus | the SDO with sector programs | standing | Standards Council of Canada accreditation (external) | 14 areas listed in the menu: Agriculture & Agri-food … Transit |
| Strategic Steering Committee (SSC), e.g. "Strategic Steering Committee on Transit and Passenger Rail", "Strategic Steering Committee on Requirements for Electrical Safety" | strategic steering committee | standing | an area of focus | "helps guide standards initiatives and standards development in this sector" |
| Technical Committee (TC), "technical committee" | technical committee | standing (formed at the Proposal stage; may be reused) | SSC | approves the technical content "by letter ballot or recorded vote" |
| Technical Subcommittee | subcommittee | standing or time-bound — not established | technical committee | named in the Committee stage description |
| Working group | working group | time-bound — not established | technical committee or subcommittee | "over 30 Technical Subcommittees and working groups" in the nuclear program (search extract) |
| CSA Group staff (project management, "facilitated by CSA Group staff") | secretariat | standing | CSA Group | staff facilitate, do not vote as members — the voting/non-voting line is not stated |
| Interest category in the "balanced matrix" | member category | — | — | minimum and maximum number of voting members per interest category |

## 3. Hierarchy and identification
- Chain: CSA Group → Area of Focus → Strategic Steering Committee → Technical Committee → Technical
  Subcommittee → Working group. The fact sheet places the SSC and TC under the "balanced matrix"
  rule; the transit page places the SSC over a sector.
- Identifier scheme: none published. Committees are named ("Strategic Steering Committee on Transit
  and Passenger Rail"); standards carry the document number (CSA C22.2 No. 30:20, CSA B401.1:21,
  CSA/ASC B651:23, CSA R114:22) but the committee name appears only in the front-matter sentence.
  The expansion of "ASC" in "CSA/ASC B651:23" is not stated on the page read.
- Canonical URI: no committee pages were found; a public committee directory is not established.
- Completeness: counts by kind are not published on the pages read ("CEN in Figures"-style page not
  found for CSA).

## 4. Lifecycle
- Formation: at the Proposal stage "a technical committee is formed - or the project is assigned to
  an existing technical committee" (fact sheet). Establishment of an SSC is announced on the sector
  page ("CSA has established a Strategic Steering Committee …").
- Continuation: the Maintenance stage keeps the standard under review "systematic (five-year) review";
  whether the TC persists between projects is not established.
- Dissolution, merger or suspension of a committee, who decides it, and whether dates are published:
  not established.
- No status vocabulary for units was found. The eight-stage list (Preliminary, Proposal, Preparatory,
  Committee, Enquiry, Approval, Publication, Maintenance) is a document lifecycle, not a unit lifecycle.

## 5. Functions a unit has for a document
- Developed-under (SSC): front matter of C22.2 standards — "…CSA Strategic Steering Committee on
  Requirements for Electrical Safety, and has been formally approved by the Technical Committee"
  (SCC record, search extract). The SSC gives direction and interpretation; the TC approves.
- Drafting: "The technical committee or technical subcommittee, facilitated by CSA Group staff,
  develops the draft through an interactive process" (Committee stage).
- Approval: TC letter ballot or recorded vote; second-level review by CSA Group of procedure.
- Publication and maintenance: CSA Group staff.
- Our flavour's shape: a contributor with role description "committee" and a subdivision of type
  "Technical committee" (isodoc/csa/metadata.rb:16).

## 6. Membership and posts
- Members sit in interest categories; the matrix sets a minimum and maximum of voting members per
  category so that "all stakeholder interest categories are represented in reasonable proportion".
  The list of categories is not printed in the fact sheet.
- The SSC on Transit and Passenger Rail is "comprised of representatives of various interest groups
  involved in transit planning, design, construction, and operations".
- Posts (chair, vice-chair, secretary) and member rosters with validity: not established.
- Participation channels named on the page: "become a member of a standards development committee",
  public review, CSA Communities.

## 7. What we hold today
- metanorma-csa isodoc/csa/metadata.rb:11–19: reads
  `//bibdata/contributor[role/description = 'committee']/organization/subdivision[@type = 'Technical committee']/name`
  into the `:tc` label, defaulting to "XXXX".
- mn-samples-csa/sources/csa-dso/document.adoc sets only `:committee: technical`; the standoc default
  writes `<committee>technical</committee>` into `editorialgroup`. No SSC, no TC name, no identifier.
- No relaton-csa parser exists locally; CSA records come from generic sources.
- Missing: SSC name, TC name, interest-category membership, and the document function (developed-under
  vs approved-by).

## 8. Proposal for the relaton org-unit record
- kind: `csa:ssc` (strategic steering committee), `csa:tc` (technical committee), `csa:sc`
  (technical subcommittee), `csa:wg` (working group), `csa:area` (area of focus, a program unit),
  `csa:secretariat` (CSA Group staff).
- identifiers: no SDO notation; record scheme `csa-committee-name` with the exact front-matter name
  ("Strategic Steering Committee on Requirements for Electrical Safety"); any register id is ours.
- names: en and fr (CSA publishes bilingually; the French committee names were not collected).
- status: active by evidence of current standards activity; formation from a sector page notice;
  dissolution only with `certainty: inferred`.
- parent: SSC → area of focus; TC → SSC (when the front matter states both).
- members: by interest category with min/max voting counts taken from the matrix rule, persons
  unnamed unless published.
- functions on documents: developed-under (SSC), drafted-by (TC/SC), approved-by (TC, letter ballot or
  recorded vote), maintained-by (CSA staff).
- source feed: front matter of published standards (the sentence is uniform across C22.2) and the
  sector pages of csagroup.org.

## 9. Open questions
- Does CSA publish a list of its Strategic Steering Committees and Technical Committees with scopes,
  chairs and member matrices? Not established.
- What are the interest categories of the balanced matrix? Not established (fact sheet names the rule only).
- What does "ASC" denote in "CSA/ASC B651:23", and is an ASC a distinct unit kind? Not established.
- Are technical committees persistent between projects or formed per project? The fact sheet allows
  both; which is usual is not established.
- Is there a committee code printed on CSA standards or draft ballots (DPC forms)? Not established.
