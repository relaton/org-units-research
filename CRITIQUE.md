# A critique and an investigation of the organizational-unit record system

This document answers the six questions of relaton/relaton#706 against the system as it stands: the
research files of this repository, the schemes and record model of relaton/relaton at
`f9e836d52`, and the published register of relaton/org-units-data at `d65d6cc`, which holds 4,442
records in twenty directories. Every fact below was re-read on 2026-12-06 and 2026-12-07; no finding
rests on memory. The register is quoted by the file and line of the record, the code by the file and
line of relaton/relaton, and the research by the file and line of this repository. A query is quoted
with the output it produced on that snapshot. Where the data contradicts a research file, the
contradiction is stated.

The register changed on 2026-12-06 while this work was done; the counts below are those of the
snapshot named above. The issue's "65 shared concepts" is one behind the file, which holds 66
concepts in 7 families, 257 body-term entries and 69 alias declarations; the exclusion scheme holds
68 entries in 8 classes.

## Summary of findings

| ID | Finding | Evidence |
|---|---|---|
| 1.1 | Every section-2 row of every research file resolves to a local term of the kinds scheme or to an exclusion: 302 of 310 rows match exactly, 8 after normalisation, none is left without a home. | `org-units-research/*.md` section 2; `relaton/lib/relaton/org/schemes/kinds.yaml`; `exclusions.yaml`; walk in Appendix A.1 |
| 1.2 | The scheme is not exhaustive against the register: 138 records carry a kind concept the scheme lacks (CEN 132, OIML 4, JISC 1, NIST 1), and 28 NIST posts carry no role. | `org-units-data/cen/*.yaml`; `oiml/dtg-sg-smart-documents.yaml:8`; `oiml/ceems-ag.yaml:8`; `jisc/日本産業標準調査会.yaml:8`; `nist/baldrige-performance-excellence-program.yaml:8`; diagnostics in Appendix A.5 |
| 1.3 | Two research rows conflict with the exclusion scheme and with the register: `CEN/SS nnn` is excluded as not established but recorded 105 times, and JISC's 調査会 is excluded as an organization but is a unit with two child divisions. | `exclusions.yaml:30-32,105-106`; `org-units-data/cen/*.yaml`; `jisc/日本産業標準調査会.yaml`; `org-units-data/jisc/基本政策部会.yaml` |
| 1.4 | The concepts are not mutually exclusive: `committee` and `board` are catch-alls over the specific committee and board concepts, and no broader/narrower relation constrains them; one concept, `standards-coordinating-committee`, is mapped by no body term. | `kinds.yaml:44-55,158-159`; 69 aliases in `kinds.yaml` |
| 1.5 | The three durations are the right cut, but duration is misplaced on the shared concept: 78 records disagree with the duration their scheme term gives them, and only one term-level override exists. | `kinds.yaml:205`; Appendix A.4 |
| 2.1 | The record has no `functions` attribute; `functions.yaml` is an orphaned vocabulary, and the one function recorded (BSI `mirror-of`) is forced into `liaisons` and fails validation. | `relaton/lib/relaton/org/unit.rb:46-65`; `schemes/functions.yaml`; `org-units-data/bsi/b-540-8.yaml:29-34` |
| 2.2 | The record carries no per-fact source, although the register README promises one for every fact; 237 research-file source entries exist and none carries a digest, so a research-only fact inside a mixed record cannot be identified. | `README.md:31,44`; `unit/source.rb:9-12`; `unit/status_assignment.rb:13`; Appendix A.6 |
| 2.3 | Bodies publish facts the record cannot state: the CEN chair's country, NIST's `(Acting)` and `Vacant`, the OIML-CS accreditation, and the accreditation attribute promised by the scheme. | `cen/snapshot.rb:169-176`; `nist/computer-security-division.yaml:32-35`; `SCHEME.md:63`; no accreditation in `unit.rb` |
| 2.4 | The record states facts beyond what the body publishes: the OIML project-group charter is the unread B 6, the IETF charter approval names a decider the datatracker does not state, and CEN's active status is marked stated when it is a default view. | `oiml/tc8-sc1-p12.yaml:36-39`; `ietf/record.rb:41-45,293-301`; `cen/record.rb:186-192` |
| 2.5 | The snapshot rule is never exercised by the published register and is unsound when it is: a dropped unit keeps an open earlier assignment, so the date query answers `active` for ever while the status search finds the inferred conclusion. | `QUERY at("ISO/TC 11", 2027-01-01) => active/stated`; Appendix A.2 |
| 2.6 | Certainty conflates whether a change happened with when it happened: a status-change event inferred from a snapshot pair is marked `stated`, because the state is stated and the date is not. | `parsers/iso.rb:133-142`; `iso-snapshot test: ISO/TC 18 suspension, certainty stated, date 2026-12-05` |
| 3.1 | There are 29 true cross-register units, all ISO and IEC; the index reports 33 because it counts records rather than bodies. | `index.rb:122-124,304-307`; Appendix A.3 |
| 3.2 | OIML's identity has collapsed: 119 records resolve to 40 groups, and a 77-record group is keyed on one arbitrary project group, so `SC1` and `TC8/SC1` return `tc10-p1` and `TC8` raises. | `oiml/tc8-sc1-p12.yaml:11-20`; Appendix A.3 |
| 3.3 | Lookup ignores the scheme: of 7,933 distinct notations, 176 raise, including numeric collisions between ISO, IEC, CEN, OGC and IETF, and `TC 1` silently returns the IEC unit rather than the ISO one. | Appendix A.3 |
| 3.4 | Multi-parent identity holds: CIE `JTC 08` yields six paths, BIPM `CCL-CCTF-WGFS` two, ITU-R `JTG 1-6-8-9` four. | Appendix A.3 |
| 3.5 | Notation spelling is identity: `JTC22` resolves and `JTC 22` does not; `TC-VCARD` resolves and `TC VCARD` does not, with no error and no suggestion. | Appendix A.3; `org-units-research/cie.md:32` |
| 3.6 | A reused designation is reunited by the index: ITU-R `WP 6B` has two records with distinct URIs but one notation, and identity has no validity, so the parser's split is undone. | `org-units-data/itu-r/wp-6b-2019.yaml:11-13`; `wp-6b-2023.yaml:11-13`; Appendix A.3 |
| 4.1 | The parsers' scopes are stated in the register README and the parser comments, not in the records or a manifest; a consumer holding a record cannot see what its register omitted. | `README.md:55,79,81`; `parsers/itu/snapshot.rb:55,528-534` |
| 4.2 | The CEN scope statement is wrong: the README says CEN and CENELEC, and the parser explicitly does not read the CENELEC register; all 1,065 records name CEN. | `README.md:57`; `parsers/cen.rb:22-25`; Appendix A.7 |
| 4.3 | The CEN reported-kind statement is understated: 132 records carry 26 kind words the scheme lacks (105 `SS` plus 27 records in 25 other words), not 105 records of one kind. | `README.md:79`; Appendix A.5 |
| 4.4 | The IETF exclusions cannot be audited: the 258 excluded groups exist only in memory during a run, and the register holds neither the rows nor a list of them. | `parsers/ietf/snapshot.rb:221-224`; `README.md:55` |
| 4.5 | The ITU-T scope claim is wider than the implementation: the parser and README say "the structure", while the parser reads only working-party and question rows and sets 138 rows aside, about 90 of them real units. | `parsers/itu/snapshot.rb:55`; `README.md:81`; relaton/relaton#699 |
| 5.1 | The register has no model or vocabulary version in any record and no machine-readable manifest or snapshot identifier; the README table is the only manifest. | `unit.rb:46-65`; 0 records carry `schema_version`; `org-units-data/README.md:50-78` |
| 5.2 | The inferred status has two incompatible temporal conventions: 328 assignments start at the fetch timestamp and 181 have no validity, so the date query answers nothing or answers for ever depending on the body. | Appendix A.8 |
| 5.3 | The register fails its own validation on 171 records, and the README discloses only one of the five classes of failure. | `unit/checks.rb:23-37`; Appendix A.5 |
| 5.4 | Coverage is 19 of the 32 researched bodies; 13 have no records at all, among them IEEE, JCGM and the UN. | Appendix A.9 |
| 5.5 | The two ITU registers cannot be separated on the query surface: `sdo=ITU` returns 284, `sdo=ITU-T` and `sdo=ITU-R` return 0. | Appendix A.3 |
| 5.6 | Cross-register identity is computed at load and not published: the 29 ISO/IEC pairs carry no `sameAs` or canonical cross-reference in the files. | `iec/3387.yaml`; `iso/45020.yaml`; Appendix A.3 |
| 5.7 | Organization references are minted but unresolvable: no organization record exists, and an agent carries only a URI and an abbreviation, so a member such as `IANOR` has no name, country or ROR. | `iso` member entries; `README.md:85`; no `orgs` records in the data repository |
| 5.8 | A record does not say whether it is generated or hand-built, or when it will next refresh. | `org-units-data/README.md:87-91`; no build marker in any record |
| 6.1 | Neither side of the part-6 seam has a home for a document function: the unit record has no functions, and the contributor role still enumerates `reazer` and lacks drafter, approver, issuer and secretariat. | `unit.rb:46-65`; `bib/model/contributor.rb:5-8`; `functions.yaml` |
| 6.2 | The migration cost is set by identifier availability, not by XML shape: IHO and ITU documents carry codes, ISO carries a reference string, IETF carries a name, GB carries a name against a 12-record register, and IEEE carries 326 free-text strings and no register. | `org-units-research/{iso,gb,ietf,itu,iho,ieee}.md` section 7 |
| 6.3 | Stage 2 is the safer seam, but it cannot meet the global acceptance alone: metanorma-document supports only the modern `<metanorma>` and presentation XML, so legacy flavours keep their shapes until modernised. | `metanorma-document/README.adoc:207-211`; relaton/relaton#680 |

## 1. The scheme

### 1.1 The walk: every research row resolves or is excluded

The 32 per-body files hold 310 rows in their "Kinds of units" tables (the count excludes one repeated
header row in `ietf.md:26`). Of these, 242 name a local term that the kinds scheme maps for that body,
60 name a row the exclusion scheme holds, and 8 need normalisation before they match: the exclusion
"BSI roles" is written with a colon and a list (`bsi.md:30`), the CEN "Other structure kinds on the
BOSS index" carries its aliases in the cell (`cen.md:26`), NIST "Major Programs in the site menu"
carries its programmes in the cell (`nist.md:31`), the OGC "Sub-group chair posts" carry the titles
(`ogc.md:26`), the UN rows carry examples or two shared words (`un.md:20-23`), and the NIST
laboratory row carries the six laboratories (`nist.md:24`). On inspection every one of the eight maps
to a term or an exclusion that the scheme already holds. No section-2 row of any research file is
left without a home.

That is a real result, but it measures the files against the scheme and not the register against
either. The register is where the scheme is tested, and there it fails in two places and lags in a
third.

### 1.2 Two rows where scheme, research and register disagree

The first is `CEN/SS nnn`. The research file says that the expansion of SS is not established but
that it is "a body type kept in the register" (`org-units-research/cen.md:23`). The exclusion scheme
files the row under `not-established` (`relaton/lib/relaton/org/schemes/exclusions.yaml:30-32`),
which by the definition at the head of that file means it is not a unit. The register records 105 of
them as units, with a kind whose `concept` is `SS` and whose `shared` and `duration` are nil
(`org-units-data/cen/*.yaml`). One of the three statements must give: either CEN/SS is a unit kind the
scheme lacks, or it is not a unit and the register holds 105 records it should not. The register
README treats it as a reported kind and therefore as a unit (`org-units-data/README.md:79`), so the
exclusion entry is the statement that is wrong.

The second is JISC's 調査会. The research row is excluded as an organization
(`org-units-research/jis.md:16`; `exclusions.yaml:105-106`), which is right: the council is the SDO
itself, not a unit of the SDO. The register, however, holds it as a unit whose kind concept is
`調査会` and whose shared concept is `council` (`org-units-data/jisc/日本産業標準調査会.yaml:7-12`),
with METI as an organization parent, and the two divisions name it as their parent
(`org-units-data/jisc/基本政策部会.yaml:23-25`, `jisc/標準第一部会.yaml:23-25`); the five expert
committees are parentless because the research establishes no parent for them. The kinds scheme has
no `jis` term for `調査会` at all (`kinds.yaml:782-796`), so the record is the only place the
mapping exists, and the record fails validation because of it (`Appendix A.5`). Either the council
is a unit of JISC and both schemes need the term, or the two divisions should parent to an
organization reference and the council record should go.

### 1.3 The register outruns the scheme

The section-2 walk is kind to the scheme because the files' tables are short. The register records
facts the tables only mention in prose or not at all, and 138 records carry a kind concept the kinds
scheme cannot resolve:

- CEN: 132 records, of which 105 are `SS` and 27 carry 25 further words — `CLC` (2 records),
  `Guides` (2), `ASD-STAN`, the AECMA designations `C0` to `C9`, the ASD sector designations
  `QUAL`, `MAT`, `ELEC`, `MECH`, `PROC`, `CENTR`, `N`, and the joint ETSI groups `SMCG`, `JTF`,
  `CG-SG`, `SF-SSCC` and `246` (`org-units-data/cen/*.yaml`, listed in Appendix A.5).
- OIML: three records whose concept is `Subgroup` and one whose concept is `CEEMS Advisory Group`
  (`org-units-data/oiml/dtg-sg-smart-documents.yaml:8`, `dtg-sg-e-learning.yaml:8`,
  `dtg-sg-guidance-on-ai.yaml:8`, `oiml/ceems-ag.yaml:8`). The research file mentions the
  subgroups and the advisory group only in the notes column (`org-units-research/oiml.md:26-27`),
  not as section-2 rows.
- JISC: the council, above.
- NIST: one record whose concept is `Program` where the scheme holds `Major Programs in the site
  menu` (`org-units-data/nist/baldrige-performance-excellence-program.yaml:7-10`). The term lookup
  is case- and wording-sensitive, so a plausible hand-built word fails.

The same pattern appears in the roles: 28 NIST posts have no role at all
(`org-units-data/nist/communications-outreach.yaml:31-33`), because the page's title was not mapped
to a shared value, and the record keeps only the holder's name. The README discloses one class of
unsupported data, the CEN/SS kind, and says nothing of the other 27 CEN words or the 33 records of
OIML, JISC and NIST. A reader of the README would conclude that the register is nearly clean; a
reader who runs `Unit#validate!` gets 171 records with findings.

### 1.4 Aliases and mutual exclusivity

The scheme distinguishes a body's term, its abbreviations, and an alias, which is the shared concept
in the research file's own words (`kinds.yaml:2-8`). There are 69 alias declarations. They are mostly
honest translations of a body's word into the scheme: the 3GPP `Sub Working Group` is a `task-group`,
BIPM's `CIPM Sectoral Task Group` is a `task-group`, CEN's `Technical Board` is a
`technical-management-board`, IETF's `Nomcom` is an `oversight-committee`, and the UN's `governing
organs` are a `governing-board`. The alias mechanism is the part of the scheme that works best.

What does not work is mutual exclusivity at the concept level. `committee` is in the governance
family (`kinds.yaml:52-53`) while `technical-committee`, `subcommittee`, `joint-committee`,
`coordination-committee` and the rest are in technical-bodies or coordination. Nothing says that a
technical committee is a kind of committee, and every specific concept is therefore also describable
by the catch-all, depending on which body's term the mapper chose. The same body word is mapped
differently across bodies: `Committee` is a `technical-committee` in M3AAWG (`kinds.yaml:800-801`)
and a `committee` in BIPM's Election Commission and the ITU Special Committee
(`kinds.yaml:243-246,768-770`). `board` has the same problem: it covers governing boards, advisory
boards and editorial boards, while `standards-board`, `architecture-board`, `advisory-board` and
`oversight-committee` sit beside it. The families let a query generalise, but they do not encode
subsumption, so a consumer cannot ask for "every committee of every kind" and get one answer. One
concept, `standards-coordinating-committee`, is mapped by no body term at all
(`kinds.yaml:158-159`), which suggests the 2026-12-06 addendum was drawn from the register and not
only from the research.

### 1.5 The three durations and the standing body

The three-duration cut is used and it is the right vocabulary. The register holds 2,311 standing
assignments, 1,900 time-bound, 99 period-bound and 132 with no duration; the period-bound records are
exactly ITU's study groups and working parties (`org-units-data/itu-t/sg5.yaml:16-26`), which is the
case the cut was invented for. The concern in the question — a standing body whose composition
changes per period — is handled better by the `period` field than by the duration. ITU-T SG 5 is one
record with two status assignments, one for 2022-2024 and one for 2025-2028, each with the period and
its years; a query for 2019 and a query for 2026 resolve the same unit with the assignment in force.
The register holds 179 records with a 2025-2028 period and 180 with 2022-2024, so the mechanism is
exercised. The duration says whether the unit itself is expected to be reconstituted; the period says
which term the fact belongs to. That separation is correct.

The defect is where duration is stored. Duration is a property of the shared concept, with a
term-level override where the body differs (`kinds.yaml:6-8`), and exactly one override exists: the
3GPP working group, which the file sets to standing (`kinds.yaml:201-205`). Every other divergence
was left in the record by hand. The result is 78 records whose duration contradicts the duration
their own scheme term gives them:

| Body and term | Records | Record says | Scheme says | Research file says |
|---|---|---|---|---|
| CalConnect Technical Committee | 28 | time-bound | standing | time-bound by charter (`calconnect.md:26`) |
| IHO Working Group | 17 | standing | time-bound | standing in practice (`iho.md:24`) |
| CIE Technical Committee and JTC | 12 | time-bound | standing | time-bound (`cie.md:24-25`) |
| IALA Working Group | 6 | standing | time-bound | standing within a work plan (`iala.md:19`) |
| NIST directorates and programmes | 8 | standing or nil | time-bound | directorate standing (`nist.md:22-30`) |
| WMO programme and study group | 4 | standing or time-bound | time-bound or period-bound | standing / time-bound (`wmo.md:26,32`) |
| OIML DTG, CEEMS and CS maintenance group | 3 | standing | time-bound | standing (`oiml.md:26-31`) |

The register and the research files agree with each other in most of these rows, and the scheme is
the outlier. Duration is therefore not a property of the concept as the bodies use it; it is a
property of the body's term. The checks do not catch the disagreement either: `Unit#diagnostics`
verifies that a duration is one of the three words (`unit/checks.rb:69-74`), not that it matches the
term's scheme value. A record can contradict its own vocabulary and validate clean.

## 2. The record

### 2.1 What the record states

`Relaton::Org::Unit` carries identity, SDO, kind, identifiers, names, abbreviations, status, parents,
members, posts, secretariats, liaisons, charter, scope, contacts, events and sources
(`relaton/lib/relaton/org/unit.rb:46-65`). It states the facts the research files call load-bearing
well: the BIPM CCDS-to-CCTF renaming is one record with two identifier assignments, each with its
validity, a formation event in 1956 and a renaming event in 1997 decided by the CIPM
(`org-units-data/bipm/cctf.yaml:11-23,62-72`); CIE `JTC 08` carries its six parents
(`cie/jtc-08.yaml:27-39`); ITU-T SG 5 carries its two periods. The record is not thin.

Two things a body publishes have no attribute at all. The first is the function a unit has for a
document. The scheme for it exists — `functions.yaml` holds 25 shared values and per-body terms
(`schemes/functions.yaml:6-29`) — but `Unit` has no `functions` attribute, no check reads the scheme,
and no parser writes it. The one place a function appears is BSI's mirror relation, which the
hand-built record puts in `liaisons` with `type: mirror-of`
(`org-units-data/bsi/b-540-8.yaml:29-34`); the liaison scheme does not hold that value, so the
record's own validation rejects it (Appendix A.5). The second is accreditation: `SCHEME.md:63`
promises an `accreditation` attribute on the organization, and neither the model nor the register
has one. OIML-CS's issuing authorities, test laboratories and utilizers are exactly the bodies that
needed it, and the register does not hold them at all.

### 2.2 Per-fact provenance is not in the model

The register README says that a record carries "for every fact the source it was read from with the
fetch time and the digest of what was read" (`org-units-data/README.md:31`), and that a fact resting
on the research file "names the research file as its feed, dated when the research read it"
(`README.md:44`). The model cannot express either statement. `Source` is
feed/page/at/sha256 (`unit/source.rb:9-12`), and it appears in two places only: the record-level
`sources` array and `status.source` (`unit/status_assignment.rb:13`). Identifiers, names, kinds,
parents, members, posts, secretariats, liaisons, charters and scopes carry no source. Events carry a
`decision` document reference but no source (`unit/event.rb:10-18`).

The consequence is measurable. There are 237 source entries naming a research file; none carries a
sha256, because the research file has no digest to give (Appendix A.6). 236 records name a research
file somewhere and 33 rest on it alone: BSI 20, IHO 9, CalConnect 2, JISC 1 and NIST 1. For those 33
a reader can tell that the record is research-only. For the 203 mixed records the reader cannot tell
which fact is research-only. The OIML project group `TC8/SC1/p12` is the example: its sources are the
live TC/SC register, the live structure page and `org-units-research oiml.md`
(`org-units-data/oiml/tc8-sc1-p12.yaml:51-61`), while its kind (a project group, read from the `p12`
segment), its charter (B 6, which the research file says it did not read, `oiml.md:51`) and its
formation event (decided by the CIML under B 6, `oiml/tc8-sc1-p12.yaml:40-50`) rest on the research
file or on our reading of the grammar. Nothing in the record says so. The source model is
record-level, not fact-level, and the README claims the opposite.

### 2.3 Facts the record cannot state, and facts it states beyond the body

The CEN record page states the chair's country; the snapshot reads it and drops it because the
record has no attribute for it, and the code says so in a comment
(`relaton/lib/relaton/org/parsers/cen/snapshot.rb:169-176`). NIST publishes `(Acting)` and `Vacant`
inline; the record folds the first into the holder's name (`nist/computer-security-division.yaml:32-35`,
`Jon Boyens (Acting)`) and has no way to state the second, and a further 28 NIST posts lose their
title entirely because the role did not map. The OIML-CS participant states — appointed, rejected,
suspended, deregistered — are a real state machine (`org-units-research/oiml.md:48-55`) with no
record type to hold it. These are not obscure facts: they are the ones the research files singled out
as evidence that the body publishes more than a name.

In the other direction, three records state more than their body publishes. The OIML project group's
charter is recorded as B 6 (`oiml/tc8-sc1-p12.yaml:36-39`), although the research file says B 6 was
not read and does not establish that it is the project group's charter
(`org-units-research/oiml.md:51`). The IETF record names the IESG or IRSG as `decidedBy` for a
charter approval (`relaton/lib/relaton/org/parsers/ietf/record.rb:41-45,293-301`), although the
research file records that the datatracker states the operator of a change and not the deciding body
(`org-units-research/ietf.md:150-151`). The decision is plausible from the process and is not stated
by the feed; the record's `certainty: stated` does not distinguish it. The CEN active assignment is
marked `stated` (`cen/record.rb:186-192`) because the active view lists the body; the view states the
listing and implies the state, and the research file calls it the register's default
(`org-units-research/cen.md:37`). These are small, but they matter for a register whose selling
point is that stated and inferred are distinguishable.

### 2.4 The snapshot rule tested on a real drop

The published register contains no inferred conclusion at all: zero records have a `conclusion`
event with `certainty: inferred` (Appendix A.2). The rule has therefore not been exercised by the
snapshot that was published; it is code, not evidence. To test it I ran the ISO parser on the two
fixture feeds, the previous snapshot of 2026-11-05 and the current one of 2026-12-05, in which
ISO/TC 11 is present in the first and absent from the second
(`relaton/spec/org/fixtures/iso-technical-committees-previous.jsonl`,
`iso-technical-committees.jsonl`).

The parser behaves as the README says. The dropped record keeps its record URI, keeps the stated
`active` assignment read on 2026-11-05, gains a `concluded` assignment dated 2026-12-05 with
certainty `inferred`, and gains a `conclusion` event dated 2026-12-05 with certainty `inferred` and
a `decision` that carries the digest of both snapshots. That is the rule, and it is sound as a
record.

The query surface is not sound on the same record. The earlier `active` assignment has no `valid`
end, because the ISO feed dates nothing; it therefore covers every date, including dates after the
conclusion. `Query#assignment_in_force` selects the assignment in force and then
`stated_last` prefers a `stated` assignment over an `inferred` one regardless of date
(`relaton/lib/relaton/org/query.rb:303-341`). The result on the test record is:

```
at("ISO/TC 11", "2026-11-06") => active/stated
at("ISO/TC 11", "2026-12-04") => active/stated
at("ISO/TC 11", "2026-12-05") => active/stated
at("ISO/TC 11", "2026-12-06") => active/stated
at("ISO/TC 11", "2027-01-01") => active/stated
search(status: "concluded", certainty: "inferred") => 1 record (ISO/TC 11)
```

The record says the unit concluded and the date query says it is active for ever. The same snapshot
produces a second, subtler problem. ISO/TC 18 changes from Active to Suspended between the two feeds;
the parser dates the event with the snapshot date and marks it `certainty: stated`
(`parsers/iso.rb:133-142`). The state is stated by the feed; the date is not. The certainty flag
answers "did the change happen" and cannot answer "when", so a reader who wants a dated transition
cannot tell a date the body published from a date the register supplied. The rule needs to close the
previous assignment and to separate the certainty of the event from the certainty of its date.

## 3. Identity

### 3.1 The 29 joins and the 33 the index reports

The index resolves a unit by an identifier: two records that state the same scheme and the same
notation are one unit (`relaton/lib/relaton/org/index.rb:219-226,286-288`). The register holds 29
true cross-register units on this rule, and all 29 are ISO and IEC records of the same joint
committee: `ISO/IEC JTC 1` is `iso/45020` and `iec/3387`, its SC 6 is `iso/45072` and `iec/3411`, and
so on for 29 pairs (Appendix A.3). That matches the issue's count and is the one place where the
identity rule is doing real work across bodies.

`Index#cross_register_units` reports 33, not 29. The method counts the number of records in a group
rather than the number of distinct bodies: `bodies_of` returns one body name per record and the
predicate compares that array's length with one (`index.rb:122-124,304-307`). The four extra groups
are same-body groups: the 77-record OIML group, the three-record OIML TC 12 group, the two-record
OIML TC 4 group, and the two-record ITU-R `WP 6B` group. The method's name and its answer are both
wrong, and a consumer who trusts the count will overstate the cross-register coverage by four.

### 3.2 OIML: the identity rule collapses 119 records into 40

The OIML register is where the rule fails hardest. The research file proposed two derived
identifiers, `oiml-tc` and `oiml-sc`, "for search only" alongside the whole path
(`org-units-research/oiml.md:84`). The hand-built records carry them as ordinary identifiers with no
canonical flag (`org-units-data/oiml/tc8-sc1-p12.yaml:11-20`). The index files every identifier of
every record without asking whether it is canonical (`index.rb:219-226`), and it treats the same
scheme and notation as identity. `SC1` recurs in TC 8, TC 9, TC 10, TC 11 and elsewhere, so every
subcommittee or project group whose `oiml-sc` is `SC1` is one unit as far as the index is concerned.
The result:

```
OIML records: 119
groups holding an OIML record: 40
largest group: https://relaton.org/units/oiml/tc10-p1, 77 records
find("SC1")      => oiml/tc10-p1, a group of 77
find("TC8/SC1")  => oiml/tc10-p1, a group of 77
find("TC8")      => raises: TC8 names several units: oiml/tc10-p1, oiml/tc8
```

The canonical record of the 77-record group is `tc10-p1` only because the canonical selection falls
back to the least register URI when no record mints a shared identifier (`index.rb:270-277`). The
answer is arbitrary, and every query for an OIML subcommittee returns it. This is not a data error
that can be fixed by correcting one file: 79 of 119 OIML records have lost their identity in the
index, and the property that caused it — a locally unique notation filed as a global identifier —
will recur in any body that numbers subcommittees inside a parent.

### 3.3 Lookup ignores the scheme, and the notation is not unique

`Index#find` takes one string, tries it as a register URI, and otherwise looks it up in a map keyed
by the lower-cased notation alone (`index.rb:93-98,286-288,372-386`). The scheme is part of the
stored key but not of the lookup, so a bare notation is matched against every scheme. Of 7,933
distinct notations in the register, 176 raise because the same notation is held by more than one
unit:

- `1231` is the IEC `FSP_ORG_ID` of IEC TC 1 and the datatracker id of the IETF group `ride`.
- `2` is the CIE division 2 and the IETF group `iesg`.
- `6` is the CIE division 6 and the IETF group `rsoc`.
- `19930` is a CEN `FSP_ORG_ID` and an OGC REST id.
- `TC8` raises, naming the OIML technical committee `oiml/tc8` and the 77-record group keyed on
  `oiml/tc10-p1`.

The same looseness produces the opposite failure: `find("TC 1")` resolves, to `iec/1231`, because
the IEC reference is `TC 1` and the ISO reference is `ISO/TC 1`. The ISO technical committee is not
reached at all, and the caller is given no signal that a different body answered. There is no
scheme-qualified `find`, and the query filters cannot repair it: `sdo` filters the list surface but
not the identifier lookup. Notation alone is not the right key, and scheme plus notation is not
enough either while a notation can be locally unique (OIML `SC1`) or reused across periods (below).

### 3.4 The multi-parent cases hold

The cases the question names work. `paths("JTC 08")` returns six paths, one per division, each
continuing through the governing board to the general assembly; `paths("CCL-CCTF-WGFS")` returns two,
one through CCL and one through CCTF, both then through the CIPM to the CGPM;
`paths("JTG 1-6-8-9")` returns four, one per study group (`Appendix A.3`). The parent set is
modelled as a collection with per-parent validity (`unit.rb:55`), the index computes the closure, and
the query reports each path. The one-record-per-unit ruling holds for all three: six parents, two
parents and four parents produce one record each and the right number of paths. This is the part of
the design that should not change.

### 3.5 Spelling, reuse, and the name key

Identity is sensitive to spelling in a way the bodies are not. The CIE research file records that
`JTC22` and `JTC 08` both occur on the same page, and flags the inconsistency rather than normalising
it away (`org-units-research/cie.md:32,82`). The register keeps both spellings as they were printed:
`find("JTC 08")` resolves and `find("JTC 22")` returns nil; `find("JTC22")` resolves
(`Appendix A.3`). CalConnect's `TC-VCARD` resolves and the space form `TC VCARD` does not. A nil is
not an error and carries no hint, so a consumer cannot tell a unit that does not exist from a unit
spelled another way. The same applies to the reuse of a designation. ITU-R `WP 6B` has two records,
`wp-6b-2019` and `wp-6b-2023`, because the parser deliberately splits a designation that names a
concluded unit and a constituted one (`parsers/itu/snapshot.rb:221-233`). Both records carry the
identifier `itu-r-wp: WP 6B`, with no validity on the identifier
(`org-units-data/itu-r/wp-6b-2019.yaml:11-13`, `wp-6b-2023.yaml:11-13`). The index unions them back
into one group, so the split is undone at the first query. Identity has no time dimension: an
identifier with a validity would still be unioned, because `identity_key` is scheme and notation
only (`index.rb:286-288`).

JISC is the one body with no identifier scheme, and the register keys its records by the Japanese
name: `jis-unit-name` with the notation `基本政策部会` and the register URI
`https://relaton.org/units/jisc/基本政策部会` (`org-units-data/jisc/基本政策部会.yaml:2,11-14`). A
name key is defensible as a provisional mint when the body publishes nothing else, and the eight
records resolve by exact name today. Two things should be said about it. The identifier is a name,
so a renaming has no stable key behind it. The research file records the council's two names, the old
日本工業標準調査会 and the current 日本産業標準調査会, without establishing the date (it attributes the
change to the 2019 amendment only through search results, `org-units-research/jis.md:37`), and the
record carries both names (`org-units-data/jisc/日本産業標準調査会.yaml:15-22`). The register URI also
carries raw Japanese characters; that is an IRI, not a URI, and the README's promise of a URI under
`https://relaton.org/units/<body>/<key>` is not met literally. If JISC ever publishes an identifier,
every URI minted today changes.

## 4. The parsers' scopes

### 4.1 Where a scope is stated

The scopes are documented in two places: the register README and the parser comments. The IETF row
states 1,614 groups and 258 held by the exclusions scheme (`org-units-data/README.md:55`); the ITU-T
row states 230 records and the paragraph after the table states 138 set-aside rows, about 90 of them
real units (`README.md:60,81`); the CEN row states 617 active and 448 disbanded rows
(`README.md:57`); the paragraph after the table states that CEN/SS is a reported kind
(`README.md:79`). The parser comments repeat the scopes, and the ITU parser names the two structure
kinds it reads and the set-aside in code (`parsers/itu/snapshot.rb:50-55,528-534`).

A reader of a record finds none of this. An `ietf/quic.yaml` does not say that 258 groups were
excluded from the register, and a `cen/1161932.yaml` does not say that `SS` is an unexpanded word.
There is no manifest, no per-directory scope file, and no field on a record that names its register's
completeness. The README is a human document in a different repository from the records, and a
consumer who fetches a record alone has no way to learn what its register omitted.

### 4.2 CEN and CENELEC

The README labels the register "CEN and CENELEC" (`README.md:57`). The parser says the opposite in
its own comment: "The CENELEC register (f?p=CENELEC:6) is not read: every record here is a body of
the CEN register, and a CENELEC body would be told apart by the register it was read from and would
carry its own FSP_ORG_ID" (`parsers/cen.rb:22-25`). The data agrees with the parser: all 1,065
records carry `sdo.name: CEN`, and the 85 references beginning `CEN/CLC` are joint bodies read from
the CEN register, not CENELEC-only bodies (`Appendix A.7`). The label overstates the coverage. A
consumer who looks for a CENELEC committee by its FSP_ORG_ID will not find it, and will not know
from the README that the register never read the CENELEC side.

### 4.3 The reported kinds are understated

The README says one kind is reported rather than guessed: `CEN/SS nnn`, 105 records (`README.md:79`).
The register holds 132 CEN records whose kind has no shared concept. The 105 `SS` records are the
largest group, and the other 27 carry 25 distinct words: `CLC` (2), `Guides` (2), `ASD-STAN` (1), the
AECMA designations `C0` to `C9` (10), the ASD designations `QUAL`, `MAT`, `ELEC`, `MECH`, `PROC`,
`CENTR`, `N` (7), and the ETSI joint groups `SMCG`, `JTF`, `CG-SG`, `SF-SSCC` and `246` (5)
(`Appendix A.5`). The research file mentions ASD-STAN and the BOSS "other structure kinds" but does
not name the AECMA and ASD designations, so the register found them in the data and the scheme did
not learn them. The sentence that says one kind is reported is the sentence a consumer would use to
decide whether the register's kinds are complete; it is off by 27 records and 25 words.

### 4.4 The IETF exclusions cannot be audited

The IETF count is internally consistent: 1,356 records plus 258 excluded groups is 1,614. The 258
are not kept. `Snapshot#units_in` partitions the rows and returns the set-aside acronyms
(`parsers/ietf/snapshot.rb:221-224`), and the parser writes only the records; no file in
`org-units-data/ietf/` holds the set-aside list, and the exclusions scheme holds classes of row
(`sdo`, `iana`, `rfcedtyp`, `ise`, `isoc`, `individ`) and not the 247 standards organizations, the
three ISOC rows, the IANA row, the RFC Editor rows and the one individual that a run sets aside
(`schemes/exclusions.yaml:79-98`). A
consumer cannot reproduce the count or check that a group was rightly excluded. The same is true of
the ITU-T set-aside, which is why #699 had to exist.

### 4.5 Is any scope wrong?

The IETF scope is right as a definition of a unit of the IETF: the excluded rows are the body
itself, liaison organizations, the RFC Editor function and an individual placeholder, none of which
is a unit. The CEN scope is wrong in its label, not in its parsing: the parser reads what it says it
reads. The CEN/SS scope is understated, as above. The ITU-T scope is the one that is incomplete
against the body: the parser reads a structure table only for rows whose acronym opens with `WPn/` or
`Qn/` (`parsers/itu/snapshot.rb:55`), and the 138 rows it sets aside include 54 regional groups,
eight ad hoc groups, six joint coordination activities, four joint coordination groups, three
inter-regional groups and a handful of others (`relaton/relaton#699`). The kinds scheme already
holds `regional-group`, `ad-hoc-group`, `coordination-group` and `focus-group`, so the limitation is
the parser's, not the vocabulary's. The register README acknowledges it and assigns the fix to
relaton (`README.md:81`), but the parser comment's "the structure ITU publishes per study period"
(`parsers/itu.rb:8-18`) reads as a complete claim and is not one.

## 5. The register

### 5.1 What a consumer does not get

The register is 4,442 YAML files in 20 directories plus the page readings under `readings/` (161
files across 13 bodies). It has no top-level data file: the only manifest is the table in
`org-units-data/README.md:50-78`, and the only record-level version is the vocabulary version inside
the schemes, which the records do not reference. No record carries a `schema_version` (0 of 4,442),
a model version, or a snapshot identifier. A consumer can say "the records I fetched on this date";
it cannot say "the register at snapshot X" and cannot tell which model version a record was written
against, although the model gained thirteen concepts on 2026-12-06 and `kinds.yaml` is at version 2
and `member_roles.yaml` at version 3.

The key shapes are documented: numeric ids for ISO, `FSP_ORG_ID` for CEN and IEC, acronyms for IETF
and 3GPP, slugs for the hand-built bodies and for SAC, and Japanese names for JISC. The documentation
is prose, not a machine-readable mapping, but it does describe the shapes. The problem is not the
key; it is that the shape carries no scheme, so a consumer who walks the directories must know each
body's convention to use a key.

### 5.2 The status of a body that publishes no state

The ruling is that a body publishing no state is recorded as `active` with `certainty: inferred`
(`README.md:85`). The register implements it in two incompatible ways. In one, the assignment carries
`valid.from` equal to the fetch timestamp: BIPM 30, CalConnect 18, CSA 5, JISC 7, NIST 46, OGC 97,
OIML 119. In the other, the assignment carries no validity at all: BSI 20, CIE 32, IALA 16, IHO 51,
SAC 12, WMO 44, ITU-T 4, JISC 1, NIST 1. The totals are 328 and 181 (Appendix A.8). The consequence
is a date query that behaves in opposite ways for the same ruling:

```
at("CCL-CCTF-WGFS", "2020-01-01") => nil      (BIPM; valid.from is 2026-12-06T07:40:03Z)
at("CCL-CCTF-WGFS", "2026-12-06") => active/inferred
at("JTC 08", "2020-01-01")        => active/inferred   (CIE; no validity)
at("JTC 08", "2026-12-06")        => active/inferred
at("TC-VCARD", "2020-01-01")      => nil      (CalConnect; fetch-time validity)
```

Both records say "inferred active". One answers a historical question and the other refuses it. A
consumer doing time-travel cannot rely on the register for any hand-built body without reading the
record and knowing which convention the builder chose.

### 5.3 The register does not pass its own validation

`Unit#validate!` raises on every assignment no scheme supports (`unit/checks.rb:23-37`). On this
snapshot, 171 records carry findings:

| Body | Records | Finding |
|---|---|---|
| CEN | 132 | 105 `SS` records and 27 records in 25 other kind words absent from the scheme |
| NIST | 31 | 28 posts with no role, 5 kinds with no shared concept, one `Program` concept |
| OIML | 4 | three `Subgroup`, one `CEEMS Advisory Group` |
| BSI | 3 | `mirror-of` is not a liaison type (five findings across three records) |
| JISC | 1 | `調査会` absent from the kinds scheme |

The README explains one of these — the CEN/SS reported kind — and says "a reported kind is a
finding about the register, not an error in the record" (`README.md:79`). That explanation covers
105 of the 171 records and none of the 66 others. A consumer who validates the register gets a
justified-looking error list with no key to which errors are by design. Either the register should
publish its findings alongside its records, or the README should enumerate the classes.

### 5.4 Coverage

The research examined 32 bodies. The register holds records for 19 of them, in 20 directories: ISO,
IEC, ITU-T and ITU-R, 3GPP, IETF, CEN, OGC, and the twelve bodies that publish no register
(IHO, IALA, WMO, CIE, BIPM, OIML, SAC, JISC, BSI, NIST, CSA, CalConnect). Thirteen bodies have no
records at all: DSA, ELF, Enosema, EVS, IEEE, JCGM, M3AAWG, MBxIF, PDFA, PLATEAU, Ribose, SWF and
the UN (`Appendix A.9`). The README says the snapshot holds "the feeds and registers of six bodies,
ITU's two sectors, and the twelve bodies that publish no register"
(`org-units-data/README.md:77`) and does not say that this is 19 of 32. IEEE is the conspicuous
absence: the research file counts 326 distinct free-text committee strings in our own IEEE data
(`org-units-research/ieee.md:48`), and no register exists to resolve them. JCGM is the second: it is
the one body whose members are organizations, and the research file uses it to argue that the model
must allow an organization as a member (`jcgm.md:66`); the register holds no JCGM record. The
coverage gap is a scope decision, but it is not stated as one.

### 5.5 The two ITU registers on the query surface

The register has `itu-t/` and `itu-r/`, two registers of one body (`README.md:12-13`). The query
surface cannot separate them. Every ITU record carries the same SDO agent, `ITU`; `sdo=ITU` returns
284, and `sdo=ITU-T` and `sdo=ITU-R` return 0 (`Appendix A.3`). The sector survives only in the
register URI and in the identifier scheme (`itu-t-sg` vs `itu-r-sg`). A consumer who wants the
standardization sector must filter by a substring of the URI or by a scheme, neither of which is a
documented query filter. The facets group the two sectors under one `ITU` count, so the surface
cannot answer the simplest question about one of its two registers.

### 5.6 Cross-register identity, organization references and build mode

The 29 ISO/IEC joins are computed at load. The two records of ISO/IEC JTC 1 each carry their own
register's canonical identifier and neither refers to the other
(`org-units-data/iso/45020.yaml:11-18`, `iec/3387.yaml:11-19`). A consumer who reads the files
without the index sees two units; a consumer who reads through the index sees one, canonicalised to
the least URI when no single mint exists. The register publishes no `sameAs`, no alternate identifier
of the other register's scheme on each record, and no canonical pointer. The join is a property of
the library, not of the data.

The organization references are minted URIs under `https://relaton.org/orgs/<body>/<id>` for national
bodies and secretariats (`README.md:85`). No organization record exists in the data repository, and
the agent object holds only a ref and an abbreviation (`unit/agent.rb:9-11`). An ISO member is
`ref: https://relaton.org/orgs/iso/1499, abbreviation: IANOR`; the full name, the country and any
ROR are nowhere. The same is true of the CEN Members that hold secretariats (the register holds the
number and the abbreviation) and of the SDOs of the records themselves, which are value objects. A
consumer following one of those URIs gets nothing, and a consumer wanting the name of a member must
go back to the feed that was read.

Finally, a record does not say how it was built. The README distinguishes generated registers from
hand-built ones in prose (`README.md:33-44,87-91`), but no field does: an ISO record and a WMO
record are the same shape, and a consumer cannot tell that one is regenerated from a feed and the
other was read from pages once and will not refresh until a person reruns the reading. A refresh
cadence, a build mode, or a generator version would answer the question; none exists.

## 6. The seam for part 6 (relaton/relaton#680)

### 6.1 What part 6 needs, and what neither side has

Part 6 asks for one shape: the contributor keeps the document function as its role, the organization
carries the organisation's identifiers, and the subdivision becomes a reference to a unit record
with a scheme and an optional date. It also asks that the flavour-specific shapes be replaced and
that a parse-time migration in standoc preserve the meaning of existing documents (relaton/relaton#680).

The register side of that shape is missing the function. `Relaton::Org::Unit` has no `functions`
attribute (`unit.rb:46-65`); the vocabulary exists and is orphaned (`schemes/functions.yaml`), and
the one function a unit record holds, BSI's `mirror-of`, is in the liaison list and fails the
liaison scheme. The document side is missing it too: `Relaton::Bib::Contributor::Role` enumerates
thirteen values including the typo `reazer` and lacks drafter, approver, issuer, proposer and
secretariat (`relaton/lib/relaton/bib/model/contributor.rb:5-8`). `Subdivision` carries only a type
and a subtype, and no identifier, scheme or parent (`bib/model/subdivision.rb:6-7`); the identifier
lives on the enclosing `Organization` (`bib/model/organization_type.rb:4-8,21-25`). So the document
function can be written neither on the unit nor on the contributor today, and the subdivision
reference cannot carry the scheme without changing the model.

### 6.2 The two paths and their costs

**Path A: a parse-time migration in standoc (Stage 1).** standoc is the shared parser every flavour
runs; a migration there maps each flavour's existing shape to the one shape before the presentation
XML is written. The cost is paid once in code but everywhere in effect. Every document that is
reparsed changes its XML, so every renderer that reads the old shape must be updated in the same
release, and every flavour gem must be released in lockstep. The flavours do not carry the same
information: ISO carries a full reference string as the subdivision identifier
(`org-units-research/iso.md:53-56`), GB carries an `ext/gbcommittee` type and four role types but no
SAC/TC number (`gb.md:51-55`), IETF carries a working-group name and an area with no acronym
(`ietf.md:110-123`), ITU carries a bureau/group/subgroup/workgroup chain with a serializer defect in
the archived gem (`itu.md:73-77`), IHO carries committee and workgroup codes typed as
technical-committee (`iho.md:60-64`), and IEEE carries a free-text committee string with a society
(`ieee.md:73-78`). A Stage 1 migration that maps a name to a unit reference needs a resolver; where
the document has no identifier, the resolver must match names against the register, and the register
is missing GB's 1,365 committees and IEEE's committees entirely. The migration would either fail
open (leave the old shape) or resolve wrongly (name collision).

**Path B: the modern path in Stage 2 (metanorma-document).** Stage 2 reads the presentation XML and
the modern `<metanorma>` model, and the rewriter emits the one shape from there
(`metanorma-document/README.adoc:27-30,207-211`). Stage 1 is untouched: the legacy parser and every
flavour keep producing what they produce, and the modern model maps it. The cost is per flavour and
per migration: each flavour's committee fields must be retained in the presentation XML and mapped
in the document model, and the map must be maintained until the flavour modernises. The limit is
structural: metanorma-document does not support legacy flavour root elements
(`README.adoc:207-211`), so Stage 2 reaches only the modernised flavours. The acceptance in #680 —
"no flavour carries a committee shape of its own" — cannot be met globally by Stage 2 alone; it is
met per flavour as each modernises. The compensating advantage is that no existing document changes
meaning, no renderer breaks in lockstep, and the register reference can be introduced flavour by
flavour with the register's coverage.

The costs across the flavours, in the terms of this repository's section 7:

| Flavour | Current shape | Identifier in the document | Cost under Stage 2 |
|---|---|---|---|
| ISO | contributor role author + subdivision type Technical committee/Subcommittee/Workgroup with identifier type full (`iso.md:53-56`) | Yes, the reference string | Low: parse the string, split the chain, look up `iso-reference` |
| GB | `ext/gbcommittee[@type]` plus proposer/authority/issuer roles (`gb.md:51-55`) | No; a name only | High: name matching against a register that holds 12 SAC records against 1,365 committees (`gb.md:30`) |
| IETF | `editorialgroup/committee` with the WG name and `ext/area` (`ietf.md:118-123`) | No; a name only | Medium: match the name to the acronym, or add the acronym to the document |
| ITU | `editorialgroup` with bureau/group/subgroup/workgroup, acronym SG17 (`itu.md:73-77`) | SG acronym only; no WP or Q | Medium: SG resolves, WP and Q cannot until the document carries them |
| IHO | committee and workgroup attributes, nested subdivisions all technical-committee (`iho.md:60-64`) | Yes, codes (HSSC, NCWG) | Low to medium: codes resolve, but retired codes (tsmad, hswg, sprwg) are not in the register (`iho.md:79`) |
| IEEE | `ext/editorialgroup` society/balloting_group/working_group/committee strings (`ieee.md:73-78`) | No; 326 free-text strings | Very high: no register, no acronyms, and a normalisation project precedes any reference |

The table shows that the seam's difficulty is identifier availability, not the XML. ISO and IHO can
migrate as soon as the model has a unit reference; IETF and ITU need the identifier to be added to
the document or a resolver; GB and IEEE need the register before the migration can be honest. This
is why #681 (backfill the committee data) is a prerequisite of one path and not of the other: Stage 2
can land the model and the resolver while the register catches up, and Stage 1 cannot land without
deciding what to do when the register has nothing to resolve to.

### 6.3 Recommendation for the owner's ruling

Stage 2 is the better seam. It preserves the meaning of existing documents, which is the acceptance
that matters most; it lets the register's coverage and the document model advance together; and it
does not force six flavours and their renderers into one release. The price is that the #680
acceptance is met flavour by flavour and only for modernised flavours, and that the legacy shapes
remain in Stage 1 for as long as a flavour is not modernised. Stage 1 is the only way to meet the
acceptance globally in one step, and its price is a change to every document's XML and a lockstep
release of every flavour. This document recommends Stage 2 and leaves the ruling to the owner.

## Recommendations

Each item is a decision for the owner. The options are listed with their costs; the recommendation
is the author's, not a decision.

### D1. Complete the kinds scheme, or disclose the register's findings

The register holds 138 records whose kind the scheme cannot resolve and 28 posts with no role. The
options are: add the missing terms to `kinds.yaml` (CEN `SS`, `CLC`, `Guides`, `ASD-STAN`, the AECMA
and ASD designations, the ETSI joint groups; JISC `調査会`; OIML `Subgroup` and `CEEMS Advisory
Group`; NIST `Program`), which is a data-only change and makes the scheme follow the register; widen
the concepts so a class of words maps to a concept, which changes the semantics and needs a rule for
each class; or leave the records reported and publish the findings beside the register, which keeps
the scheme small but asks every consumer to read the findings. Recommendation: add the terms and
publish the findings; the scheme is a vocabulary and should hold the words the bodies use.

### D2. Keep or constrain the catch-all concepts

`committee` and `board` overlap every specific committee and board concept, and a body's word is
mapped to different concepts in different bodies. The options are: keep the catch-alls and document
that they are broader than the specific concepts (cheap, but a query for "committee" cannot be
answered consistently); remove them and force every term to a specific concept (clean, but some
bodies' words have no specific home); or add broader/narrower relations and treat the catch-alls as
parents (the most work, and the only option that makes "every committee of every kind" a query).
Recommendation: add the broader/narrower relations and keep the catch-alls as parents.

### D3. Move duration to the body's term

Seventy-eight records disagree with the duration their scheme term gives them, and only one override
exists. The options are: add a term-level duration for every body whose term differs, which is
data-only and makes the scheme agree with the register and the research files; keep duration on the
concept and accept that the register's hand-set values contradict it, which leaves the disagreement
silent; or remove duration from the scheme and let every record state it, which makes the scheme
lose the generalisation. Recommendation: add the term-level overrides and a diagnostic that checks a
record's duration against its term. The three-duration cut itself is right and should stay.

### D4. Decide where a document function lives

The unit record has no functions, `functions.yaml` is orphaned, and `Contributor::Role` still carries
`reazer` and lacks the document functions. The options are: put the function on the document
contributor, as #680 proposes, and make `functions.yaml` the controlled vocabulary for
`Contributor::Role` (correcting `reazer` to `reader`); put a `functions` attribute on the unit
record, which makes the unit carry its document roles but duplicates the contributor; or keep a
separate unit-to-document association record, which is the most general and the most work.
Recommendation: the document-side function per #680, plus a unit-side relation for unit-to-unit facts
such as BSI's mirror and ELF's standardization target; `functions.yaml` should become the controlled
vocabulary for the contributor role, not remain an orphan.

### D5. Make provenance per fact, or stop claiming it

The README promises a source for every fact; the model gives a source per record and per status.
The options are: add a source reference to every fact that can rest on a different feed (identifier,
name, kind, parent, membership, post, secretariat, liaison, charter, scope), which is a model change
and a parser change; keep record-level sources and change the README to say so, which is honest but
leaves the research-only fact unidentifiable; or add a per-fact `sources` map only where the record
mixes live and research sources (236 records), which is a smaller change but an irregular shape.
Recommendation: per-fact source references for the facts that can differ, with the research file's
digest recorded once it is available; in the meantime, the README should not claim what the model
cannot deliver.

### D6. Replace notation-keyed identity

A bare notation is not unique across schemes (176 collisions), not unique across a body's own units
(OIML `SC1`), not stable across spelling (`JTC 22`), and not stable across periods (`WP 6B`). The
options are: keep the current rule and add a scheme-qualified lookup, which fixes the 176 collisions
but leaves OIML and WP 6B broken; key identity on the register URI and treat identifiers as lookup
attributes resolved only with a scheme and only when canonical, which fixes OIML and the numeric
collisions and requires the register to mint a URI per unit (it already does); or add a time-scoped
identity and a scope to an identifier, which is the full fix and the most work. Recommendation: the
register URI as the identity, a scheme-qualified identifier lookup that never unions on a
non-canonical identifier, and identifier validity respected for reused designations.

### D7. Repair the snapshot rule and the certainty of a date

The inferred conclusion is masked by the earlier open assignment in the date query, and a
status-change event inferred from a snapshot pair is marked stated. The options are: close the
previous assignment at the snapshot date and order the query by assignment date, which fixes the
masking; add a separate date certainty to an event, which fixes the conflation; or both, which is
the complete fix. Recommendation: both. The snapshot rule's record shape is sound; the query and
the date certainty are not.

### D8. Publish a register surface a consumer can pin

The register has no manifest, no model or vocabulary version, no build mode, two conventions for the
validity of an inferred status, and no sector filter. The options are: publish a manifest and a
schema version in every record, which is a generator change; add a version field and a
`generatedBy`/`refresh` field to the record model; fix the inferred-status convention to one rule
(open validity for a body that publishes no state, or a validity from the snapshot, not both); and
add a filter for the register or sector. Recommendation: all four, as one small release; they are
the difference between a directory of files and a register a consumer can cite.

### D9. State the register's coverage

The register covers 19 of the 32 researched bodies and does not say so; it also fails validation on
171 records and discloses one class. The options are: state the coverage in the README and the
manifest (cheap and honest); add the missing bodies, starting with IEEE and JCGM (the expensive
path, and the one #681 and #678 already scope); or both, in that order. Recommendation: state the
coverage now and treat the missing bodies as the roadmap they already are.

## Appendix A: evidence runs

The runs below were made against `relaton/relaton` at `f9e836d52` in a bundle, with the register at
`~/src/mn/wt-org-critique-data` (4,442 records) and the research files at
`~/src/mn/wt-org-critique`. They are reproducible with `Relaton::Org::Index.load(dir)` and
`Relaton::Org::Query.new(index)`.

### A.1 The MECE walk

A parser read the "## 2. Kinds of units" table of every research file, normalised the term (code
spans, parentheticals, Markdown), and matched it against that body's terms and abbreviations in
`kinds.yaml`, then against `exclusions.yaml`.

```
section-2 rows parsed: 311 from 32 files
KIND: 242
EXCLUDED: 60
CONCEPT_ONLY: 2
UNRESOLVED: 7
```

On inspection the two concept-only rows and six of the seven unresolved rows match after
normalisation (the seventh is the repeated header at `ietf.md:26`). The conclusion is 310 real rows,
302 exact and 8 normalised, none without a home.

### A.2 The ISO snapshot-rule test

The two fixtures were parsed as the previous and the current snapshot:

```
previous: 3 records (ISO/TC 11 present, ISO/TC 18 Active)
current:  9 records (ISO/TC 11 absent, ISO/TC 18 Suspended)
```

The dropped record keeps `active` (stated, no validity) and gains `concluded`
(`valid.from: 2026-12-05`, `certainty: inferred`) with a `conclusion` event dated 2026-12-05 and
certainty `inferred`. The date query returns `active/stated` at every date from 2026-11-06 to
2027-01-01, while the status search returns the record under `status: concluded, certainty:
inferred`. The changed record gains a `suspension` event with `date: 2026-12-05` and `certainty:
stated`, although the feed dates no change.

### A.3 Identity queries over the register

```
records=4442 groups=4333 cross_register=33

find("ISO/IEC JTC 1")       => iso/45020, 2 records (iso/45020, iec/3387)
find("ISO/IEC JTC 1/SC 6")  => iso/45072, 2 records
find("JTC 08")              => cie/jtc-08, 1 record, 6 paths
find("JTC22")               => cie/jtc-22, 1 record, 2 paths
find("JTC 22")              => nil
find("CCL-CCTF-WGFS")       => bipm/ccl-cctf-wgfs, 2 paths
find("JTG 1-6-8-9")         => itu-r/jtg-1-6-8-9, 4 paths
find("基本政策部会")         => jisc/基本政策部会
find("TC 1")                => iec/1231 (the IEC unit, not ISO/TC 1)
find("TC8")                 => raises (oiml/tc10-p1, oiml/tc8)
find("SC1")                 => oiml/tc10-p1, a group of 77
find("TC8/SC1")             => oiml/tc10-p1, a group of 77
find("1231")                => raises (iec/1231, ietf/ride)
find("2")                   => raises (cie/div-2, ietf/iesg)
find("6")                   => raises (cie/div-6, ietf/rsoc)
find("19930")               => raises (cen/19930, ogc/geopackage-swg-geopackage-swg)

sdo=ITU: 284, sdo=ITU-T: 0, sdo=ITU-R: 0

distinct notations: 7933
notations whose lookup raises: 176

cross-register groups: 29, all "iec+iso"
largest group: oiml/tc10-p1, 77 records
OIML records: 119; groups holding OIML records: 40
```

### A.4 Duration mismatches

```
records whose duration differs from the scheme's term duration: 78
calconnect Technical Committee time-bound vs standing x28
iho Working Group standing vs time-bound x17
cie Technical Committee time-bound vs standing x8
cie Joint Technical Committee time-bound vs standing x4
iala Working Group standing vs time-bound x6
nist (directorates and programmes) standing/nil vs time-bound x8
wmo (programme and study group) standing/time-bound vs time-bound/period-bound x4
oiml (DTG, CEEMS, CS maintenance group) standing vs time-bound x3
```

Term-level duration overrides in `kinds.yaml`: 1 (the 3GPP working group, line 205).

### A.5 Validation findings

```
records with findings: 171
bsi: 3   "mirror-of" is not a shared value of liaison_types v2
cen: 132 kind concept absent (105 SS, 27 other records)
jisc: 1  "調査会" absent from kinds
nist: 31 28 posts with no role; 5 kinds with no shared; 1 "Program"
oiml: 4  three "Subgroup", one "CEEMS Advisory Group"
```

The CEN words other than `SS`: `CLC` (2), `Guides` (2), `SMCG`, `ASD-STAN`, `C9` to `C0`, `246`,
`QUAL`, `N`, `MAT`, `ELEC`, `MECH`, `PROC`, `CENTR`, `CG-SG`, `JTF`, `SF-SSCC` (one each except
where counted).

### A.6 Research-file provenance

```
records naming a research file: 236
records whose every source is a research file: 33
  bsi 20, iho 9, calconnect 2, jisc 1, nist 1
research-file source entries: 237
entries carrying a sha256: 0
```

### A.7 CEN composition

```
sdo names: {"CEN"=>1065}
references beginning CEN/CLC: 85
references beginning CEN/SS: 105
references beginning CEN/TC: 492
workshop references: 371
records with no shared kind: 132
```

### A.8 Inferred status validity

```
bipm: from-fetch=30, no-valid=0
bsi: from-fetch=6, no-valid=20
calconnect: from-fetch=18, no-valid=0
cie: from-fetch=0, no-valid=32
csa: from-fetch=5, no-valid=0
iala: from-fetch=0, no-valid=16
iho: from-fetch=0, no-valid=51
itu-t: from-fetch=0, no-valid=4
jisc: from-fetch=7, no-valid=1
nist: from-fetch=46, no-valid=1
ogc: from-fetch=97, no-valid=0
oiml: from-fetch=119, no-valid=0
sac: from-fetch=0, no-valid=12
wmo: from-fetch=0, no-valid=44
total: from-fetch=328, no-valid=181
```

### A.9 Register coverage

```
research bodies: 32
register directories: 20 (+ readings)
covered: 19 bodies (iso, iec, itu, 3gpp, ietf, cen, ogc, iho, iala, wmo, cie,
bipm, oiml, sac, jisc, bsi, nist, csa, calconnect)
missing: dsa, elf, enosema, evs, ieee, jcgm, m3aawg, mbxif, pdfa, plateau, ribose, swf, un (13)
```
