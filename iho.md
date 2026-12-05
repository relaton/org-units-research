# IHO — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- IHO Assembly, https://iho.int/en/iho-assembly (checked 2026-12-05, page last modified 2026-05-06).
- IHO Council, https://iho.int/en/iho-council (checked 2026-12-05, last modified 2026-10-13).
- IRCC, https://iho.int/en/ircc (checked 2026-12-05).
- HSSC, https://iho.int/en/hssc (checked 2026-12-05, last modified 2025-08-21).
- Regional Hydrographic Commissions, https://iho.int/en/rhcs (checked 2026-12-05).
- `iho.int` serves a JavaScript cookie gate (`iho_v=…`); pages were read with the cookie set.
- Local code: `~/src/relaton/relaton-iho/lib/relaton_iho/{editorial_group,iho_group}.rb` and `eg.yml`; `~/src/mn/relaton/lib/relaton/iho/hash_parser_v1.rb` (lines 47–101); `~/src/mn/metanorma-iho/lib/metanorma/iho/front.rb` (lines 73–93) and `spec/metanorma/iho/committee_registry_spec.rb`.

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Assembly | general-assembly | standing (meets every 3 years) | none | main organ, representatives of Member States |
| Council | council | standing (meets yearly) | none | coordinates activity between Assemblies |
| Inter-Regional Coordination Committee (IRCC) | coordination-committee | standing | none | "steering committee of the IHO"; IHO Work Programme Programme 3 |
| Hydrographic Services and Standards Committee (HSSC) | standards-committee | standing | none | Work Programme Programme 2 |
| Regional Hydrographic Commission (RHC) | regional-commission | standing | IRCC | 15 listed in `eg.yml` under `RHCs` |
| Hydrographic Commission on Antarctica (HCA) | regional-commission | standing | IRCC | listed as an IRCC sub-body |
| Sub-Committee (CBSC, WWNWS-SC) | subcommittee | standing | IRCC | CBSC = Capacity Building Sub-Committee |
| Working Group (S-100WG, NCWG, NIPWG, DQWG, TWCWG, WENDWG, MSDIWG, CSBWG) | working-group | standing in practice, charter-scoped in principle | HSSC, IRCC, RHC | no charter dates published |
| Project Team (S-124PT, HSPT) | project-team | time-bound | committee | |
| Board / Guiding Committee (IBSC, GEBCO, GGC, SCUFN, TSCOM, SCRUM, SCOPE) | board | standing | IRCC, GEBCO | IBSC is jointly with FIG and ICA; GEBCO jointly with IOC |
| Data centre (DCDB) | data-centre | standing | IRCC | IHO Data Centre for Digital Bathymetry |
| Editorial board (IHREB) | editorial-board | standing | IHR | |
| Bureau (IHB) | secretariat | standing | none | International Hydrography Bureau |

`eg.yml` classifies every node as exactly one of `Committee`, `Workgroup` or `Commission`; there is no separate class for a project team, board or data centre.

## 3. Hierarchy and identification
- Units are identified **by abbreviation only**. There is no numeric register, no canonical URI pattern published, and no per-unit public page with a stable identifier; the site navigates by slug (`/en/ircc`, `/en/cbsc`, `/en/gebco`).
- Real abbreviations from `eg.yml`: `HSSC`, `IRCC`, `RHCs`, `NHC`, `NSHC`, `MBSHC`, `BASWG`, `ARHC`, `BHSC`, `USCHC`, `EAHS`, `EAtHC`, `SEPRHC`, `SWPHC`, `ICCWG`, `MACHC`, `SAIHC`, `NIOHC`, `RSAHC`, `SWAtHC`, `HCA`, `HPWG`, `WWNWS`, `S-124PT`, `CBSC`, `WENDWG`, `MSDIWG`, `EC-IHO`, `IENWG`, `CSBWG`, `IBSC`, `DCDB`, `GEBCO`, `GGC`, `SCUFN`, `TSCOM`, `SCRUM`, `SCOPE`, `SPRWG`, `IHR`, `IHREB`, `BUREAU`, `IMO MSC`, `NCSR`.
- Depth reaches four in the file: `IRCC → RHCs → MBSHC → BASWG`. The runtime chain is nested, not a parent pointer.
- Renaming is encoded as a `previously:` sibling key, not as an event: `HSSC` has `previously: CHRIS`; `NCWG` has `previously: CSPCWG`. No date is given for either.
- The register is complete only to the depth `eg.yml` was hand-filled. It is not an IHO publication.

## 4. Lifecycle
- IHO publishes **no lifecycle vocabulary for its own organs** on the pages read. No state names (proposed, active, suspended, dissolved), no transition dates, no deciding body for organ-level change were found. All of these are **not established**.
- Two renamings are evidenced but undated: CHRIS → HSSC and CSPCWG → NCWG (`eg.yml`, `previously:`).
- The Council "proposes the establishment of new subsidiary organs" (iho.int/en/iho-council, 2026-12-05), which makes the Council the plausible deciding body for creation — but the decision instrument and the record of past dissolutions are **not established**.
- Dissolved or merged units are not tracked anywhere we hold; nothing remains in a register.
- The IHO Portal migration (IHO CL 44/2024, cited on the HSSC page) moved committee documents behind an account, so historical evidence is now access-restricted.

## 5. Functions a unit has for a document
- The only function IHO records is "the committee that prepared this standard", carried as `:committee:` plus `:workgroup:` on the document (`metanorma-iho/lib/metanorma/iho/front.rb`, lines 73–93). No approver, no issuer, no secretariat, no liaison role is expressed.
- `relaton/iho/hash_parser_v1.rb#editorialgroup_hash_to_bib` turns each committee chain into one contributor with `role type="author"` and `role/description="committee"`, on `organization = "International Hydrographic Organization" / "IHO"`, with a nested `subdivision` chain all typed `technical-committee`.
- The IRCC page names real functions for the parent body — it "supervises the IHO Capacity Development Strategy", "promotes the wider use and collection of marine data", "is responsible for the policy matters related to WEND" — but these are corporate functions, not document functions.
- Stage at which a unit acts: **not established**.

## 6. Membership and posts
- IRCC membership is ex officio by chair: "the Chairs of the Regional Hydrographic Commissions, the Chairs of HCA, CBSC, WWNWS-SC, IBSC, WENDWG, IENWG, MSDIWG, CSBWG and the GEBCO Guiding Committee" (iho.int/en/ircc, 2026-12-05). Meetings are open to all IHO Member States; accredited IGOs and NGIOs may attend as observers.
- Named posts published for IRCC on 2026-12-05: Chair Mr Thomas DEHLING (Germany), Vice-Chair Ms Jennifer JENCKS (USA), Secretary Director Adam GREENLAND (IHO Secretariat), assisted by Assistant Director Leonel MANTEIGAS. No term dates are given.
- RHC membership: "IHO Member States together with other regional States that wish to participate" (iho.int/en/rhcs, 2026-12-05) — so RHC membership is not co-extensive with IHO membership.
- No member list with validity dates is published on any page read.

## 7. What we hold today
- `relaton-iho/lib/relaton_iho/eg.yml` — a hand-maintained nested tree of abbreviations, names and a `class` (`Committee`|`Workgroup`|`Commission`), with `previously:` for two renamings. This is our only IHO unit register.
- `relaton-iho/lib/relaton_iho/iho_group.rb` — `IhoGroup(abbreviation, name, subgroup)` and `expand(abbr)`, which resolves an abbreviation to a full chain; the classes `Committee`, `Workgroup`, `Commission` differ only in XML element name. Note `Commission#to_xml` emits the misspelled element `commisstion`.
- `relaton-iho/lib/relaton_iho/editorial_group.rb` — `EditorialGroupCollection` holding a flat array of chains.
- `metanorma-iho` attributes: `:committee:`, `:workgroup:`, and `_2`/`_3` suffixed repeats; the spec `committee_registry_spec.rb` asserts codes `hssc ircc ihb`, `tsmad s-100wg encwg ncwg nipwg dqwg hswg sprwg`, `csbwg wendwg wwnws ibsc cdsc cbsc ienwg jwg-mgi dcdb`.
- Missing: no status, no dates, no members, no posts, no parent-by-reference, no canonical identifier, no secretariat. Codes are ambiguous across spellings (`cdsc` vs `cbsc` both appear in the spec; `eg.yml` has `CBSC` only).

## 8. Proposal for the relaton org-unit record
- `kind`: `{scheme: iho, concept: assembly|council|committee|subcommittee|commission|workgroup| project-team|board|data-centre|editorial-board|bureau, shared: general-assembly|council| coordination-committee|standards-committee|subcommittee|regional-commission|working-group| project-team|board|data-centre|editorial-board|secretariat, duration: standing|time-bound}`. Only project-team is time-bound by design.
- `identifiers`: one scheme, `iho-abbreviation`, notation exactly the upper-cased code (`HSSC`, `IRCC`, `NCWG`, `S-124PT`, `GEBCO`). No numeric scheme exists.
- `names`: `en` only, from `eg.yml` `name` (some are ALL CAPS and need title-casing as a derived display form, never as the stored name). `fr` names are **not established**.
- `status`: no SDO-published vocabulary exists, so every record carries a single `{status: active, valid: {from: null}, source: {feed: iho-eg-yml, at: "2026-12-05"}, certainty: inferred}`.
- `parent`: derived from the `eg.yml` nesting; `previously:` becomes a `renaming` event with `previousIdentifier` and **no date** (`date: null`, `certainty: stated`).
- `secretariat`: for IRCC and other committees the Secretariat is the IHO Secretariat (IHB), so record `secretariat: IHB` with validity open; per-committee secretariats otherwise **not established**.
- `members`: role `chair`, `vice-chair`, `secretary` as posts held by named persons, validity open and sourced to the page; organizational membership recorded as `member-state` with no validity.
- `liaisons`: IBSC (FIG, ICA), GEBCO (IOC) and `EC-IHO`/`IENWG` are joint or liaison bodies — model them as `rel:Liaison` with `rel:liaisonType: joint` on the unit itself.
- Source feed: a snapshot of `eg.yml` plus the four iho.int pages, each with fetched-at.

## 9. Open questions
- Is there an authoritative IHO organigram with dates (IHO Publication M-1 is named on the Council page as the source of the General Regulations — does it list organs with creation dates)?
- What are the current HSSC working groups, and did the HSSC restructure retire codes the corpus still uses (`tsmad`, `hswg`, `sprwg`, `hdcg`)?
- Is `cdsc` a real code distinct from `cbsc`, or a corpus typo?
- Who decides establishment and dissolution of a subsidiary organ, and in which instrument?
- Do RHCs have their own constitutive documents with dates?
- Should the four-level nesting be flattened into `parent` intervals, and what is the URI?
