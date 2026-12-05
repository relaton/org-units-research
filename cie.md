# CIE — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- How it is organized, https://www.cie.co.at/about-cie/how-it-organized (checked 2026-12-05).
- Technical Management Board, https://www.cie.co.at/about-cie/how-it-organized/technical-management-board (checked 2026-12-05).
- Membership, https://www.cie.co.at/about-cie/membership ("Last updated November 2026", checked 2026-12-05).
- Divisions and technical work, https://www.cie.co.at/technical-work (checked 2026-12-05).
- Division 1 Technical Committees, https://www.cie.co.at/technical-work/division/div1/technical-committees (checked 2026-12-05).
- Division 1 Reporterships, https://www.cie.co.at/technical-work/divisions/division1/reporters (checked 2026-12-05).
- Note: `cie.co.org` does not resolve (DNS failure on 2026-12-05); the live domain is `www.cie.co.at`.
- Local code: `~/src/relaton/relaton-cie/lib/relaton_cie/` (scrapper, bibliography, bibliographic_item — no committee model) and `~/src/relaton/relaton-data-cie/data/` (1145 files).

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| National Committee (NC) | national-body | standing | none | one per country; 38 member bodies listed |
| Associate National Committee | national-body-associate | time-bound (four-year period) | none | "Associate National Committee Membership is for a four year period" |
| General Assembly | general-assembly | standing (at least every 4 years) | none | "consisting of the Presidents of the NCs" |
| Governing Board | governing-board | standing | General Assembly | President, President Elect, Treasurer, Secretary General, Vice Presidents, Division Directors |
| Technical Management Board (TMB) | technical-management-board | standing | Governing Board | approves creation/disbanding of TCs |
| Division (1, 2, 3, 4, 6, 8) | division | standing | TMB / Governing Board | **six**; Divisions 5 and 7 do not exist |
| Technical Committee (`1-104`, `JTC 08 (D1/D2/D3/D4/D6/D8)`) | technical-committee | time-bound (deliverable-scoped) | Division, or several Divisions for a JTC | small group of experts |
| Joint Technical Committee (`JTC22 (D8/D1)`) | joint-technical-committee | time-bound | two or more Divisions | carries the parent Divisions in its own identifier |
| Reportership (`DR 1-60`) | reportership | time-bound (topic-scoped) | Division | held by **one named person** |
| Central Bureau | secretariat | standing | none | Vienna |

Division 1's page is headed "Division 1: Vision and Colour" and the site lists Divisions "1: Vision and Colour", "2: Physical Measurement of Light and Radiation", "3: Interior Environment and Lighting Design", "4: Transportation and Exterior Applications", "6: Photobiology and Photochemistry", "8: Image Technology". Why 5 and 7 are absent is **not established** from the pages read.

## 3. Hierarchy and identification
- The identifier of a Technical Committee is `<division>-<number>`: `1-95`, `1-96`, `1-99`, `1-100`, `1-101`, `1-102`, `1-103`, `1-104` (Division 1 page, 2026-12-05). A Joint Technical Committee is `JTC <number>` with its parent Divisions in parentheses: `JTC22 (D8/D1)`, `JTC 08 (D1/D2/D3/D4/D6/D8)`, `JTC 12 (D2/D1/D8)`, `JTC 16 (D1/D8)`. Note the inconsistent spacing — `JTC22` and `JTC 08` both occur on the same page.
- A Reportership is `DR <division>-<number>`: `DR 1-60`, `DR 1-64`, `DR 1-69`, `DR 1-70`, `DR 1-72` to `DR 1-77` (Division 1 Reporterships page, 2026-12-05).
- Older publications carry a different form again: `TC 6-26`, `TC 6-30`, `TC 6-38` appear in the abstract of `relaton-data-cie/data/cie-134-1999.yaml`, and `TC 1-36` in `data/cie-x007-1993.yaml` — the `TC` prefix is used in prose but not in the current register.
- **A JTC identifier is its own parent chain.** `JTC 08 (D1/D2/D3/D4/D6/D8)` names six parents inline, which is a multi-parent fact no single-valued `parent` field can hold.
- Depth: Division → TC or Reportership (two levels); a JTC sits under several Divisions at once.
- No numeric register ID, no canonical URI pattern, and no machine-readable register is published. The register is a set of paginated HTML tables per Division.

## 4. Lifecycle
- The **decision authority is explicit and singular**: "the Technical Management Board (TMB) is coordinating the technical work of the Commission, including, the approval of the creation or disbanding of Technical Committees, the approval of the appointment of chairs of Technical Committees and the approval of technical publications" (TMB page, 2026-12-05). So the TMB creates, appoints chairs for, and disbands TCs.
- No state vocabulary is published: no `proposed`, `active`, `suspended`, `dissolved` labels. All **not established**.
- No creation, disbanding or renaming dates for any TC or Reportership were found.
- Retired TCs are not listed: the Division 1 TC page shows only current TCs, and the gaps in the numbering (…`1-95`, `1-96`, then `1-99`…) are the only trace of concluded committees. Those gaps are evidence, not a record.
- Membership lifecycle is the one dated thing in the CIE structure: an Associate National Committee membership "is for a four year period", and Governing Board "officers are elected for a 4 year term by the National Committees (General Assembly)" (how-it-organized page, 2026-12-05).

## 5. Functions a unit has for a document
- "The purpose of a Committee is to create draft Documents, for example draft standards, recommendations, guidelines, and manuals" (ARM-style ToR quoted on the CIE Division pages, Division 1 page 2026-12-05). So a TC or Reportership **drafts**; the TMB **approves** the technical publication.
- CIE publication identifiers carry the producing body only in the prose of the abstract, never in the identifier: `cie-134-1999.yaml` describes "134/1 TC 6-26 report", "134/2 TC 6-30 report", "134/3 TC 6-38 report" — i.e. one volume, three producing TCs, recorded as free text.
- Reporterships produce reports and recommendations; the CIE-x007-1993 abstract shows a reportership being *proposed* by a symposium ("recommended the establishment of a reportership to advise CIE").
- Our data records **no committee function at all** — see §7.

## 6. Membership and posts
- National Committees: "each country can have only one National Committee", approval of an application "is decided by the National Committees" (membership page, 2026-12-05). 38 member bodies on 2026-12-05, including two explicitly Associate: Saudi Arabia (Associate NC) and Chinese Taipei (Associate NC).
- Other member categories on the same page: **Supportive Members** (international or regional organizations; three tiers Gold, Silver, Basic), **Affiliate Members** (organizations in a country without an NC, "usually the national metrology institute or national standards body"; "can participate in the technical work of the CIE without voting right"), and **Network Members**.
- Division membership: "each National Committee is entitled to have one voting member in each Division" (technical-work page, 2026-12-05) — so a Division's voting membership is exactly the set of NCs, one person each.
- Division Officers are a separate published page per Division (`/division1/division-officers`), and each Division has an "Official Division Members" page — a real per-unit membership register. Whether those pages carry term dates is **not established** (not read on 2026-12-05).
- A Reportership is held by one named person, published with a title and a reporter name: `DR 1-60` "Future colour-difference evaluation" — Ruili He; `DR 1-64` "Real colour gamut" — Li Changjun; `DR 1-69` — Shao-Tang Hung; `DR 1-70` — Jisoo Hwang; `DR 1-72` — Hellwig Luke; `DR 1-73` — Ashraf Maliha; `DR 1-74` — Shining Ma; `DR 1-75` — Jiaye Li; `DR 1-76` — Jiaye Li; `DR 1-77` — Yan Lu (2026-12-05). Note `DR 1-75` and `DR 1-76` share one reporter, so a reportership is a post, not a person.
- TMB composition on 2026-12-05: Vice-President Technical Tony Bergen (Australia) as chair, Vice-President Standards Peter Thorns (UK), Secretary General Diana Wernisch (Austria, ex-officio), and six Division Directors: Kaida Xiao (UK), Dong-Hoon Lee (South Korea), Nozomu Yoshizawa (Japan), Dionýz Gašparovský (Slovakia), Wei Zhang (China), Noel Richard (France).

## 7. What we hold today
- `relaton-cie/lib/relaton_cie/` has `scrapper.rb`, `bibliography.rb`, `bibliographic_item.rb`, `hash_converter.rb`, `name_parser.rb`, `xml_parser.rb`, `data_fetcher.rb` — **no committee, division or reporter model**.
- `relaton-cie` fetches from a static index (`relaton-data-cie/index-v1.yaml`, `index-v2.yaml`) and does no live scraping of CIE pages.
- `relaton-data-cie/data/` holds 1145 YAML files. Sampling 400 records, the keys present are `id`, `schema_version`, `type`, `source`, `docidentifier`, `docnumber`, `contributor`, `language`, `script`, `ext`, `date`, `abstract`, `title`, `relation`, `edition`. **No `editorialgroup`, no committee, no division, no reporter field exists anywhere in the data.**
- Grep across all 1145 files: `division` occurs 6 times and `reporter` twice, all inside free-text `abstract` prose (e.g. `data/cie-134-1999.yaml` "within CIE Division 6", `data/cie-x009-1995.yaml` "recommended the establishment of a reportership"). Zero structural occurrences.
- `contributor` in our CIE data records only CIE itself as author/publisher, with no subdivision.

## 8. Proposal for the relaton org-unit record
- `kind`: `{scheme: cie, concept: national-committee|associate-national-committee| general-assembly|governing-board|technical-management-board|division|technical-committee| joint-technical-committee|reportership|central-bureau, shared: national-body| national-body-associate|general-assembly|governing-board|technical-management-board|division| technical-committee|joint-technical-committee|reportership|secretariat, duration: standing| time-bound}`. Time-bound: associate NC, TC, JTC, reportership. Standing: the rest.
- `identifiers`: scheme `cie-tc` for `1-104` (notation includes the Division prefix — do not split it, because the prefix *is* the parent); scheme `cie-jtc` for `JTC 08`; scheme `cie-dr` for `DR 1-60`; scheme `cie-division` for `1`. Record both `JTC22` and `JTC 08` spellings as separate identifier assignments with `canonical: false` on the non-canonical one, and flag the spacing inconsistency rather than normalizing it away.
- `names`: `en` only from the register. `fr`/`de` names are **not established**; CIE publishes in English with French and German summaries, which is a publication fact, not a unit name.
- `parent`: a **multi-parent** fact for JTCs. Model `parent` as a collection of `rel:Parentage` (`JTC 08` → Divisions 1, 2, 3, 4, 6, 8) and keep a separate single-valued `primaryParent` for tree navigation, sourced as our own choice and marked `canonical: false`.
- `status`: no CIE vocabulary, so `{status: active, certainty: inferred, valid: {from: null}, source: {feed: cie-web, at: "2026-12-05"}}`. Numbering gaps in a Division's TC list become `{status: concluded, certainty: inferred, evidence: "number absent from the register"}` — an inference, never a stated fact.
- `members`: `national-committee` members with role `voting-member` (one per NC per Division); Supporting/Affiliate/Network as `rel:Membership` with `rel:liaisonType`-style categories and, for Affiliate, an explicit `voting: false`.
- `posts`: `reporter` as an `org:Post` **per reportership**, `heldBy` a person, validity open; `chair` for TCs (the TMB "approves the appointment of chairs of Technical Committees"); `division-director`, `vice-president-technical`, `vice-president-standards`, `secretary-general`, `president`, `president-elect`, `treasurer`.
- `events`: `formation` and `dissolution` with `decidedBy: TMB` and `date: null`; `certainty: stated` for the authority, `inferred` for the date.
- Source feed: the per-Division TC, Reportership, Officers and Division Members pages, plus the TMB and membership pages, each with fetched-at.

## 9. Open questions
- What happened to Divisions 5 and 7, and when?
- Do the "Division Officers" and "Official Division Members" pages carry term dates?
- Is there an archived list of disbanded TCs and lapsed reporterships, so that numbering gaps can be resolved into dated events instead of inferences?
- What is the canonical spelling of a JTC identifier — `JTC22` or `JTC 08`?
- Is the `DR` prefix universal across Divisions, or do some Divisions use another letter?
- Who appoints reporters, and is a reportership ever converted into a TC (a `replaced` event)?
- Does CIE publish French or German names for its Divisions?
