# Ribose — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- Company page: https://www.ribose.com/company (checked 2026-12-05).
- Technology index, SDO-governance domain: https://www.ribose.com/technologies?domain=sdo-governance
  (checked 2026-12-05).
- Local flavour (read 2026-12-05): /Users/mulgogi/src/mn/metanorma-ribose/lib/metanorma/ribose.rb
  (version 2.9.0, `Metanorma::Ribose::Configuration < Metanorma::Generic::Configuration`),
  /Users/mulgogi/src/mn/metanorma-ribose/lib/metanorma/ribose/converter.rb (no committee code of its
  own; the committee handling is inherited from the generic/standoc base).
- Local samples (read 2026-12-05):
  /Users/mulgogi/src/mn/mn-samples-ribose/sources/nereon-syntax/rsd-nereon-configuration-syntax.adoc,
  /Users/mulgogi/src/mn/mn-samples-ribose/sources/nistir-8214a/nistir-8214a-comments.adoc.
- Identification note: Ribose has **no** entry in ~/src/mn/metanorma-taste/data/ (checked 2026-12-05).
  It is not a taste but the base flavour `metanorma-ribose` 2.9.0, which four of the other consortia
  (pdfa, mbxif, swf, and the ribose base of others) build on.

## 2. Kinds of units
Ribose publishes no organizational units for standards work. The following are the only bodies that can
be evidenced, and none of them is a Ribose unit.

| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Ribose Group Inc. | the SDO itself (a company) | standing | none | publisher in our corpus |
| Internal team ("RNP and Confium team", "Configuration management") | project-team | not established | none | free-text committee values in our samples |
| External bodies Ribose contributes to | external-body | standing | none | ISO committees, IETF, CalConnect, CVE program, Metaverse Standards Forum |
| CVE Numbering Authority (CNA) | identifier-authority | standing | CVE program | a role Ribose holds, not a unit it owns |

Board, technical committee, working group, secretariat: not established — none is published
(checked 2026-12-05).

## 3. Hierarchy and identification
No hierarchy is published. The company page describes participation, not structure: "We participate in
the standards community as builders: contributions across ISO committees, IETF tooling, CalConnect, the
CVE program (as a CVE Numbering Authority), and the Metaverse Standards Forum" 
(https://www.ribose.com/company, checked 2026-12-05). Identifiers for Ribose units: none exist. The
only identifier-like data in our corpus are document numbers, and one of them is a placeholder:
`:docnumber: XXXXX` on the Nereon draft and `:docnumber: 11021` on the NIST public-comment report
(read 2026-12-05). Ribose's public identity is the company name and the GitHub organization
("riboseinc and ~30 orgs", checked 2026-12-05). A ROR or other registry identifier for Ribose Group
Inc.: not established.

## 4. Lifecycle
No state vocabulary, no transitions and no dates for any internal body — "not established". The
company page gives one corporate date ("Since 2012 our work has been chronicled on this site") and no
unit history (checked 2026-12-05). Our samples carry document-level stage values instead:
`:status: draft-standard` on the Nereon draft and `:status: published` on the comment report (read
2026-12-05).

## 5. Functions a unit has for a document
In our corpus the function is not named at all — only a committee label and a type:
`:committee: Configuration management` with `:committee-type: technical` on the Nereon draft, and
`:committee: RNP and Confium team` with `:committee-type: technical` on the NIST comment report (read
2026-12-05). The publisher is `Ribose Group Inc.` on the comment report (read 2026-12-05), while the
other sample sets no publisher and falls back to the flavour default. Ribose's public standards
functions are exercised inside other bodies (ISO committees, IETF, CalConnect) where those bodies'
registers record the unit and the role; Ribose's own part there is a contributor, not a secretariat.

## 6. Membership and posts
Ribose is a company, so "membership" does not apply to it. There is no member roster, no membership
classes and no published posts for standards work — "not established". Named individuals in the corpus
are document authors with affiliations (`:fullname: Ronald Tse`, `:affiliation: Ribose`), i.e. editor
roles rather than committee posts (read 2026-12-05).

## 7. What we hold today
- The flavour defines no committee model: /Users/mulgogi/src/mn/metanorma-ribose/lib/metanorma/ribose.rb
  is a thin `Configuration < Metanorma::Generic::Configuration`, and converter.rb contains no
  `metadata_committee` override (read 2026-12-05), so committee output comes from the generic base.
- The corpus records units as free text plus a type: `:committee:` and `:committee-type: technical`
  (two documents, read 2026-12-05) — the same two attributes the PDF Association, MBx-IF and SWF
  documents use, since they all sit on this base flavour.
- Document types in the corpus are `standard` and `report`; the Nereon document is prefixed `rsd-`
  in its filename (rsd-nereon-configuration-syntax.adoc, read 2026-12-05) with no identifier emitted.
- Missing: everything unit-shaped — no identifiers, no parent, no roles, no states, no dates.

## 8. Proposal for the relaton org-unit record
- kind: `project-team` for the internal teams; `sdo` for Ribose Group Inc. as publisher; no unit
  records are minted for the external bodies Ribose contributes to — those belong to their own
  registers (ISO, IETF, CalConnect).
- identifiers: scheme `ribose`, notation a slugged team name (`rnp-confium`, `configuration-management`)
  — provisional, because no identifier system is published; flag both records as unverified.
- names: the free-text value exactly as the corpus holds it, in `en`.
- status assignments: none published; leave the record without a status assignment rather than
  inferring `active`.
- parent: Ribose Group Inc. for each team.
- secretariat: not established.
- members and roles: persons as `editor`/`author` with an affiliation; no committee posts exist.
- liaison types: the five participation channels named on the company page (ISO committees, IETF,
  CalConnect, CVE program as CNA, Metaverse Standards Forum) as `participation` relations from the
  Ribose record into the other registers.
- lifecycle events: "not established".
- source feed: none; the records would come from our own document corpus, which is why they must be
  marked as unverified.

## 9. Open questions
- Does Ribose publish any standards under its own authority, with a document identifier series and a
  responsible body named? Not established (the corpus has `:docnumber: XXXXX`).
- Is "RNP and Confium team" a standing body or a one-off document team?
- Should Ribose appear in the register at all, or only as a publisher organization and as a
  contributor inside other SDOs' units?
- Which Ribose documents are standards versus internal reports (the corpus mixes `standard` and
  `report` with no rule visible)?
- Should the CVE CNA role be modelled as a unit, a post, or a liaison?
