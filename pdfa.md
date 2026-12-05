# PDF Association — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- Working groups overview: https://pdfa.org/the-pdf-associations-working-groups (checked 2026-12-05).
- Working Group chairs: https://pdfa.org/working-group-chairs (checked 2026-12-05).
- PDF/A TWG page: https://pdfa.org/community/pdf-a-technical-working-group (checked 2026-12-05).
- Taste configuration (read 2026-12-05):
  /Users/mulgogi/src/mn/metanorma-taste/data/pdfa/config.yaml — `flavor: pdfa`,
  `owner: PDF Association Inc.`, `publisher: PDF Association`, doctypes specification (SPEC),
  application-note (AN), technical-note (TN), best-practice-guide (BPG), stages draft, release-candidate,
  published.
- Sample sources (read 2026-12-05): /Users/mulgogi/src/mn/mn-samples-pdfa/sources/tn-0010/document.adoc,
  /Users/mulgogi/src/mn/mn-samples-pdfa/sources/spec-wtpdf/document.adoc.
- Note: pdfa.org returns HTTP 403 to plain curl; pages were retrieved with a reader tool on 2026-12-05.

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Board and staff | board | standing | none | Board of Directors plus CEO, CTO, CFO |
| Technical Working Group (TWG) | technical-committee | standing | none | 11 groups (2025-09-09) |
| Liaison Working Group (LWG) | liaison-group | standing | none | 8 groups; open to Invited or Liaison experts |
| Marketing Working Group (MWG) | outreach-group | standing | none | 2 groups |
| US TAG Working Groups | national-body-committee | standing | U.S. TAG to ISO TC 171 | listed in the site navigation |
| Community chair | post | n/a | TWG/LWG | the published officer role |

The counts are the association's own: "The industry's technical work takes place in the PDF
Association's 11 Technical Working Groups (TWG), 8 Liaison Working Groups (LWG) and 2 Marketing
Working Groups (MWG). These WGs are volunteer-led by 17 industry experts" (overview page, dated
2025-09-09, checked 2026-12-05).

## 3. Hierarchy and identification
The hierarchy is flat: every TWG, LWG and MWG reports to the Board; no sub-groups are published
(checked 2026-12-05). Identification is by display name only — "PDF/A TWG", "PDF TWG", "PDF/UA TWG",
"PDF Forms TWG", "PDF/R (Raster) TWG", "PDF Reuse TWG", "Deriving HTML from PDF TWG",
"Imaging Model TWG", "PDF Validation Technical Working Group", "EA-PDF LWG", "Print Product Metadata
LWG" (these appear as `:committee:` values in the sample corpus, see section 7). Canonical URIs follow
`https://pdfa.org/community/<slug>/`, e.g. `https://pdfa.org/community/pdf-a-technical-working-group`
(checked 2026-12-05). No acronym system, no numeric identifiers and no machine-readable register are
published; the register is the community pages plus the chairs page. Completeness: the 11 + 8 + 2
counts are published but the per-group list did not render in the fetched overview page (checked
2026-12-05), so a complete enumeration is "not established" from that page alone.

## 4. Lifecycle
No state vocabulary, no transitions, no decision procedure and no dates for the formation or
dissolution of working groups are published — "not established". Indirect evidence of change exists in
the sample corpus: a document attributed to the "PDF Validation Technical Working Group (TWG)"
(tn-0010, dated 2017-06-29) and later documents attributed to "PDF/A TWG and PDF/UA TWG" and
"PDF Reuse TWG & PDF/UA TWG" (spec-wtpdf, 2024-02-01), which suggests renaming and re-scoping, but no
published record of it was found (read 2026-12-05). Dissolved or merged groups are not listed anywhere.

## 5. Functions a unit has for a document
The association attributes documents to working groups, not to individuals as approvers: each sample
document declares `:committee:` with the TWG or LWG that produced it and `:committee-type: technical`
(section 7). From the chairs page, the function of a chair is to lead content production: "From
Application Notes to new ISO standards, the PDF Association's Working Group chairs help lead the
organization" (checked 2026-12-05). At ISO level the association holds a secretariat function for the
PDF/A maintenance committee; the exact committee is cited by the Library of Congress as ISO/TC 171
SC 2 (https://www.loc.gov/preservation/digital/formats/fdd/fdd000318.shtml, checked 2026-12-05) — the
association's own page for this was not retrieved, so the formal statement is "not established".
Publication itself is by the association as publisher (taste config `publisher: PDF Association`).

## 6. Membership and posts
Membership is by organization with published categories referenced in the overview and TWG pages:
"Any PDF Association Individual, Division, Full and Partner member can join any group. Liaison members
can join Liaison Working Groups" (overview page, checked 2026-12-05). TWG participation is
self-service through the Member Area ("Manage Communities"), and LWG participation is open to Invited
or Liaison experts "subject to their agreement with the PDF Association's IPR Policy and Code of
Conduct" (PDF/A TWG page, checked 2026-12-05). Posts: Board of Directors, CEO/CTO/CFO staff roles,
Working Group chair. Named chairs on the chairs page include Peter Wyatt (CTO), Leonard Rosenthol,
Boris Doubrov, René Rebe, Thomas Zellmann, Prof. Chris Prom, Roman Toda, Michael Klink, Patrick
Gallot, Zak Kinsey, Jaime Yoon, Matthew Hardy, Stuart Galt, Paul Rayius, Dietrich von Seggern (checked
2026-12-05). The PDF/A TWG lists two community chairs: Leonard Rosenthol (Adobe) and Boris Doubrov
(Dual Lab sprl) (checked 2026-12-05). A community manager (community-manager@pdfa.org) handles joining
— an operational, not a standards, function. Member lists with validity: not published.

## 7. What we hold today
- Document attributes in the corpus name the unit directly and carry the kind in words:
  `:committee: PDF Validation Technical Working Group (TWG)` + `:committee-type: technical`
  (/Users/mulgogi/src/mn/mn-samples-pdfa/sources/tn-0010/document.adoc:10-11), and
  `:committee: PDF Reuse TWG & PDF/UA TWG` (spec-wtpdf/document.adoc:11-12) — two units in one
  attribute value, which the current shape cannot split.
- The full set of values in the sample corpus: "PDF Technical Working Group (TWG)" (4 documents),
  "PDF Validation Technical Working Group (TWG)", "PDF/UA TWG", "PDF/A TWG and PDF/UA TWG",
  "PDF Reuse TWG & PDF/UA TWG", "PDF Imaging Model TWG", "Print Product Metadata LWG", "EA-PDF LWG"
  (grep of /Users/mulgogi/src/mn/mn-samples-pdfa/sources/*/*.adoc, read 2026-12-05).
- Document identity comes from the taste: doctype abbreviations SPEC, AN, TN, BPG plus stage, e.g.
  `:docidentifierx: PDFa TN 0010:2017 (1.0.0)` (tn-0010/document.adoc:14). The flavour repository
  /Users/mulgogi/src/mn/metanorma-pdfa holds only a README.adoc; behaviour comes from the taste and the
  ribose base flavour (read 2026-12-05).
- Missing: any identifier or acronym for a TWG, chairs, membership, charter or scope dates, and the
  Board as a record.

## 8. Proposal for the relaton org-unit record
- kind: `technical-committee` for TWGs, `liaison-group` for LWGs, `outreach-group` for MWGs,
  `national-body-committee` for the US TAG WGs, `board` for the Board.
- identifiers: scheme `pdfa`, notation a slugged name (`pdf-a-twg`, `pdf-ua-twg`, `pdf-reuse-twg`,
  `ea-pdf-lwg`); canonical URI from `https://pdfa.org/community/pdf-a-technical-working-group`.
- names: the published display name including the TWG/LWG suffix, plus a normalized short form.
- status assignments: `active` for the 21 groups in the published count; historical states and
  validity dates "not established".
- parent: Board of Directors for every group; the US TAG WGs parent the U.S. TAG to ISO TC 171.
- secretariat: the community manager address is operational only; the ISO/TC 171 SC 2 secretariat
  function should be recorded as a document function once verified.
- members and roles: organizations by membership category (individual, division, full, partner,
  liaison) with the post `chair` (and `community-chair` where the page uses that term).
- liaison types: `liaison-member` participation in LWGs, and Invited experts — both named on the
  PDF/A TWG page.
- lifecycle events: not established; none published.
- source feed: the community pages and the chairs page, scraped; no API.

## 9. Open questions
- Is there a complete public list of the 11 TWGs, 8 LWGs and 2 MWGs with chairs? The overview page did
  not render the list (checked 2026-12-05).
- Does the PDF Association publish its ISO/TC 171 SC 2 secretariat role anywhere on pdfa.org?
- How should a document attributed to two working groups ("PDF Reuse TWG & PDF/UA TWG") be modelled —
  two contributor roles or one joint record?
- Are disbanded working groups recorded anywhere, or only in document history?
- Which TWG owns the Publication Series (SPEC/AN/TN/BPG) numbering?
