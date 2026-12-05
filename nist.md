# NIST — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- NIST, "Organization Structure", https://www.nist.gov/director/nist-organization-structure (page
  footer: created 2009-05-27, updated 2026-07-09), checked 2026-12-05.
- NIST, "Information Technology Laboratory", https://www.nist.gov/itl, checked 2026-12-05.
- NIST, "ITL Leadership", https://www.nist.gov/itl/about-itl/itl-leadership (created 2025-01-17,
  updated 2026-11-16), checked 2026-12-05.
- NIST site menu (laboratories, user facilities, major programs, services), read from the HTML of
  https://www.nist.gov/itl, checked 2026-12-05.
- Local code: /Users/mulgogi/src/relaton/relaton/lib/relaton/nist/scraper.rb, mods_parser.rb,
  pubs_export.rb, data_fetcher.rb; /Users/mulgogi/src/mn/metanorma-nist/lib/metanorma/nist/front.rb;
  /Users/mulgogi/src/mn/mn-samples-nist/sources/*.adoc.

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| NIST (National Institute of Standards and Technology), an agency of the U.S. Department of Commerce | the SDO | standing | Department of Commerce | headed by the Under Secretary for Standards and Technology and NIST Director |
| Office of the Director (Director, Deputy Director, Chief of Staff and its offices: Communications & Outreach, Program Coordination, International & Academic Affairs, Congressional & Legislative Affairs, Management and Organization) | directorate / executive office | standing | NIST | CHIPS for America sits in the Office of the Director |
| Laboratory Programs (Associate Director) | programme directorate | standing | NIST | parent of the laboratories and of the staff offices |
| Laboratory: Communications Technology Laboratory; Engineering Laboratory; Information Technology Laboratory; Material Measurement Laboratory; NIST Center for Neutron Research; Physical Measurement Laboratory | laboratory | standing | Laboratory Programs | ITL describes itself as "one of NIST's six research laboratories" |
| User Facility (NIST Center for Neutron Research; CNST NanoFab) | user facility | standing | Laboratory Programs (listed in the same menu group) | the NCNR is listed both as a laboratory and as a user facility |
| Division (e.g. Computer Security Division; Applied Cybersecurity Division; Applied and Computational Mathematics Division; Statistical Engineering Division; Technology Test and Evaluation Division; SI Research, Measurement, and Standards Division — all in ITL) | division | standing | laboratory | each has a Chief; several "(Acting)" |
| Office (e.g. Office of IT Standardization within ITL; Standards Coordination, Special Programs Office under Laboratory Programs; Office of Advanced Manufacturing; Office of Weights and Measures) | office | standing | laboratory or directorate | "Associate Director, Office of IT Standardization" is listed "Vacant" |
| Group (the brief's third tier) | group | not established | division | no group is named on the two NIST pages read; the CSD "about" URL tested returned 404 |
| Innovation & Industry Services (Associate Director): Baldrige Performance Excellence Program; Hollings Manufacturing Extension Partnership; Office of Advanced Manufacturing; Technology Partnerships | programme directorate with programs | standing | NIST | non-laboratory side |
| Management Resources (Associate Director) and its offices (Acquisition and Agreements Management; Facilities and Property Management; Financial Resource Management; Human Resources Management; Information Systems Management; Safety, Health and Environment; Business Operations; Emergency Services; EEO and Accessibility; Fabrication Technology; Research Library and Museum) | corporate directorate | standing | NIST | administrative |
| Major Programs in the site menu: CHIPS for America Initiative; Congressionally Identified Project Program (CIPP); Manufacturing Extension Partnership (MEP); Manufacturing USA | programme | time-bound or standing — not established | NIST | menu grouping only |

## 3. Hierarchy and identification
- Chain: Department of Commerce → NIST → (Laboratory Programs | Innovation & Industry Services |
  Management Resources | Office of the Director) → laboratory → division → office. Four levels are shown
  with named office holders; a group level is not shown.
- Identifier scheme: none published. Units are identified by name and by a web path: /itl (ITL),
  /itl/csd (Computer Security Division), /itl/applied-cybersecurity, /itl/math, /itl/sed, /itl/tted,
  /itl/ai, /pml/owm (Office of Weights and Measures), /standardsgov, and the CSRC subdomain
  https://csrc.nist.gov/.
- Canonical URI: the nist.gov page of the unit (e.g. https://www.nist.gov/itl/csd). No URI for the
  division pages of other laboratories was collected.
- Completeness: the Organization Structure page is a complete leadership chart at the level of
  laboratory/office/program with the office holder's name; it is a directory of people, not a register
  of units with dates. Machine-readable form: not established.

## 4. Lifecycle
- Unit states: none published. Changes are visible only by comparing dated versions of the
  Organization Structure page (the page footer carries "Updated July 9, 2026").
- Post states are published inline: "(Acting)" (e.g. Acting Associate Director, Innovation & Industry
  Services; Chief (Acting), Computer Security Division) and "Vacant" (Associate Director, Office of IT
  Standardization) — ITL Leadership page, 2026-11-16.
- Who decides reorganizations: not established from the pages read (NIST Director and the Department
  of Commerce would decide; no source read).
- Dates for the creation, merger or retirement of a division: not established. Historical names of
  retired ITL divisions were not collected.
- Dissolved units remain only in old documents; whether old URLs redirect: not established.

## 5. Functions a unit has for a document
- Author affiliation: NIST publications list the author's division as the affiliation (our JSON
  scraper maps `affiliation.name` and `affiliation.acronym` to a person's `affiliation/organization`,
  scraper.rb:143–157).
- Publishing laboratory: FIPS and NIST Special Series carry the laboratory (e.g. "Information
  Technology Laboratory") on the cover; our documents write "Computer Security Division, Information
  Technology Laboratory" as the division string.
- Oversight: the Office of IT Standardization and Standards Coordination are the standards-policy
  offices (names only; their function statements were not read).
- The NIST publication series editor (the "NIST editorial staff" functions) is not established here.

## 6. Membership and posts
- Units are staffed by federal employees; there is no membership. Posts are Director, Deputy Director,
  Chief of Staff, Associate Director (Laboratory Programs; Innovation & Industry Services; Management
  Resources; Boulder; Office of IT Standardization), Chief of a division, Senior Advisor, Senior Science
  Advisor, Assistant Director, Executive Officer.
- Each post is listed with the holder's name and an "(Acting)" marker; no validity dates are given.
- Advisory bodies (e.g., the Visiting Committee on Advanced Technology) are not on the pages read.

## 7. What we hold today
- relaton-nist scraper.rb:143–167: `affiliation` → `Bib::Organization(name, abbreviation)` inside a
  person's `affiliation` or as an organization contributor; no subdivision, no parent, no unit
  identifier. mods_parser.rb writes contributors from MODS names with roles.
- metanorma-nist front.rb:60–67: `:nist-division:` is copied into the `subdivision` attribute of the
  publisher organization; `metadata_committee_types` allows technical-committee, subcommittee,
  workgroup (inherited standoc shape); `:workinggroup:` → workgroup.
- Samples: ":nist-division: Information Security" and ":nist-division: Computer Security Division,
  Information Technology Laboratory" (mn-samples-nist), ":nist-division-address: 100 Bureau Drive
  (Mail Stop 8930) Gaithersburg, MD 20899-8930".
- Missing: the laboratory/division/office hierarchy, the "Acting"/"Vacant" post states, dates, and
  any unit identifier; the division string is free text.

## 8. Proposal for the relaton org-unit record
- kind: `nist:laboratory`, `nist:division`, `nist:office`, `nist:program` (Major Programs),
  `nist:user-facility`, `nist:directorate` (Laboratory Programs, Innovation & Industry Services,
  Management Resources), `nist:executive-office`.
- identifiers: no SDO notation exists; record scheme `nist-path` with the site path (`itl/csd`) and
  scheme `nist-unit-name` with the exact name as published; any register id is ours (marked minted).
- names: en only.
- status: active by presence on the Organization Structure page at the snapshot date; posts as
  separate assignments with role, holder, and the markers "acting" and "vacant"; snapshot date from
  the page footer.
- parent: by the chart (ITL → Laboratory Programs → NIST); division parents taken from the
  laboratory's leadership page.
- functions on documents: author-affiliation (division of a person author), publishing-laboratory
  (cover), standards-coordination (office).
- source feed: the Organization Structure page and each laboratory's leadership page; refresh on the
  page's "Updated" date.

## 9. Open questions
- Is there a public list of NIST groups (the level below division) with names and leaders? Not established.
- Is any NIST organization chart published as data (JSON/XML) rather than HTML? Not established.
- Which office is responsible for NIST's standards-development role (Office of IT Standardization,
  Standards Coordination, or both)? Not established.
- How are renamed or merged divisions recorded, and do old publications keep the retired name? Not established.
- Should "(Acting)" and "Vacant" be modelled as post statuses in the shared scheme? NIST is the only
  SDO in this set that publishes them inline.
