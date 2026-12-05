# EVS (Estonian Centre for Standardisation and Accreditation) — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- What is a standardisation committee: https://www.evs.ee/en/committees (checked 2026-12-05).
- List of EVS technical committees: https://www.evs.ee/en/evs-technical-committees (checked 2026-12-05).
- Taste configuration (read 2026-12-05):
  /Users/mulgogi/src/mn/metanorma-taste/data/evs/config.yaml — `flavor: evs`, `owner: Estonian Centre
  for Standardisation and Accreditation`, `publisher_abbr: EVS`, `base-flavor: iso`, doctypes standard
  and guide.
- Local code (read 2026-12-05): /Users/mulgogi/src/mn/metanorma-evs/lib/metanorma/evs/front.rb,
  /Users/mulgogi/src/mn/metanorma-evs/lib/metanorma/evs/designation.rb.

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| technical committee (EVS/TC) | technical-committee | standing | none | 67 in the published list |
| project committee (EVS/PC) | project-committee | fixed term, for one task | none | 19 in the published list |
| working group | working-group | time-bound | technical committee | a committee "establishes working groups, if they are required" |
| co-ordinator | post | n/a | committee | the contact published per committee |

EVS publishes its own definitions: "technical committee (EVS/TC), the mains tasks of which in their
scope are the following: finding out the need for standardisation; drafting standards; keeping drafted
standards updated; participating in international and European standardisation; project committee
(EVS/PC), established for a fixed term to perform a certain standardisation task (e.g. drafting one
standard)" (committees page, checked 2026-12-05).

## 3. Hierarchy and identification
Committees are flat — no committee has a parent committee; the only nesting is a working group inside
a committee, and working groups are not registered individually (checked 2026-12-05). Identifiers are
`EVS/TC <n>` and `EVS/PC <n>` with one shared number sequence, so a number identifies a committee
regardless of kind: EVS/TC 1 Food, EVS/TC 4 Information Technology, EVS/TC 22 Information and
documentation, EVS/TC 38 Metrology, EVS/TC 50 Building Information Modelling (BIM), EVS/TC 82
Artificial Intelligence, EVS/TC 83 Circular Economy, EVS/TC 88 Plain language, and on the project side
EVS/PC 34 Quantitative Structure-Activity Relationships (QSAR), EVS/PC 55 Bank account numbers,
EVS/PC 66 Assistance Dog & Guide Dog Teams Standards and Instructors Competences (checked 2026-12-05).
One entry deviates in spelling: "EVS/PK 84 Construction related insurance (disbanded)" (checked
2026-12-05). The register is a single HTML page, complete and current to the page, with 67 TC entries,
19 PC entries and one PK entry, numbered 1 to 88 with no gaps in the sequence observed; there is no
machine-readable feed and no per-committee URL pattern.

## 4. Lifecycle
Two states are published, in the register's own words: a committee either has no marker or is marked
"(disbanded)". 30 entries carry the "(disbanded)" marker, among them EVS/TC 3 Telecommunication,
EVS/TC 6 Furniture, EVS/TC 10 Emergency Medical Vehicles, EVS/TC 75 Blockchain and Distributed Ledger
Technologies, and the project committees after their term such as EVS/PC 35 Cleaning services
(checked 2026-12-05). Disbanded committees remain in the register
with their numbers, which are never reused. Dates of formation and disbandment are not published —
"not established". Transitions and who decides them: the rules are in "the Estonian Centre for
Standardisation and Accreditation's guide EVS JUHEND 6" (committees page, checked 2026-12-05); the
guide's content was not read, so the decision procedure is "not established".

## 5. Functions a unit has for a document
EVS names the committee functions as tasks: drafting standards, keeping drafted standards updated,
participating international and European standardisation (committees page, checked 2026-12-05). The
technical committee's programme is published as "annual work programmes of each committee"; a project
committee's objectives are in its "project description" (checked 2026-12-05). In our code the functions
are explicit for adoptions, which are most of EVS output: the committee of the **adopted** body is
recorded, not an EVS committee — "The technical committee an adoption header carries belongs to the
adopted body (IEC TC 104 of EVS-EN IEC 60068-2-30:2025), not to EVS" 
(/Users/mulgogi/src/mn/metanorma-evs/lib/metanorma/evs/front.rb:30-33, read 2026-12-05). EVS itself
appears as publisher, copyright holder and approval agency (front.rb:47-54).

## 6. Membership and posts
Membership is by organization plus self-employed persons: "Committee members could be any
organisations and self-employed persons active within the committee's scope and registered in Estonia
or established pursuant to Estonian legislation who authorise their representative(s)"; experts may
observe as private persons if the committee agrees (committees page, checked 2026-12-05). Balanced
representation is required across named categories: small and medium-sized enterprises under 250
employees, large industrial and/or trading enterprises with 250 and more employees, standard
implementation enterprises (certification authorities, labs, consultation companies), trade unions,
non-governmental organisations including professional associations, the state (ministries and
institutions), and educational and research institutions (checked 2026-12-05). Posts: a "co-ordinator"
per committee and authorized representatives; the list reportedly carries "scope, members,
co-ordinator" per committee, but the fetched page shows only number, title and disbandment marker, so
named co-ordinators are "not established". Working language is Estonian; decisions are taken at
meetings or as written committee decisions (checked 2026-12-05).

## 7. What we hold today
- The flavour assigns the committee to the adopted family: `committee_agency` returns
  `Designation.adopted_agency(evs_identifier)` or `default_publisher` when an EVS designation exists,
  else "ISO" (front.rb:30-36, read 2026-12-05).
- Document functions are already separated in code: `committee_contributors` for authorship and
  `secretariat_contributor` for the secretariat (front.rb:40-55) — the only flavour of these eleven
  that emits a secretariat contributor.
- `metadata_publisher` adds the committee a second time with `approval: true` under
  `:approval-agency:`, so one unit carries both an authoring and an approving function (front.rb:47-55).
- The organization name aliases handled are "Estonian Centre for Standardisation",
  "Eesti Standardimis-ja Akrediteerimiskeskus", "Eesti Standardikeskus", canonical "Estonian Centre for
  Standardisation and Accreditation", abbreviation EVS (front.rb:9-25).
- Missing: any EVS/TC or EVS/PC identifier (only foreign committees appear), the disbandment state,
  working groups, co-ordinators, member categories and the EVS JUHEND 6 procedure.

## 8. Proposal for the relaton org-unit record
- kind: `technical-committee` (EVS/TC), `project-committee` (EVS/PC), `working-group` inside a TC.
- identifiers: scheme `evs`, notation exactly as published (`EVS/TC 50`, `EVS/PC 55`); no canonical URI
  exists, so the record's source is the register page.
- names: one Estonian-or-English title per committee as printed ("Building Information Modelling
  (BIM)", "Artificial Intelligence"), language `en`; Estonian titles "not established".
- status assignments: `active` or `disbanded`, with no dates — validity "not established" and the
  register date as the only time anchor.
- parent: none for committees; a working group parents its committee.
- secretariat: EVS as an organization holds the secretariat function for its committees; the
  per-committee co-ordinator is the operational post.
- members and roles: organizations and self-employed persons with the seven published interest
  categories, plus `representative`, `observer` (expert as private person) and `co-ordinator`.
- liaison types: `adoption-source` for the IEC/CEN/ISO committees whose texts EVS adopts — the relation
  our code already emits.
- lifecycle events: formation and disbandment as events without published dates; JUHEND 6 as the
  deciding instrument.
- source feed: https://www.evs.ee/en/evs-technical-committees, scraped; no API.

## 9. Open questions
- Does EVS publish committee scope, members and co-ordinators anywhere machine-readable? The page text
  says the list carries them but the fetched HTML shows only numbers and titles (checked 2026-12-05).
- Is "EVS/PK 84" a typo for EVS/PC 84 or a distinct Estonian-abbreviation series?
- Are disbandment dates recorded internally, and can they be obtained?
- Should the committee of an adopted IEC text be a record in the EVS register or only a reference into
  the IEC register?
- What does EVS JUHEND 6 say about founding, renaming and disbanding a committee?
