# JCGM — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- JCGM, https://www.bipm.org/en/committees/jc/jcgm (checked 2026-12-05).
- JCGM all members, https://www.bipm.org/committees/jc/jcgm/members (checked 2026-12-05).
- JCGM-WG1 (GUM), https://www.bipm.org/en/jcgm-wg1-gum (checked 2026-12-05); WG page also at `/committees/jc/jcgm/wg/jcgm-wg1-gum`.
- JCGM Charter (PDF), https://www.bipm.org/documents/20126/2071204/JCGM+Charter.pdf/298fcd3e-a464-f7e4-045f-8bd35429ee90 (linked from the JCGM page; the PDF was **not** read on 2026-12-05 — see §9).
- Joint Committees index, https://www.bipm.org/en/committees/jc (checked 2026-12-05).
- Local code: `~/src/relaton/relaton-bipm/lib/relaton_bipm/data_outcomes_parser.rb` (line 45, directory list includes `jcgm`), `~/src/relaton/relaton-data-jcgm/` (`index-v1.yaml`, `static/jcgm/*.yaml`, `data/jcgm/meeting/*.yaml`), `~/src/mn/metanorma-bipm/lib/metanorma/bipm/converter.rb` line 80 (`@jcgm = node.attr("committee-acronym") == "JCGM"`).

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Joint Committee for Guides in Metrology (JCGM) | joint-committee | standing | none | eight member organizations; BIPM provides the secretariat |
| JCGM Working Group 1 (JCGM-WG1:GUM) | working-group | standing | JCGM | "has responsibility for maintaining the Guide to the Expression of Uncertainty in Measurement" |
| JCGM Working Group 2 (JCGM-WG2:VIM) | working-group | standing | JCGM | "has responsibility for the VIM" |
| Chair | officer-post | standing, term-based | JCGM | held ex officio by the BIPM Director |
| Executive Secretary | officer-post | standing | JCGM | a BIPM staff member |

That is the whole structure: **one committee, two working groups, two officers.** No subgroups, no task teams, no study groups are listed on 2026-12-05. Whether the working groups may create their own subgroups is **not established** (the Charter was not read).

## 3. Hierarchy and identification
- Abbreviations: `JCGM`, `JCGM-WG1`, `JCGM-WG2`. The site also uses a colon form for the same bodies: `JCGM-WG1:GUM` and `JCGM-WG2:VIM` — the colon suffix is the subject tag, not a separate identifier. Both spellings appear on one page, so record them as two assignments.
- A third spelling appears in the meeting list: the JCGM page lists upcoming "JCGM-WG1:GUM" but the circulation documents are numbered `JCGM-WG1:GUM-2025-01`, `JCGM-WG1:GUM-2025-02`, `JCGM-WG1:GUM-2025-03` (JCGM-WG1 page, 2026-12-05) — i.e. **the working-group tag is a prefix of the document identifier**.
- Canonical URIs exist and are stable: `https://www.bipm.org/en/committees/jc/jcgm` for the committee, `https://www.bipm.org/committees/jc/jcgm/wg/jcgm-wg1-gum` and `…/wg/jcgm-wg2-vim` for the working groups, `…/jcgm/members`, `…/jcgm/meetings`, `…/jcgm/publications` for the facets.
- Meeting identifiers are sequence-numbered: "29th meeting of the JCGM" (22 January 2027), "28th meeting of the JCGM" (23 January 2026); the URL pattern `/committees/jc/jcgm/28-2026` and `/committees/jc/jcgm/29-2027` confirms a `<seq>-<year>` meeting key.
- Documents are identified `JCGM <number>:<year>` — `JCGM 100:2008`, `JCGM 104:2009`, `JCGM 106:2012` — and by part for the GUM suite: `JCGM GUM-6:2020` (`relaton-data-jcgm/static/jcgm/gum-6-2020.yaml`, `104-2009.yaml`, `index-v1.yaml`). The suite is also cited as "GUMsuite:2026" on the publications list.
- Depth: two (JCGM → WG). Flat and complete.

## 4. Lifecycle
- **No state vocabulary, no dates.** BIPM publishes no `proposed`, `active`, `suspended`, `dissolved` labels for the JCGM or its working groups, and no formation, renaming or dissolution dates. All **not established**.
- The only structural-history fact stated is a **predecessor relationship of function, not of unit**: "The JCGM has taken over responsibility for these two documents from **ISO TAG 4**, who originally published them under the auspices of the BIPM, IEC, IFCC, ISO, IUPAC, IUPAP and OIML" (JCGM page, 2026-12-05). So the *responsibility* moved from ISO TAG 4 to the JCGM; the page does not say the JCGM was created from TAG 4, and the transfer date is not given.
- The Charter is the constitutive instrument and is dated in our own data as `[JCGM] JCGM Charter (2009)` in the publications list — the year appears in BIPM's own citation, so **2009** is stated for the Charter document, not necessarily for the Committee's formation.
- The JCGM is one of three Joint Committees on BIPM's index (JCGM, JCTLM, JCRB), and nothing on the index or the JCGM page records any change to that set.
- Working-group continuity is evidenced only by the meeting cadence: JCGM-WG1 meets roughly twice a year (17–21 November 2025, 10–13 June 2025, 21–24 April 2026, 16–20 November 2026, 20–23 April 2027) — the list is continuous, which is consistent with an uninterrupted body.

## 5. Functions a unit has for a document
- The JCGM is the **author** of the guides. `relaton-data-jcgm/static/jcgm/104-2009.yaml` records `contributor: - organization: name: International Bureau of Weights and Measures` — i.e. our data credits **BIPM**, not the JCGM, as the corporate author.
- The **working group** is the real drafting unit and it is not recorded structurally at all: our JCGM records carry no `committee`, no `workgroup` and no `editorialgroup`. The drafting WG is recoverable only from the document family (`JCGM 100` = GUM = WG1; the VIM = WG2).
- Publication is by BIPM on behalf of the eight member organizations; `JCGM 104:2009`'s `source` is a `bipm.org` PDF URL, confirming BIPM as the issuing host.
- Document types in our data: `standard` for the guides, and a separate `meeting` series (`data/jcgm/meeting/11.yaml` … with `_type: pubid:jcgm:meeting`), so meetings are first-class Relaton items with their own identifiers.

## 6. Membership and posts
- **Eight member organizations**, enumerated on the members page (2026-12-05): BIPM (Bureau international des poids et mesures), Global ACI (Global Accreditation Cooperation Incorporated), IEC, IFCC (International Federation of Clinical Chemistry and Laboratory Medicine), ISO, OIML, IUPAC, IUPAP. Membership is **organizational**, not national and not individual — the only body in this set with that shape.
- The mission statement names the same seven auspices plus BIPM: "under the auspices of the BIPM, IEC, IFCC, ISO, IUPAC, IUPAP and OIML" — that is seven, while the members page lists eight, the eighth being Global ACI. So **Global ACI is a current member that the historical mission sentence does not name**, which is evidence of a membership change with no date.
- Posts on 2026-12-05: Chair Dr A. Koo (Director of the BIPM, France); Executive Secretary Mr R. Sitton (BIPM, France). Both are BIPM officers, so the Chair is held **ex officio**.
- WG-level named contacts appear in the meeting lists: Carine Michotte for `JCGM-WG1:GUM`, Robert Sitton for `JCGM-WG2:VIM` and for the JCGM itself. Their formal post titles are **not established** from these pages.
- No term dates, no appointment dates, no member validity dates are published.

## 7. What we hold today
- `relaton-data-jcgm/` is a **static document dataset** (`static/jcgm/*.yaml` for the guides, `data/jcgm/meeting/*.yaml` for meetings) indexed by `index-v1.yaml` with typed pubids (`pubid:jcgm:guide`, `pubid:jcgm:meeting`).
- `relaton-bipm/lib/relaton_bipm/data_outcomes_parser.rb` line 45 includes `jcgm` in the parsed directory list `cctf,cgpm,cipm,ccauv,ccem,ccl,ccm,ccpr,ccqm,ccri,cct,ccu,jcgm,jcrb`, and `acronyms.yaml` carries `JCGM: en: Joint Committee for Guides in Metrology` (English only, **no `fr` name**, unlike every other BIPM acronym).
- `metanorma-bipm/lib/metanorma/bipm/converter.rb` line 80 branches the whole document shape on `node.attr("committee-acronym") == "JCGM"`, so JCGM is a hard-coded special case in the flavour.
- The JCGM records themselves carry **no organizational unit at all** — no committee, no workgroup, no editorialgroup; the author is BIPM.
- Missing: no register of the two WGs, no member organizations, no posts, no Charter date, no French name for JCGM, no WG attribution on any guide.

## 8. Proposal for the relaton org-unit record
- `kind`: `{scheme: jcgm, concept: joint-committee|working-group, shared: joint-committee| working-group, duration: standing}`. Both standing; nothing in this body is time-bound.
- `identifiers`: scheme `jcgm-abbreviation` (`JCGM`, `JCGM-WG1`, `JCGM-WG2`), scheme `jcgm-subject-tag` for the colon forms (`JCGM-WG1:GUM`, `JCGM-WG2:VIM`) with `canonical: false` but **searchable**, because they are the prefixes of real document identifiers (`JCGM-WG1:GUM-2025-01`). Scheme `bipm-url` for the canonical `bipm.org` path as primary URI.
- `names`: `en` from BIPM. A `fr` name for JCGM is **not established** — do not synthesize one; `acronyms.yaml` has `en` only.
- `status`: `{status: active, certainty: inferred, valid: {from: null}}` for all three units.
- `events`: one `formation` with `date: {year: 2009}` **only if** the Charter is read and confirms it; until then record the event with `date: null` and `decision: "JCGM Charter (2009)"`, `certainty: stated` for the instrument and `inferred` for the date. Add one `rel:responsibilityTransfer` (or a `replaced` event on the *function*, not on a unit) from **ISO TAG 4** to JCGM, `date: null`, `certainty: stated`.
- `parent`: JCGM → WG, one open interval each. JCGM's own parent is **none**; instead it has eight `member` organizations, which is the load-bearing relationship here.
- `members`: `rel:Membership` with `org:member` = organization for all eight (BIPM, Global ACI, IEC, IFCC, ISO, OIML, IUPAC, IUPAP), role `member-organization`, validity open, and a note that Global ACI is absent from the historical mission sentence. This is the one body where `members` are organizations, so the shared model must allow an organization as `org:member`.
- `posts`: `chair` (held ex officio by the BIPM Director — record `rel:exOfficio: true`) and `executive-secretary` (a BIPM staff post — record `employer: BIPM`).
- `liaisons`: the eight members are not liaisons; model them as members. Any liaison to ISO TAG 4 is historical and belongs on the event, not on a `rel:Liaison`.
- Source feed: the JCGM, members, WG1 and WG2 pages with fetched-at; the Charter PDF once read.

## 9. Open questions
- **What does the JCGM Charter actually say** about formation date, member admission/withdrawal, WG creation, and dissolution? The PDF was not read on 2026-12-05 and it is the only constitutive instrument.
- When was Global ACI admitted, and did it replace an earlier member?
- Was ISO TAG 4 disbanded when responsibility moved, and on what date? That would be a `replaced` event crossing two SDOs (ISO and BIPM).
- Is there a French name for the JCGM, and for its working groups?
- What are the formal titles of the WG-level contacts (Carine Michotte, Robert Sitton) — convener, secretary, or executive secretary?
- Do the working groups have published membership lists with validity?
- Should JCGM documents credit the working group as author rather than BIPM?
