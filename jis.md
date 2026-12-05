# JIS (JISC) — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- 産業標準化法 (Industrial Standardization Act, 昭和24年法律第185号, e-Gov Law ID 324AC0000000185), Chapters 2–4, fetched from the e-Gov law API https://laws.e-gov.go.jp/api/1/lawdata/324AC0000000185, checked 2026-12-05. (Human-readable page: https://laws.e-gov.go.jp/law/324AC0000000185.)
- 日本産業標準調査会規則 (Rules of the Japanese Industrial Standards Committee, 平成13年経済産業省令第2号, latest supplementary provision in force 2024-07-01), fetched from https://laws.e-gov.go.jp/api/1/lawdata/413M60000400002, checked 2026-12-05.
- METI 審議会資料 (council documents of the Standards and Conformity Assessment Policy Office), https://www.meti.go.jp/policy/economy/hyojun-kijun/maintenance/document.html, page updated 2026-11-25, checked 2026-12-05 (direct HTTP fetch returns 403; read through a reader service).
- JISC site https://www.jisc.go.jp/ returned "JISC 日本産業標準調査会　システム停止のお知らせ" (system stopped for maintenance) on 2026-12-05; the committee roster pages there could not be read.
- Local code: /Users/mulgogi/src/relaton/relaton/lib/relaton/jis/scraper.rb, data_fetcher.rb; /Users/mulgogi/src/relaton/relaton/spec/jis/fixtures/jis_x_0208_1997.html, jis_x_0208.xml; /Users/mulgogi/src/mn/metanorma-jis/lib/metanorma/jis/front.rb, cleanup.rb; /Users/mulgogi/src/mn/mn-samples-jis/sources/*.adoc.

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| 日本産業標準調査会 (Japanese Industrial Standards Committee, JISC), "調査会" | deliberative council (審議会) placed in METI by statute | standing | METI | Art. 3; up to 30 委員 (Art. 4); formerly 日本工業標準調査会 (the ordinance was enacted under that name) |
| 総会 (plenary) | plenary | standing | 調査会 | "第42回日本産業標準調査会 総会（書面審議）" 2026-09-28 |
| 部会 (division): 基本政策部会, 標準第一部会 | division / section | standing (set "as the JISC determines") | 調査会 | Rules Art. 3; "第113回標準第一部会" 2026-09-30; other division names from search results are not confirmed |
| 専門委員会 (expert committee), e.g. 化学・環境技術専門委員会, 土木技術専門委員会, 医療機器技術専門委員会, 金属・無機材料技術専門委員会, 適合性評価・管理システム・サービス規格専門委員会 | technical committee (expert body) | standing; members leave when the matter ends (Art. 7) | 部会 or 調査会 — the parent of each is not established | meeting ordinals run per committee ("第55回化学・環境技術専門委員会") |
| 原案作成委員会 (drafting committee for one JIS) | project committee | time-bound | 原案作成団体 (not established) | METI publishes "原案作成委員会名簿" per JIS number |
| 原案作成団体 (drafting organization), e.g. 一般財団法人　日本規格協会 (JSA) | standards development organization | standing | — | printed in the JIS catalogue row "原案作成団体" |
| 認定産業標準作成機関 (accredited industrial-standards drafting organization) | accredited SDO | time-bound by accreditation | — | Art. 22–29; accreditation by 主務大臣, renewed at least every 3 years (Art. 23) |
| 国内委員会 (national committee mirroring an ISO/IEC TC) | national mirror committee | not established | not established | seen in search results (e.g. "SC28国内委員会"); not confirmed on a JISC page |

## 3. Hierarchy and identification
- Statutory chain: METI → 調査会 → 部会 → (専門委員). The Act places 臨時委員 and 専門委員 at the 調査会 level (Art. 6, 7); the Rules let the chair assign them to a 部会 (Art. 3 §2) and let a 部会's vote stand for the JISC's vote (Art. 3 §6). Whether a 専門委員会 is a 部会, a sub-body of one, or a separate construct is not established from the fetched text.
- Identifier scheme: none published. Units are named, not numbered; the only numerals are meeting ordinals ("第113回標準第一部会", "第28回土木技術専門委員会") which count meetings, not units.
- Document-side identification: a JIS item carries "原案作成団体" as a name string; the JSA Webdesk fixture shows "一般財団法人　日本規格協会" for JIS X 0208 (jis_x_0208_1997.html, line ~529).
- Canonical URI: none established. Documents per meeting are PDFs under meti.go.jp with no stable unit path; the JISC site is offline (2026-12-05).
- Completeness: METI publishes per-meeting 委員名簿 (member lists), 議事録 (minutes) and 調査審議報告書 (deliberation reports) per JIS number; a consolidated register of all 専門委員会 is not established.

## 4. Lifecycle
- Members: term "二年" (2 years, Art. 4 §3), removal allowed for special reasons; reappointment allowed and a substitute serves the remainder (Rules Art. 1 §1–2).
- 臨時委員 (temporary member) "当該特別の事項の調査審議が終了したときは、退任する" (retires when the special matter is finished, Art. 6 §3); 専門委員 likewise (Art. 7 §4).
- 部会: "調査会は、その定めるところにより、部会を置くことができる" (the JISC may establish divisions as it determines, Rules Art. 3 §1). A dissolution procedure or a status vocabulary for divisions and expert committees is not established; the JISC site that would list them is offline.
- 認定産業標準作成機関: 認定 (accreditation, Art. 22), 更新 (renewal, Art. 23: loses force after the period, not shorter than 3 years, set by cabinet order), 変更の認定 (Art. 24), 業務廃止の届出 (notice of closure, Art. 25, cited by Art. 18 §3), 取消し (cancellation, Art. 27). Standards whose drafter lost accreditation are treated as minister-established (Art. 18 §3).
- Dates for the renaming of the council (日本工業標準調査会 → 日本産業標準調査会) are not established from the fetched text; search results attribute it to the 2019 amendment of the Act.

## 5. Functions a unit has for a document
- 調査審議 and 答申 (deliberation and report): JISC "産業標準の案を審議し、その結果を主務大臣に答申" (Art. 13 §1); the competent minister must obtain the JISC's 議決 before establishing a standard (Art. 11) — except drafts submitted by an 認定産業標準作成機関 (Art. 14 §2, 15 §2).
- 原案作成 (drafting): by a 原案作成団体 or an 認定産業標準作成機関; a 原案作成委員会 and its 名簿 are published per document.
- 制定・確認・改正・廃止 and 公示 (establishment, confirmation, revision, abolition; public notice) rest with 主務大臣 (Art. 11–19). 庶務 (secretariat work) is handled by 経済産業省イノベーション・環境局基準認証政策課 (Rules Art. 5).
- Our flavour's words: "investigative organization" (調査審議 body, role authorizer), "investigative committee" (role authorizer), "corporate author", "publisher".

## 6. Membership and posts
- 委員 ≤30, "学識経験のある者のうちから、関係各大臣の推薦により、経済産業大臣が任命" (Art. 4 §2); 会長 elected by mutual vote of members (Art. 5); 部会長 elected by the division's members (Rules Art. 3 §3).
- 専門委員 appointed by the METI minister on the chair's proposal (Art. 7 §3); all posts are 非常勤 (non-permanent, Rules Art. 1 §3).
- Quorum and voting: majority of members and relevant temporary members present; ties decided by the chair (Rules Art. 4).
- Names are published per meeting (委員名簿 PDFs); validity intervals per member are not published as data — not established.

## 7. What we hold today
- relaton-jis scraper.rb:233–252: reads the JSA page row "原案作成団体" and emits a contributor with role type "author", description "committee", organization with `subdivision type="technical-committee"` whose name is the drafting organization. Fixture: JIS X 0208 → "一般財団法人　日本規格協会". JWES pages name no drafting body (JWES_NAMES).
- metanorma-jis front.rb:15–27: `committee_contributors` is disabled; publisher, "investigative-organization" and "investigative-committee" become `authorizer` contributors with descriptions; `:subdivision:` and `:subdivision-abbr:` may be set on the default publisher. cleanup.rb:75–82 inserts the localized chairperson name before a person's affiliation for the "investigative committee" role.
- Samples: `:investigative-organization-name-ja: 日本産業標準調査会`, `-en: Japanese Industrial Standards Committee`; `:investigative-committee-name: 日本産業標準調査会 標準第一部会`; `:investigative-committee-representative-name: 酒井 信介`, `-representative-role: 部会長`.
- Missing: a division/expert-committee kind, the parent chain to JISC, meeting ordinal or term, the drafting organization as an organization (it is labelled a technical committee), and the deliberation report (調査審議報告書) as the function record.

## 8. Proposal for the relaton org-unit record
- kind: `jis:council` (調査会 → deliberative council), `jis:plenary` (総会), `jis:division` (部会), `jis:expert-committee` (専門委員会), `jis:drafting-committee` (原案作成委員会, time-bound), `jis:sdo` (原案作成団体), `jis:accredited-sdo` (認定産業標準作成機関).
- identifiers: no SDO scheme exists; record the name in ja and en and, for the drafting body, its legal name string as printed. Any register id would be ours (noted as minted).
- names: ja (Jpan) primary; en where the SDO publishes one (our samples carry "Japanese Industrial Standards Committee" in English).
- status: for councils and divisions only active/inactive by evidence of meetings; for an accredited SDO the accreditation interval (from 認定 to non-renewal, closure or 取消し) as a dated assignment.
- parent: METI → JISC → division; expert-committee parent recorded only where a METI document states it.
- members: persons with role member, temporary-member, expert-member, chair (会長), division-chair (部会長), each tied to the 委員名簿 document that evidences them.
- functions on documents: deliberated-by (調査審議, with the 調査審議報告書 as source), drafted-by (原案作成団体 / 原案作成委員会), established-by (主務大臣, public notice under Art. 19).
- source feed: METI 審議会資料 page and the per-meeting PDFs; JISC site when it returns.

## 9. Open questions
- Is a 専門委員会 a 部会, a child of a 部会, or a body directly under the JISC? Not established.
- Does the JISC site publish a roster of all divisions and expert committees with chairs and terms? Not established (site offline on 2026-12-05).
- Where is the list of 認定産業標準作成機関 with accreditation dates published? Not established.
- Which organization runs 国内委員会 for ISO/IEC TCs, and is that a JISC unit? Not established.
- Should "原案作成団体" be an organization (SDO) rather than a subdivision of type technical committee, as relaton writes it today? The Act treats it as an organization; our model does not.
