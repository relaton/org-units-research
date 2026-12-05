# CalConnect — organizational units

Evidence rule: every fact carries its source (a path or a URL) and the date it was checked. Where a
fact could not be established, write "not established" — never infer an identifier, a state or a date.

## 1. Sources consulted
- Structure: https://www.calconnect.org/about/structure/ (checked 2026-12-05).
- Technical Committees and Provisional Committees (page dated "Last Updated October 2020"):
  https://www.calconnect.org/about/technical-committees/ (checked 2026-12-05).
- Closed technical committees (page dated "As of October 2015") and Liaisons and Relationships (page
  dated "As of June 2021"): https://www.calconnect.org/about/technical-committees/closed-tcs/ and
  https://www.calconnect.org/about/liaisons-and-relationships/ (checked 2026-12-05).
- TCC charter: https://www.calconnect.org/about/technical-committees/tcc/ and TC VCARD charter:
  https://www.calconnect.org/about/technical-committees/tc-vcard/ (checked 2026-12-05).
- Local documents (read 2026-12-05): /Users/mulgogi/src/calconnect/VCARD/tc-vcard-charter.txt,
  /Users/mulgogi/src/calconnect/SEC/pc-sec-charter.txt, /Users/mulgogi/src/calconnect/VCARD/pc-qr-charter.txt,
  /Users/mulgogi/src/calconnect/liaisons/liaison-management.adoc, /Users/mulgogi/src/calconnect/Board/.
- Local code: /Users/mulgogi/src/mn/metanorma-cc/lib/isodoc/cc/metadata.rb (read 2026-12-05).

## 2. Kinds of units
| The SDO's own term | Shared concept | Standing or time-bound | Parent kinds allowed | Notes |
|---|---|---|---|---|
| Board of Directors | board | standing | none | maximum seven elected members |
| Executive Director | executive | standing | none | manages day-to-day affairs |
| Technical Coordination Committee (TCC), formerly TC-CHAIRS | coordination-committee | standing | none | TC chairs; approves publication after Last Call |
| Technical Committee (TC-XXX) | technical-committee | time-bound by charter | none (siblings) | disbands when scope is completed |
| Provisional Committee (PC-XXX) | exploratory-group | short-lived | none | reports out at the next Conference |
| Ad-hoc committee | ad-hoc-group | time-bound | none | e.g. "iCal4J development" |
| Working group | working-group | time-bound | technical-committee | a TC "establishes working groups" when needed |
| Liaison relationship | liaison | standing | none | formal liaison, informal partnership, or reciprocal membership |

The four TCs named in the brief are all current: TC VCARD, TC CALENDAR, TC DATETIME and TC-CALSPAM
(checked 2026-12-05).

## 3. Hierarchy and identification
The published hierarchy is two-level: Board → TCC → Technical Committees, with no unit above the Board
and no TC-within-TC nesting (structure page, checked 2026-12-05). Working groups exist only inside a
TC and are not registered individually. Identifiers are the TC acronym with a hyphenated prefix:
TC-API, TC-AUTODISCOVERY, TC-CALENDAR, TC-CALSPAM, TC-CLIENT, TC-DATETIME, TC-DEVGUIDE,
TC-LOCALIZATION, TC-PUBLISH, TC-PUSH, TC-SHARING, TC-TESTER, TC-UNITS, TC-VCARD, and TCC for the
coordination committee (checked 2026-12-05). Closed TCs keep the same form: TC-CALDAV, TC-DSI,
TC-EVENTPUB, plus CALSCALE Ad Hoc (checked 2026-12-05). The register is the web page, not a data
feed: no machine-readable register, no numeric identifiers, and no URI scheme beyond the page path
pattern `/about/technical-committees/tc-<acronym>/` (checked 2026-12-05). Page dates are stale (2020
for the TC list, 2015 for the closed list), so currency of the register: not established.

## 4. Lifecycle
No state vocabulary is published. States must be read off the pages: an active TC is listed on the TC
page with a charter, a closed TC appears on the Closed Technical Committees page (checked 2026-12-05).
A TC "will disband when its scope of work is completed", and closed TCs were "closed and disbanded
either because they completed their charter and scope of work, or because their work was subsumed
into another committee or process" (checked 2026-12-05). Some end dates appear in prose: "TC-CALDAV
was closed in 2017 and its remaining work program … transferred to TC-CALENDAR", "TC-EVENTPUB was
closed in 2017" (checked 2026-12-05), so a successor relation exists in prose but not as a field.
Approval of a new TC is decided by the TCC after reviewing the proposed scope, charter and schedule
(structure page, checked 2026-12-05). Charters carry begin and end dates locally: TC VCARD "Begin:
2016 October. End: Undetermined." (tc-vcard-charter.txt, read 2026-12-05). Dissolved units remain listed.

## 5. Functions a unit has for a document
- The TC drafts the document and owns its work programme; TCs "produce CalConnect Work Products:
  Reports, Recommendations, specifications, code artifacts" (TC page, checked 2026-12-05).
- The TCC gives "final approval for publication of Technical Committee documents which have passed
  Last Call status" (structure and TCC pages, checked 2026-12-05) — an approving function distinct
  from drafting.
- The Board, or its representative, guides the TCC; the Director of External Relations coordinates
  liaisons (liaisons page, checked 2026-12-05).
- TC PUBLISH maintains "CalConnect document requirements and publication processes", i.e. a
  publication/secretariat function (TC page, checked 2026-12-05).
- TC DATETIME is "the home for all date and time related work undertaken … between CalConnect and
  external liaison organizations", i.e. the liaison-facing unit for ISO 8601 (checked 2026-12-05).

## 6. Membership and posts
Membership is organizational ("CalConnect is a non-profit partnership between vendors and users");
any member may join any TC by contacting the TC chair, and an outside expert may be invited with TCC
approval (structure page, checked 2026-12-05). Posts: TC Chair and Co-Chair (the TCC list admits only
"a Chair or Co-Chair of a Consortium Technical Committee"), TCC Chair appointed by the Board, Board
officers, Executive Director and Director of External Relations; named holder today: TCC Chair Ken
Murchison, FastMail (TCC page, checked 2026-12-05). Rosters with validity: not established.

## 7. What we hold today
- CalConnect sources declare the unit as a document attribute: `:technical-committee: VCARD`,
  `PUBLISH`, `CALENDAR`, `FREEBUSY` — the acronym without the `TC-` prefix — as seen in
  /Users/mulgogi/src/calconnect/cc-name-models/sources/cc-xxxxx.adoc:11,
  /Users/mulgogi/src/calconnect/cc-patent-policy/sources/cc-10003.adoc:12 and
  /Users/mulgogi/src/calconnect/cc-vpoll/sources/cc-51006.adoc:12 (read 2026-12-05).
- The renderer reads it back from a contributor: /Users/mulgogi/src/mn/metanorma-cc/lib/isodoc/cc/metadata.rb:26-30
  selects `//bibdata/contributor[role/@type = 'author'][role/description = 'committee']/organization/subdivision[@type = 'Technical committee']/name`.
- IETF bodies in CalConnect drafts use a different attribute, `:workgroup: Calendaring Extensions`
  (/Users/mulgogi/src/calconnect/cc-vobject-i18n/sources/cc-56010.adoc:11, read 2026-12-05).
- ISO adoptions inside the corpus carry both, e.g. `:technical-committee: Processes, data elements
  and documents in commerce, industry and administration` and `:workgroup: Date and time`
  (/Users/mulgogi/src/calconnect/iso-8601-1-amd1/sources/iso-8601-1-amd.adoc:27-30).
- Missing: the `TC-` prefix and any identifier, the TCC approving function, PC and ad-hoc kinds,
  liaison records, chairs, charter dates, and the closed-TC register.

## 8. Proposal for the relaton org-unit record
- kind: `technical-committee` (TC-*), `exploratory-group` (PC-*), `ad-hoc-group`,
  `coordination-committee` (TCC), `board`, `working-group` (inside a TC), `liaison`.
- identifiers: scheme `calconnect`, notation the published acronym in its own casing (`TC-VCARD`,
  `PC-SEC`, `TCC`); URI `https://www.calconnect.org/about/technical-committees/tc-vcard/`.
- names: one English name per TC, e.g. "CalConnect VCARD Technical Committee", plus the scope line.
- status assignments: `active` or `closed`, validity from the charter begin date to the published
  closing year where it exists (TC-CALDAV 2017, TC-EVENTPUB 2017); otherwise "not established".
- parent: TCC for every TC (coordination parent), Board for the TCC.
- secretariat: not established as a named unit; the Executive Director holds the operational function.
- members and roles: organizations as members; posts chair, co-chair, tcc-chair, board-member,
  executive-director, director-external-relations.
- liaison types: "formal liaison", "informal partnership", "reciprocal membership agreement" (the
  three forms the liaisons page names); ISO liaisons carry a category, e.g. "Category A Liaison" to
  ISO/TC 46, ISO/TC 154, ISO/TC 211, ISO/IEC JTC 1/SC 27 (checked 2026-12-05).
- lifecycle events: chartering (TCC approval), rename (TC-CHAIRS → TCC), closure with successor
  (TC-CALDAV → TC-CALENDAR).
- source feed: the four HTML pages above, scraped; no API exists.

## 9. Open questions
- Is there an authoritative current TC register? Both published TC pages carry 2015–2020 dates.
- Do PC records persist after reporting out? Only PC-SEC and PC-QR charters exist locally; no
  published PC register was found (checked 2026-12-05).
- Who records TC closures, and is there a decision log? Not established.
- Should the corpus's `TC FREEBUSY`-style acronyms be normalized to the `TC-` form?
- Which body is the secretariat for CalConnect's ISO liaisons — the Board or TC DATETIME?
