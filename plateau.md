# PLATEAU (MLIT) — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- MLIT, PLATEAU Documents (仕様書 online manual), https://www.mlit.go.jp/plateaudocument/, fetched 2026-12-05: cover reads "3D都市モデル導入のためのガイドブック — 3D都市モデル標準製品仕様書 / Handbook of 3D City Models — Standard Data Product Specification for 3D City Model; PLATEAU 1; 第5.1版; 令和8年3月19日; 国土交通省　都市局".
- MLIT, PLATEAUコンソーシアム, https://www.mlit.go.jp/plateau/consortium/, fetched 2026-12-05.
- MLIT, スマートシティ官民連携プラットフォーム 活動記録, https://www.mlit.go.jp/scpf/archives/index.html, fetched 2026-12-05 (lists the 検討分科会 and its session documents).
- 第1回「3D都市モデルの整備・活用促進に関する検討分科会」議事概要, https://www.mlit.go.jp/plateau/file/consortium/3d_meeting1_records.pdf, fetched 2026-12-05.
- MLIT, PLATEAU top page https://www.mlit.go.jp/plateau/ and /plateau/about/ (HTTP 200; text not read).
- Local code: /Users/mulgogi/src/relaton/relaton/lib/relaton/plateau/parser.rb, data_fetcher.rb, handbook_parser.rb, ext.rb, doctype.rb; /Users/mulgogi/src/relaton/relaton-plateau/lib/relaton/plateau/bibitem.rb; /Users/mulgogi/src/mn/metanorma-plateau/lib/metanorma/plateau/converter.rb; /Users/mulgogi/src/mn/mn-samples-plateau/sources/001-v5/document.adoc.

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| 国土交通省 (Ministry of Land, Infrastructure, Transport and Tourism, MLIT) | ministry (the SDO) | standing | — | our parser's publisher "国土交通省" / "Japanese Ministry of Land, Infrastructure, Transport and Tourism", abbr. MLIT |
| 国土交通省 都市局 (City Bureau) | bureau (the issuing unit) | standing | ministry | printed on the specification cover as the issuer |
| Project PLATEAU / PLATEAU (the project and dataset series; "PLATEAU 1" on the cover) | programme | standing since launch; end date not established | 都市局 | the digital-twin policy programme |
| 3D都市モデルの整備・活用促進に関する検討分科会 (Study Subcommittee on the promotion of the development and use of 3D city models) | study subcommittee (deliberation) | standing; meets "四半期に一度" (quarterly) per the 1st meeting | スマートシティ官民連携プラットフォーム (Smart City Public-Private Partnership Platform, a government-wide platform) | 提案者 (proposer): 国土交通省都市局; 13 sessions from FY2021 to FY2025 listed |
| スマートシティ官民連携プラットフォーム itself | cross-ministerial platform (内閣府, 総務省, 経済産業省, 国土交通省, デジタル庁) | standing | Cabinet-level | hosts several 分科会 |
| PLATEAUコンソーシアム (PLATEAU Consortium) | consortium (industry–academia–government forum) | standing | 主催 (organizer) AIGID; 運営協力 (operational cooperation) 国土交通省都市局 | 事務局 (secretariat) by AIGID since FY2023 |
| 定例会議 (regular meeting of the consortium) | plenary | standing | consortium | "令和8年度PLATEAUコンソーシアム 第1回定例会議" |
| アドバイザリーボード / 自治体アドバイザリーボード (advisory board / municipal advisory board) | advisory board | standing | consortium | "第1回自治体アドバイザリーボード" (FY2026) |
| 一般社団法人社会基盤情報流通推進協議会 (AIGID) | secretariat organization | standing | — | "2023年度より…事務局を担っています" |
| 公共ユーザー / 民間ユーザー / ソリューション (member categories of the consortium: public users, private users, solution providers) | member category | — | consortium | municipalities, 国土交通省都市局 and 国土地理院 are listed as 公共ユーザー |
| 整備主体 (data-producing local governments; extension-specification authors using the 拡張製品仕様書テンプレート) | producing organization | standing | — | municipalities; count "329都市" at end of FY2025 from a search extract, not confirmed |
| （協力）内閣府 地方創生推進事務局 (cooperating body on the specification) | cooperating body | by edition | Cabinet Office | our sample's `:sponsor:` |

## 3. Hierarchy and identification
- Chain for the specifications: 国土交通省 → 都市局 → Project PLATEAU → 仕様書 (document) with 内閣府 地方創生推進事務局 as cooperating body; the consortium sits beside the project with AIGID as organizer and the 都市局 as operational cooperator; the 検討分科会 sits under the スマートシティ官民連携プラットフォーム, proposed by the 都市局.
- Identifier scheme: none for units. Units are named in Japanese only; the English name is published for the ministry (our parser) and for the document, not for the bureaus or committees.
- Document identification: "PLATEAU 1" (document number 1), edition "第5.1版", date "令和8年3月19日" (2026-03-19); our model records `docnumber` 1, edition 5.1, volume label 本編 / 本編＋付録.
- Canonical URI: none for units. Document URIs are the plateaudocument paths (https://www.mlit.go.jp/plateaudocument01-01/defaultPage/top.html for the handbook).
- Register: none. The committee's existence is evidenced by its 議事資料 and 議事概要 only.

## 4. Lifecycle
- Document lifecycle is versioned ("改訂履歴", revision history; 第5.1版 dated 令和8年3月19日).
- Committee: the 検討分科会 was set up at its 1st meeting (令和3年3月24日, 2021-03-24); sessions are numbered (第1回 … 第13回) with 議事資料 and 議事概要 per session; a report (報告書) was issued in FY2020 and the FY2023–FY2025 activity is listed under the platform's 分科会 table.
- A status vocabulary (active, dormant, dissolved) for the subcommittee, the consortium or the advisory board is not published — not established.
- Secretariat change: the consortium secretariat moved to AIGID "2023年度より" (since FY2023) — a dated organizational event.
- Decision authority for changes to the specifications: 国土交通省 都市局; the route by which the 分科会 advises is through its 議事概要 (summary of proceedings) — a formal decision record is not established.

## 5. Functions a unit has for a document
- Issuer/publisher: 国土交通省 都市局 (cover; our sample `:publisher: 国土交通省　都市局`; relaton writes the ministry as publisher).
- Cooperating sponsor: （協力）内閣府 地方創生推進事務局 (`:sponsor:` in the sample).
- Deliberation: the 検討分科会 "3D都市モデルの整備・活用促進に関する問題意識、今後の分科会での検討論点・ 開催スケジュールが合意" (1st-meeting summary) — it discusses issues and agendas, not the text of the specification; a document-level review function is not established.
- Operation: at the 1st meeting the 都市局 and アクセンチュア explained purpose and plan — "運営計画" support by a contractor; the current operating body is not established.
- Maintenance: 3D都市モデル標準作業手順書, 拡張製品仕様書テンプレート, i-UR符号化仕様, CityGML符号化仕様 are companion documents published by the same bureau.

## 6. Membership and posts
- 検討分科会: 座長 (chair) — 青山学院大学教授 古橋座長 (Prof. Furuhashi, Aoyama Gakuin University) at the 1st meeting; participants "各参画団体から…約240人" (about 240 from participating organizations); a member roster is not established.
- コンソーシアム: 学識経験者 (academic experts), 地方公共団体 (local governments), 企業 (companies), 地域団体 (community bodies); member lists by category on the page; 規約・規程 (rules) as PDF.
- Advisory board: "自治体アドバイザリーボード" (municipal advisory board); its members are not established.
- Posts and validity: not published as data.

## 7. What we hold today
- relaton plateau parser.rb:74–86: publisher contributor with name in ja and en and abbreviation MLIT — no subdivision for 都市局, no sponsor, no committee.
- relaton plateau handbook_parser.rb: edition label ("第3.0版" form), volume label (本編 / 本編＋付録), docnumber; technical_report_parser.rb for technical reports; data_fetcher.rb reads the MLIT JSON (handbooks, technical-reports). ext.rb: doctype (handbook, technical-report, annex), stagename, filesize.
- relaton-plateau bibitem.rb:43 writes `editorialgroup` inside `ext` if present (no parser fills it).
- metanorma-plateau converter.rb:17–26: publisher default; the sample sets `:publisher: 国土交通省　都市局` and `:sponsor: （協力）内閣府　地方創生推進事務局`.
- Missing: the bureau as a unit, the cooperating body as a function, the 検討分科会 and the consortium as units with sessions and reports.

## 8. Proposal for the relaton org-unit record
- kind: `mlit:ministry`, `mlit:bureau` (都市局), `mlit:programme` (Project PLATEAU), `mlit:study-subcommittee` (検討分科会, under the cross-ministerial platform), `mlit:platform` (スマートシティ官民連携プラットフォーム), `mlit:consortium` (PLATEAUコンソーシアム), `mlit:advisory-board` (アドバイザリーボード), `mlit:secretariat-org` (AIGID).
- identifiers: no SDO notation; scheme `mlit-unit-name` with the exact Japanese name and an English translation marked as ours; any register id is ours.
- names: ja (Jpan) primary; en translation supplied by us except where MLIT publishes one.
- status: active by evidence of a session in the current fiscal year; sessions as dated events (第n回, date, 議事概要 URL); the FY2023 secretariat move as an event.
- parent: 都市局 → 国土交通省; 検討分科会 → platform (proposer: 都市局); consortium → AIGID (organizer), 都市局 as cooperating body; advisory board → consortium.
- members: organizations by category (公共ユーザー, 民間ユーザー, ソリューション); persons as chair (座長) where published; academic experts as a category.
- functions on documents: published-by (都市局), cooperated-by (内閣府 地方創生推進事務局), deliberated-by (検討分科会, with the 議事概要 as source), secretariat-of (AIGID for the consortium).
- source feed: MLIT PLATEAU pages (documents, consortium, SCPF archives) parsed per session and per edition.

## 9. Open questions
- Is there an official member roster of the 検討分科会 and of the 自治体アドバイザリーボード? Not established.
- Does the 検討分科会 formally review and approve the specification editions, or only discuss policy? Not established.
- What is the current operating contractor of the 検討分科会 (アクセンチュア in 2021)? Not established.
- Is the 英語名 of 都市局 published by MLIT ("City Bureau" / "City Planning Bureau")? Not established.
- Which body owns the i-UR and CityGML encoding specifications — the bureau or a delegated organization? Not established.
