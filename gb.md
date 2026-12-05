# GB (SAC) — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- 《全国专业标准化技术委员会管理办法》 (Measures for the administration of national professional standardization technical committees), text published by the Ministry of Justice, https://www.moj.gov.cn/pub/sfbgw/flfggz/flfggzbmgz/201711/t20171129_146068.html, checked 2026-12-05. Article 56: in force since 2018-01-01. The SAC copy at https://www.sac.gov.cn/zwgk/gzjg/techjg/202401/20240115_4971.html resolved to the SAC home page when fetched on 2026-12-05; whether a revision newer than the 2017 text exists is not established.
- 《中华人民共和国标准化法》 (Standardization Law, 2017 revision), Articles 10, 16, 18, text at the Ministry of Commerce law database, https://policy.mofcom.gov.cn/claw/clawContent.shtml?id=64075, checked 2026-12-05.
- 全国标准信息公共服务平台 › 技术委员会 (National Public Service Platform for Standards Information, technical committees), https://std.samr.gov.cn/org, checked 2026-12-05. The directory query is the JavaScript application https://std.samr.gov.cn/org/orgTcQuery; the fields of one TC record are not established from the static HTML.
- 全国团体标准信息平台 (National Platform for Group Standards Information), https://www.ttbz.org.cn/, blocked by a web filter on 2026-12-05; the 《团体标准管理规定》 (国标委联〔2019〕1号) page at https://www.mct.gov.cn/whzx/zxgz/whbshzzglgz/zcfg_8018/201801/t20180110_830865.htm was located by search only (not fetched).
- Local code: /Users/mulgogi/src/relaton/relaton/lib/relaton/gb/committee.rb, ext.rb, scraper.rb, gb_scraper.rb, t_scraper.rb; /Users/mulgogi/src/mn/metanorma-gb/lib/metanorma/gb/front.rb, cleanup.rb; /Users/mulgogi/src/mn/metanorma-gb/spec/asciidoctor/examples/*.xml; /Users/mulgogi/src/mn/cimas-wd/gb-agencies/lib/gb_agencies/gb_agencies.rb; /Users/mulgogi/src/mn/mn-samples-gb/sources/rice.gb.social.zh.adoc.

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| 全国专业标准化技术委员会 (national professional standardization technical committee), "技术委员会", code SAC/TC ××× | technical committee | standing, term of 5 years (Art. 34) | SAC (国家标准委) itself | "非法人技术组织" (non-legal-person technical organization) that drafts and technically reviews national standards (Art. 2) |
| 分技术委员会 (sub-technical committee), code SAC/TC ×××/SC ×× | subcommittee | standing, term by reference to Art. 34 | technical committee | set up inside the TC's field (Art. 22, 30) |
| 标准化工作组 (standardization working group), code SAC/SWG ××× | working group | time-bound: evaluated after 3 years (Art. 32) | SAC directly; "不设分工作组" (no sub-working-groups) | for new technologies not yet ready for a TC/SC |
| 秘书处 (secretariat) hosted by a 秘书处承担单位 (secretariat-holding unit) | secretariat | follows its TC/SC | technical committee, subcommittee | one or two units may jointly hold it (Art. 12) |
| 筹建单位 (founding unit), 业务指导单位 (business-guiding unit) | oversight / competent authority | follows its TC/SC | — | ministries, industry associations or provincial standardization departments (Art. 4, 26) |
| 专家组 (expert group) | ad hoc drafting group | time-bound | — | substitutes where no TC exists (Law Art. 16) |
| 行业标准发布部门 (industry-standard issuing department; the sector prefix owner) | standards body / ministry | standing | — | the gb-agencies SECTOR table, e.g. JT 交通 (Traffic) → 交通部 |
| 社会团体 (social organization: 学会、协会、商会、联合会、产业技术联盟) issuing 团体标准 | association / group-standards body | standing | — | Law Art. 18; registered on the 全国团体标准信息平台 |
| 地方标准发布部门 (local-standard issuing authority) | provincial standards body | standing | — | gb-agencies LOCAL table, e.g. 11 → 北京市 (Beijing) |

## 3. Hierarchy and identification
- Depth: SAC → TC → SC; a TC may hold several SCs (Art. 22); SWGs hang directly under SAC and have no children (Art. 32). Working groups below a TC are not a kind in the Measures; our flavour uses the word "working group" loosely — not established as a registered unit.
- Identifier scheme (Art. 33): "技术委员会、分技术委员会、标准化工作组由国家标准委统一顺序编号，分别为 SAC/TC×××、SAC/TC×××/SC××、SAC/SWG×××" (sequential numbers assigned by SAC). Real examples from the register pages: TC1（电压电流等级和频率）, TC4（信息与文献）, TC21（统计方法应用）, TC62（语言与术语）, TC260（网络安全）, TC609（数据）; an SC is cited as "TC28/SC25", "TC49/SC 4", "TC38/SC3" in notices.
- Canonical URI: no per-TC public URI is established; the register is the query application std.samr.gov.cn/org/orgTcQuery (records reached by search, not by a stable URL).
- Register completeness: the platform states "共计1365家技术委员会 64455名委员" (1365 committees, 64455 members) on 2026-12-05. Publication of changes is through 技术委员会公告 (SAC announcements, e.g. 2026年第31号) and 公示 (public notices) on the same page.

## 4. Lifecycle
- Formation (Art. 25–29): 提出申请 → 公示 (30 days; the notice publishes name, field, 对口国际组织 (mirrored international body), 筹建单位, 业务指导单位, 秘书处承担单位) → 筹建 (founding unit submits a plan within 6 months) → 公告成立 (SAC announces establishment). The platform shows the same states as notices: "拟成立的全国工具酶标准化技术委员会" (proposed establishment).
- Term (Art. 34): "每届任期5年" (5-year term), then 换届 (reappointment) with a fresh public call for members; the platform lists notices such as "TC75 关于全国热处理标准化技术委员会换届及征集委员".
- Change (Art. 36–37): 调整 of scope, name or secretariat holder; 注销 (cancellation of the number) when demand is small or the work can be merged into another TC.
- Enforcement (Art. 47–48): 限期整改 (rectification), then 调整秘书处承担单位 or 重新组建 (re-constitution, activities stop meanwhile) or 撤销 (revocation); "被撤销的技术委员会的工作并入国家标准委指定的技术委员会" (the work of a revoked TC is merged into a TC designated by SAC). SWGs are 撤销 if still unqualified after 3 years (Art. 32). The seal must be returned on 撤销、注销、变更名称 (Art. 43).
- Decider: SAC (国家标准委), which "协调和决定技术委员会的组建、换届、调整、撤销、注销等事项" (Art. 3).
- Dates: announcements carry dates; whether a TC record shows its validity interval or dissolution date is not established (JS-only register). Whether cancelled TCs stay in the directory is not established.

## 5. Functions a unit has for a document
- 归口 (being the committee "in charge" of a national standard) — the TC's duties are "国家标准的起草、 征求意见、技术审查、复审" and "承担归口国家标准的解释工作" (Art. 6). Standards print the 归口单位 and 起草单位 on the cover; our flavour's roles are proposer, authority, issuer, publisher, author-committee.
- Industry standards: the 行业主管部门 (sector department) is the issuing authority; group standards are issued by the 社会团体; local standards by the provincial authority (gb-agencies standard_agency).
- 归口 and 起草 are the two printed functions; a per-document reviewer or approver role name is not established from the Measures.

## 6. Membership and posts
- Members are 委员 (committee members) representing 生产者、经营者、使用者、消费者、公共利益方; no side may exceed half; a TC has at least 25, an SC at least 15 (Art. 7, 8, 22).
- Posts: 主任委员 1 (chair), 副主任委员 ≤5 (vice-chairs, ≤3 for an SC), 秘书长 1 (secretary-general), 副秘书长 ≤5 (deputies, ≤3 for an SC); 顾问 ≤5 (advisors, no vote), 观察员 (observers, no vote), 联络员 (liaison officers between related TCs, Art. 16–18).
- Term of office follows the 5-year term; 委员调整 at most once a year and ≤1/5 of members (Art. 35). The platform publishes 委员名单 (member lists) with each 换届 notice; validity intervals per member are not established.

## 7. What we hold today
- relaton-gb: `Relaton::Gb::Committee` with `@type` in %w[technical provisional drafting] and a string content; `ext/gbcommittee`. The scrapers have `get_committee` commented out (scraper.rb:168, t_scraper.rb:66, gb_scraper.rb:54), so no TC data is fetched.
- metanorma-gb: attributes `technical-committee`, `technical-committee-type`, `technical-committee_N`, `technical-committee-type_N` → `ext/gbcommittee[@type]` (front.rb:51–62); `author-committee`, `authority`, `proposer`, `issuer` → contributors with those role types (front.rb:164–175); cleanup adds a contributor `role type='technical-committee'` with the name (cleanup.rb:89–95).
- Fixture values: `<gbcommittee type="technical">中国纤维检验局</gbcommittee>` (GB_T_20223_2006.xml), `国家发改委` (JB_T_13368_2018.xml), `广州环境保护产业协会` (T_GZAEPI_001_2018.xml); `technical-committee-number: 34`, `technical-committee-type: provisional` (mn-samples-gb rice.gb.social.zh.adoc). A spec uses `type='Governance'>Technical` (gb_spec.rb:416) — the type is free text.
- gb-agencies: SECTOR (65 prefixes, zh/en industry name + admin), NATIONAL, LOCAL tables (no TC data).
- Missing: the SAC/TC number as an identifier, parent SC/WG chain, secretariat holder, member posts, statuses (筹建/成立/注销/撤销), and the mirrored ISO/IEC body.

## 8. Proposal for the relaton org-unit record
- kind: `sac:tc` → technical-committee; `sac:sc` → subcommittee; `sac:swg` → working-group (time-bound); `sac:sector-department` → standards body; `sac:association` → association; `sac:expert-group` → ad hoc.
- identifiers: scheme `sac-reference`, notation `SAC/TC 28`, `SAC/TC 28/SC 25`, `SAC/SWG 1` (the SWG number is an example of form only — a real SWG number was not established); scheme `gb-prefix` for the sector prefix (`JT`), scheme `gb-local-code` (`11`).
- names: zh (Hans) and en; the register is zh-only, so en is an assignment with its own source.
- status assignments: proposed (公示/筹建), active (公告成立), reconstituted (重新组建, suspended), revoked (撤销, with successor = the designated TC), cancelled (注销); each with the announcement number and date as source.
- parent: SAC for TC and SWG, TC for SC; secretariat: the 秘书处承担单位 as an organization, two allowed.
- members: 委员 with posts chair, vice-chair, secretary-general, deputy secretary-general, advisor, observer, liaison; organizations behind members (单位) with the ≤3-per-unit rule.
- lifecycle events: formation, term-renewal (换届), scope/name/secretariat change, cancellation, revocation.
- source feed: SAC announcements and 公示 on std.samr.gov.cn/org, parsed per notice.

## 9. Open questions
- Does the register (orgTcQuery) expose a per-TC record with a stable URL, founding date, term dates, secretariat holder and mirrored ISO/IEC body, and is any export offered? Not established.
- Are cancelled or revoked TCs removed from the directory or kept with a status? Not established.
- Which 2017 Measures revision is current after the 2024 SAC page? Not established.
- Is "provisional" in our `gbcommittee/@type` a 筹建 (proposed) TC or a 团体标准 drafting body? The fixture "Food products" suggests a placeholder; the real semantics are not established.
- Where do 工作组 under a TC (as distinct from SAC/SWG) appear in an official register? Not established.
