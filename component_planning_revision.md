# DSM — Component Planning Revision
**Version:** v0.7 (2026-12-29; archived audit scope added)
**Status:** Component pilot PASSED and designer approved; this is historical planning/audit evidence, not an active gate. See [current Design Spec §7](dsm_design_spec.md#7-pre-build-decision-queue-and-coding-handoff) and [latest runtime evidence](component_traceability_audit.md#runtime-cancellation-regression--2026-12-28-v010). Earlier blocking/pending checkpoints below are retained for traceability.
**Evidence:** [Component Traceability Audit](component_traceability_audit.md), original Figma Page 2 `232:2`, Page 3 `239:2`, candidate Mid-fi Page 5 `359:2240`.
**Review specimens:** [Page 3 · 17 Component Planning Revision](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=388-1354). These are editable planning previews, not production masters, screens or prototype connections. Existing approved Home instances remain intact.

## 1. Coverage decisions
The 22 initially planned families remain the inventory; they are not 22 newly approved masters. Preserve accepted Home pilot components and their exact overrides. Match existing native assets by semantic role, never merely by visual similarity. Create only missing composition candidates after approval.

| Original family | Disposition |
|---|---|
| Button | Reconcile native action/destructive roles; no extra white container on cancellation. |
| IconButton | Reconcile source actions and clipping; no invented plus. |
| SectionHeader | Retain approved Home pilot; same role only. |
| TopBar | Retain native-first candidate; reconcile header alignment and title roles. |
| TabBar | Reuse; selected vs hover vs press distinct; all three tabs support appropriate same-role interaction. |
| ListRow | Static value pair vs navigable action distinguished; optional subtitle/logo only when source needs them; no default chevron for static. |
| SelectableItem | Preserve scan selection, source labels, checked and unchecked states. |
| ChoiceRow | Preserve actual choice behavior and current value. |
| TransactionRow | Retain approved Home row, amount/date styles; never invent date for current subscription list. |
| SearchField | Match source search input and scope. |
| TextField | Editable fields, placeholder and keyboard state preserved. |
| AmountField | Editable amount and currency, source state preserved. |
| SubscriptionTile | Existing category tile role; same-height tiles, one-line service name as approved; grid is layout, not new master. |
| SubscriptionIdentity | Service logo/name/type header only; not the detail information card. |
| MetricCard | Retain approved Home pilot; use where a metric really exists. |
| UpcomingCard | Retain approved Home pilot; preserve empty vs populated. |
| SpendingChart | Match actual source chart data/state; no invented values. |
| CategoryBarRow | Reuse for source report breakdown only. |
| EmptyState | Preserve true emptiness; no invented records. |
| Sheet | Preserve source overlay content and dismissal; no new jump. |
| ScanProgress | Preserve source progress and transitions. |
| SystemReminder | Preserve source system notification content; reconcile copy divergence with designer. |

### A1. New composition candidate: SubscriptionDetailsGroup
19 of 22 source screens with a frame named 订阅信息 are detail/provider information contexts. The other 2 are editable manual forms, and 1 is a history context; they must not be collapsed into the same static component.
- Properties: `State = Active | Cancelled`; `Status label`, `Amount`, `Renewal date or status`, `Payment source`, `Reminder value` as text; `ShowReminder` Boolean; source row visibility is authoritative. Provider is a context (no reminder and only the source rows), not a separate provider-name variant.
- Composition: status/amount header, native/semantically static ListRow value pairs. No chevrons, hover, or click on these read-only rows. Cancellation action sits outside card. No trailing or orphan separators; separators only between visible rows. Do not turn a sheet into a screen.
- Reference 402 canvas: left/right 20, group width 362, internal padding 16, inner width 330, radius 16, status-to-amount gap 4, amount-to-separator gap 8, rows min 44, 1pt separator only between rows; horizontal row text/values use flexible sizing and no clipping. Values can reflow if needed without overlap. Candidate, not approved system tokens.
- Source examples: active/cancelled Tencent, NetEase, iCloud, manual subscriptions, provider screens. See audit pair list and Figma specimens 388:1361, 388:1379, 388:1397.

### A2. New composition candidate: GroupedListCard
Reusable surface for Home add-subscription and current-subscription group, and matching Data/account form surfaces.
- Properties: optional title (text + show), description (text + show), count (text + show, preserve source binding), flexible row slot, empty content only when source is empty. Card owns padding/dividers; child rows own row semantics. Action, read-only, input and selection child roles remain distinct. No extra wrapper around standalone destructive action.
- Home add: title + description + two original action rows. Home current: header/count, existing service name and amount (no fabricated dates), empty state where applicable. Data: use only where actual source surface matches. Editable manual form uses source TextField/AmountField/ChoiceRow, never static DetailsGroup. Historical record uses existing ListRow with optional subtitle/amount/logo only if pilot verifies semantic fit; otherwise document exception. Category grid remains layout.
- Candidate surface tokens: width 362, padding/radius 16, row min 44, 1pt separator between visible rows only; source and accepted Home component values override if more specific.
- Figma specimens are static and simplify icons; real production rows must reuse corresponding source-approved icons/controls, not the specimen placeholders.

## 2. B — typography reconciliation proposal (approval required)
Resolve Page 3 22/28 Medium vs GitHub v0.3 Bold. Retain Page 3 Medium baseline for page heading, not a blanket weight change.

| Role | Size/line height (pt) | Weight |
|---|---:|---|
| Page heading | 22/28 | Medium |
| Navigation title | 17/22 | Medium |
| Section/card heading | 17/22 | Medium |
| Body and static row label | 17/22 | Regular |
| Category/secondary value and ordinary service row name | 15/20 | Regular |
| Status/date secondary | 13/18 | Regular |
| Detail amount | 20/25 | Medium |
| Approved Home primary metric | 34/41 | Bold |
| Approved Home TransactionRow amount | 13/22 | Semibold |
| Approved Home TransactionRow date | 13/18 | Regular |

Home TransactionRow name 15 Regular, amount 13 Semibold and date 13 Regular, tight 4-point title/amount gap as approved. Do not generalize to unrelated roles. Native controls follow their own native styles; SF Pro where available, Noto Sans SC for Chinese preview where appropriate. No global Bold or Regular replacement. Typography scale is a DSM proposal, not a claim these are all official Apple presets. Existing system light/dark approval retained. Update actual visual foundations only after acceptance.

## 3. C — source parity and scope
- Preserve original 75 Low-fi screens and their intent; no new page/second-page transition, no new product function. Source states with pagination/calendar are retained as existing states; 13 calendar states represent date/month data rather than 13 new component variants. Currency original three pages retained without new jumps.
- Separate desktop hover/pressed/selected; restore original actions only within corresponding Mid-fi when scope is approved; do not link back into Page 2. No new behavior by assumption. Audit exact triggers, destination, variables, conditional branches, and overlay dismissal; current interaction counts are not functional proof.
- Remove unwanted middle dots specifically from provider cancellation titles. Do not globally delete meaningful separators. Original source itself has mismatched Tencent copy on NetEase/iCloud guidance and confirm sheets (260:785, 260:834, 260:981, 260:1030). Proposal: parameterize by actual service name; do not change provider cancellation business logic. iCloud Apple-account source vs generic guidance unresolved; preserve existing flow pending any explicit scope change.
- Empty Home contradictory source counts were previously adjusted in Mid-fi; designer must confirm 0/¥0/0 as empty preview and original binding semantics. Notification source label/time changed in Mid-fi; restore source copy unless explicitly approved otherwise. No-new email state must not display existing results.
- Prior feedback: consistent Home header position, no painted scroll spacer, clear History section gap, matching font weight, clipped Library plus must be removed if not in source (or verified action if present), no outer white Cancel card. Verify actual source before fixing; inspect at reference and narrow widths, Light/Dark, empty and populated states.
- Production acceptance requires screenshots and exact interaction regression, not only overflow/counts. All affected screens checked by Agent first; Human sees only decision/delta list and representative samples.

## 4. Full source-screen planning coverage (75 rows)
This is a planned role allocation, not a claim that every individual node/behavior is fully mapped or implemented. Use the linked trace audit for per-screen actual instances, findings and interaction counts. Inspect exact source child roles before substitution. No new roles/screen states implicitly authorized.

| Source → target | Screen | Candidate reusable roles / source pattern |
|---|---|---|
| 232:4 → 359:2242 | 欢迎使用 | Page-local onboarding content, native/system assets, Button; no new page |
| 232:20 → 359:2258 | 连接 Apple 账户 | Page-local onboarding content, native/system assets, Button; no new page |
| 232:37 → 359:2277 | 首页 · 无订阅 | TopBar, TabBar, MetricCard, SpendingChart, UpcomingCard, SectionHeader, GroupedListCard, ListRow/TransactionRow (role-specific), EmptyState where applicable |
| 232:114 → 359:2343 | 首页 · 已有订阅 | TopBar, TabBar, MetricCard, SpendingChart, UpcomingCard, SectionHeader, GroupedListCard, ListRow/TransactionRow (role-specific), EmptyState where applicable |
| 232:221 → 359:2427 | 支出详情 · 完整记录 | TopBar, MetricCard, SpendingChart, SectionHeader, source-matched records or EmptyState |
| 232:257 → 359:2465 | 支出详情 · 无付款记录 | TopBar, MetricCard, SpendingChart, SectionHeader, source-matched records or EmptyState |
| 232:1738 → 359:2486 | 首页 · 手动新增后 | TopBar, TabBar, MetricCard, SpendingChart, UpcomingCard, SectionHeader, GroupedListCard, ListRow/TransactionRow (role-specific), EmptyState where applicable |
| 232:1845 → 359:2576 | 支出详情 · 仅有付款记录 | TopBar, MetricCard, SpendingChart, SectionHeader, source-matched records or EmptyState |
| 232:277 → 359:2624 | 订阅库 · 已有订阅 | TopBar, TabBar, SearchField, SubscriptionTile, category grid layout, ListRow, EmptyState where applicable |
| 232:317 → 359:2671 | 订阅库 · 空状态 | TopBar, TabBar, SearchField, SubscriptionTile, category grid layout, ListRow, EmptyState where applicable |
| 232:346 → 359:2701 | 历史订阅 · 空状态 | TopBar, ListRow (source status/amount), EmptyState where applicable |
| 232:365 → 359:2722 | 历史订阅 · 已取消记录 | TopBar, ListRow (source status/amount), EmptyState where applicable |
| 232:390 → 359:2749 | 邮箱识别 · 未连接 | TopBar, ListRow / SelectableItem according to source action, Button |
| 232:468 → 359:2783 | 邮箱登录 | TopBar, TextField, native keyboard as present, Button |
| 232:480 → 359:2797 | 邮箱访问授权 | TopBar, source permission content, Button/native permission UI |
| 232:495 → 359:2814 | 邮箱选择 · 已连接一个 | TopBar, ListRow / SelectableItem according to source action, Button |
| 232:573 → 359:2837 | 添加第二个邮箱 · 服务商 | TopBar, ListRow / SelectableItem according to source action, Button |
| 232:602 → 359:2868 | 邮箱选择 · 已连接两个 | TopBar, ListRow / SelectableItem according to source action, Button |
| 232:680 → 359:2898 | 正在识别 | ScanProgress, source navigation/control |
| 232:690 → 359:2910 | 确认识别结果 · 选中两项 | TopBar, SelectableItem, Button, source selection state |
| 232:713 → 359:2935 | 确认识别结果 · 未选中 | TopBar, SelectableItem, Button, source selection state |
| 232:735 → 359:2961 | 添加订阅 · 入口 | TopBar, ListRow/ChoiceRow, Button |
| 232:784 → 359:3012 | 添加订阅 · 初始表单 | TopBar, GroupedListCard surface where applicable, editable TextField/AmountField/ChoiceRow, Button |
| 232:819 → 359:3051 | 选择类别 | TopBar, ChoiceRow, Button if source |
| 232:829 → 359:3063 | 输入名称 | TopBar, TextField, native keyboard |
| 232:991 → 359:3107 | 输入金额 | TopBar, AmountField, native keyboard |
| 232:1031 → 359:3149 | 选择货币 | TopBar, ChoiceRow/ListRow, source pagination |
| 232:1078 → 359:3198 | 选择付款周期 | TopBar, ChoiceRow, Button if source |
| 232:1091 → 359:3213 | 选择下次续订日期 | TopBar, native calendar/DatePicker; month is state/data |
| 232:1151 → 359:3275 | 添加订阅 · 已完成表单 | TopBar, GroupedListCard surface where applicable, editable TextField/AmountField/ChoiceRow, Button |
| 232:1186 → 359:3314 | 使用 Siri 添加 · 概念 | Native/system concept, Button if present; no invented functionality |
| 232:1210 → 359:3340 | 订阅详情 · 腾讯视频 | TopBar, SubscriptionIdentity, SubscriptionDetailsGroup, Button if present, Sheet if source calls for it |
| 232:1248 → 359:3380 | 取消引导 · 第三方收费 | TopBar, source background/detail group where present, Sheet/overlay and Button; preserve source states |
| 232:1285 → 359:3419 | 取消后返回确认 | TopBar, source background/detail group where present, Sheet/overlay and Button; preserve source states |
| 232:1322 → 359:3458 | 订阅详情 · 已取消续订 | TopBar, SubscriptionIdentity, SubscriptionDetailsGroup, Button if present, Sheet if source calls for it |
| 232:1358 → 359:3496 | 订阅详情 · 手动新增 | TopBar, SubscriptionIdentity, SubscriptionDetailsGroup, Button if present, Sheet if source calls for it |
| 232:1396 → 359:3539 | 手动新增 · 已知取消入口 | TopBar, source background/detail group where present, Sheet/overlay and Button; preserve source states |
| 232:1435 → 359:3580 | 手动新增 · 未知取消入口 | TopBar, source background/detail group where present, Sheet/overlay and Button; preserve source states |
| 232:1473 → 359:3620 | 数据 | TopBar, TabBar, SectionHeader, GroupedListCard, ListRow |
| 232:1505 → 359:3657 | Apple 账户 | TopBar, GroupedListCard/ListRow, EmptyState/Button where applicable |
| 232:1526 → 359:3680 | 电子邮件账户 · 未连接 | TopBar, GroupedListCard/ListRow, EmptyState/Button where applicable |
| 232:1571 → 359:3707 | 电子邮件账户 · 已连接两个 | TopBar, GroupedListCard/ListRow, EmptyState/Button where applicable |
| 232:1616 → 359:3740 | 订阅记录 | TopBar, SectionHeader, source record rows, EmptyState where applicable |
| 232:1648 → 359:3766 | 月度报告 · 入口 | TopBar, MetricCard/SpendingChart/CategoryBarRow if source role matches, SectionHeader, ListRow |
| 232:1674 → 359:3796 | 月度报告 · 2026年11月 | TopBar, MetricCard/SpendingChart/CategoryBarRow if source role matches, SectionHeader, ListRow |
| 232:1723 → 359:3847 | 系统锁屏 · 续订提醒 | SystemReminder, native system assets |
| 260:705 → 359:3863 | 订阅详情 · 网易云音乐 | TopBar, SubscriptionIdentity, SubscriptionDetailsGroup, Button if present, Sheet if source calls for it |
| 260:755 → 359:3903 | 取消引导 · 网易云音乐 | TopBar, source background/detail group where present, Sheet/overlay and Button; preserve source states |
| 260:804 → 359:3942 | 取消后返回确认 · 网易云音乐 | TopBar, source background/detail group where present, Sheet/overlay and Button; preserve source states |
| 260:853 → 359:3981 | 已取消续订 · 网易云音乐 | TopBar, SubscriptionIdentity, SubscriptionDetailsGroup, Button if present, Sheet if source calls for it |
| 260:901 → 359:4019 | 订阅详情 · iCloud+ | TopBar, SubscriptionIdentity, SubscriptionDetailsGroup, Button if present, Sheet if source calls for it |
| 260:951 → 359:4059 | 取消引导 · iCloud+ | TopBar, source background/detail group where present, Sheet/overlay and Button; preserve source states |
| 260:1000 → 359:4098 | 取消后返回确认 · iCloud+ | TopBar, source background/detail group where present, Sheet/overlay and Button; preserve source states |
| 260:1049 → 359:4137 | 已取消续订 · iCloud+ | TopBar, SubscriptionIdentity, SubscriptionDetailsGroup, Button if present, Sheet if source calls for it |
| 260:1097 → 359:4175 | 服务商取消操作 · 腾讯视频 | TopBar, SubscriptionIdentity, SubscriptionDetailsGroup (no reminder; source rows only), Button outside group |
| 260:1147 → 359:4215 | 服务商取消操作 · 网易云音乐 | TopBar, SubscriptionIdentity, SubscriptionDetailsGroup (no reminder; source rows only), Button outside group |
| 260:1197 → 359:4255 | 服务商取消操作 · iCloud+ | TopBar, SubscriptionIdentity, SubscriptionDetailsGroup (no reminder; source rows only), Button outside group |
| 260:1247 → 359:4295 | 历史订阅 · 动态取消记录 | TopBar, ListRow (source status/amount), EmptyState where applicable |
| 260:1304 → 359:4342 | 手动新增 · 已取消续订 | TopBar, SubscriptionIdentity, SubscriptionDetailsGroup, Button if present, Sheet if source calls for it |
| 260:1352 → 359:4380 | 选择货币 · 2/3 | TopBar, ChoiceRow/ListRow, source pagination |
| 260:1413 → 359:4431 | 选择货币 · 3/3 | TopBar, ChoiceRow/ListRow, source pagination |
| 260:1474 → 359:4482 | 电子邮件账户 · 已连接一个 | TopBar, GroupedListCard/ListRow, EmptyState/Button where applicable |
| 263:858 → 359:4515 | 邮箱识别 · 无新增（保留现有订阅） | TopBar, EmptyState, Button; preserve existing records, no visible fabricated results |
| 264:1103 → 359:4540 | 选择下次续订日期 · 2027年1月 | TopBar, native calendar/DatePicker; month is state/data |
| 264:1270 → 359:4621 | 选择下次续订日期 · 2027年2月 | TopBar, native calendar/DatePicker; month is state/data |
| 264:1428 → 359:4696 | 选择下次续订日期 · 2027年3月 | TopBar, native calendar/DatePicker; month is state/data |
| 264:1595 → 359:4777 | 选择下次续订日期 · 2027年4月 | TopBar, native calendar/DatePicker; month is state/data |
| 264:1759 → 359:4856 | 选择下次续订日期 · 2027年5月 | TopBar, native calendar/DatePicker; month is state/data |
| 264:1926 → 359:4937 | 选择下次续订日期 · 2027年6月 | TopBar, native calendar/DatePicker; month is state/data |
| 264:2090 → 359:5016 | 选择下次续订日期 · 2027年7月 | TopBar, native calendar/DatePicker; month is state/data |
| 264:2257 → 359:5097 | 选择下次续订日期 · 2027年8月 | TopBar, native calendar/DatePicker; month is state/data |
| 264:2424 → 359:5178 | 选择下次续订日期 · 2027年9月 | TopBar, native calendar/DatePicker; month is state/data |
| 264:2588 → 359:5257 | 选择下次续订日期 · 2027年10月 | TopBar, native calendar/DatePicker; month is state/data |
| 264:2755 → 359:5338 | 选择下次续订日期 · 2027年11月 | TopBar, native calendar/DatePicker; month is state/data |
| 264:2919 → 359:5417 | 选择下次续订日期 · 2027年12月 | TopBar, native calendar/DatePicker; month is state/data |

## 5. Human approval gate
- A: both proposed groups and their role boundaries; inspect six representative previews and preserve previously approved Home pilot.
- B: typography role weights, including Medium page heading vs Bold primary metric and Semibold row amount, candidate sizes above.
- C: preserve original flow, no new navigation, no cancellation title dot, only source-name copy correction and restore existing states/actions in Mid-fi; confirm empty-state figures and notification source-copy rollback.
- Record designer decision/exception in this file and reconcile visual foundations / component audit / screen assembly spec with accepted rules, then create and pilot revised masters. Remain blocked until pilot and targeted regression accepted before batch screen repairs. No speculative production changes during this review.


## 6. Figma reconciliation batch (2026-12-26)
Designer requested continuation, not another planning-only approval. Page 3 [18 · Traceability repairs](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=392-1368) contains actual local candidate masters. Page 2 and Page 5 were not modified by this batch.
| Role | Disposition / actual Figma master | Validation status |
|---|---|---|
| SubscriptionDetailsGroup | CREATE `392:1371`; 9 text/boolean properties, configurable active/cancelled/provider content, reminder and preceding divider hidden together; no cancellation button | Three instance states tested; active height 222, provider 177; visual source data still must be bound at assembly. State expressed via text/boolean properties, not separate redundant provider masters. |
| GroupedListCard | CREATE `392:1388`; optional header/title/count/description and 4 swappable nested row slots, optional visibility | Native account rows and compact current rows exercised; source-specific icon and interaction bindings required at assembly. Generic slots are finite, not arbitrary Figma child insertions; separator visibility must match each actual row count. |
| SpendingChart/Cumulative | CREATE within existing SpendingChart family `392:1626`, Recorded `392:1477` and Empty `392:1489` | Source chart IDs `232:230`, `232:266`, `232:1854`: two states, not monthly comparison; fixed prototype data geometry, code must calculate actual data. |
| TransactionRow/Current | EXTEND existing family `392:2710`; source `232:170`: name and right-aligned amount, 25pt icon, 44pt row, no date; preserve existing approved Home master `340:183` | Three swappable instances in group `392:1680` configured with correct service names and monthly amounts. The old row now has optional Show date default true; existing approved visuals unaffected by default. |
| SearchField | NATIVE FIT `392:1499`, actual nested native Search Field, 362×44, localized 搜索订阅; suppress unsupported mic affordance | Visual fit trial, not wired search behavior. |
| Sheet | NATIVE FIT FAIL → FALLBACK within existing Sheet family `394:1533`. Native Inspector reference `392:1504` retained; failed resize trial removed. | Shell dimensions tested 402×248/268/336 at `394:1564`, `394:1566`, `394:1568`; source grabber and configurable surface, business content/buttons remain separate; no final overlay interaction verification. |

The two new composition families and cumulative chart are actual candidates, plus one source-matched compact member of TransactionRow (not a new family). Existing monthly chart and nine candidate masters retained. No forced use of the old stacked TransactionRow for the current-subscription role. Visual specimens are not substitutes for live source data, source icons, exact prototype actions or final visual validation. Typography global conflict remains pending; preserve approved Home role styles and source planning Medium baseline for future trial. No further speculative scope or new files. Assembly remains blocked pending source/state and visual regression of revised candidates. 

### Final native fit and visual checks
Native Search Field screenshot showed 362×44 and correct localized text without microphone. Account group screenshot verified no accidental native star/Detail labels; compact current row now shows amount at right and 16pt margin, with no fabricated date. Native Inspector resize screenshot collapsed to 20px, so the 268pt trial was removed and one source-compatible shell candidate `394:1533` was created instead, using DSM surface mode and original grabber placement. Three source heights passed geometry; body is not a Figma variable-size insertable slot and still must be composed from source. Dark candidate preview `394:1570` created. No Page 2/Page 5 changes. Full visual and prototype regression remains an Agent responsibility before assembly.

Dark-mode screenshot regression: nested GroupedListCard instance swap displayed inconsistent child titles despite correct property values. Removed the invalid dark grouped preview rather than marking it passed; isolated compact row sample `396:1607`. Details, chart and shell dark surface preview rendered. GroupedListCard dark nested swap requires resolution before use in dark-mode screen assembly. Light current-group screenshot passed. No claim of complete dual-mode acceptance.


## 2026-12-28 — Component regression and screen parity gate

**Component pilot visual/geometry regression: PASS (32 inspected cases). Page 5: NOT PASSED.** This supersedes the previous dark nested-swap failure; it is not designer approval or an end-to-end prototype acceptance.

- [Four current-group width/mode tests](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=399-3882): 362 and 330pt, light/dark. New stable member of GroupedListCard family `399:3850` uses fixed semantic nested TransactionRow/Current slots, optional rows 1–4 and empty-state visibility, rather than cross-master swap. Existing approved Home master preserved. Old mixed swap pilot `392:1680` fourth row hidden; do not use that pilot for current-subscription assembly.
- [24 case regression matrix](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=400-2576): both modes; current group empty/four rows at 330pt; details active/cancelled/provider (330pt); cumulative chart recorded/empty (298pt); long Adobe Creative Cloud + ¥129.99/month at 330pt, no wrap; Sheet/Shell 402×248/268/336; SearchField 330×44, without microphone. No unintended date or extra row in three-row rendering. Provider reminder hidden with its divider. Sheet geometry only; search and overlay behavior still need testing.
- [Four native list localization tests](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=401-1918): Add and account, 330pt in both modes. Chinese glyphs were missing in native SF Pro labels; corrected localized row title font to Noto Sans SC Regular, unchanged size/weight, in generic master `392:1388`, account pilot `392:1628` and test instances. Keep source-specific icons and triggers on assembly. Both DSM and native variable collections must resolve the intended light/dark modes.
- Empty count 0 is a test fixture reconciling contradictory source empty label (3); four-row sample uses source Netflix ¥25/月 entry. Dynamic count/visibility bindings and chart live data are not proven by these fixtures. No blanket typography change. No mutation of Page 2 or Page 5.

**Page parity inspection:** all 75 source/target frames mapped, 402×874. Interaction-context inventory: source 848; target 945 including 126 hover, leaving 819 non-hover. 45 direct destination occurrences still point to Low-fi across 17 target screens, and 11 target screens have lower non-hover counts. 537 target conditional interaction occurrences not independently executed. Inventory counts include hidden layers and do not prove behavior. Preserve original triggers, destinations mapped to Page 5, variable actions, conditions, overlays/dismissal, and all source states; verify exact behavior in next screen repair and regression. Existing approval gate remains; provide one consolidated designer review of component pilots, then repair core screens without repeated per-component approvals.


## Human Approval — 2026-12-28
Designer Bernie explicitly approved the component pilot as a whole after the 32-case regression. Component planning and pilot review gate is CLOSED / PASSED. Authorize repair of existing Page 5 Mid-fi screens against Page 2 and the approved Page 3 library; no new product scope, no redundant component-planning reviews. Next and only human review is the combined Mid-fi visual + interactive prototype acceptance. Agent first corrects routine defects, verifies all affected paths, conditions, state bindings and overlay/scroll/hover behavior, and reports any residual technical limits. Page 5 is not yet accepted. Do not interpret this as approval of unresolved global typography or a new product function.


---

## Archived DSM component audit scope

Moved out of the reusable Component Audit Agent on 2026-12-29. This is historical DSM scope, not transferable authorization.

Historical DSM scope (designer authorised 2026-12-26; accepted 2026-12-28 and now closed): all remaining
components in the Page 3 inventory and native asset mappings. Home
components 11/12 (SectionHeader, TransactionRow, UpcomingCard,
MetricCard) are accepted and must be reused, not rebuilt. Keep
Page 2 and the original pilot untouched. Reuse the accepted iOS
semantic color modes and applicable text/spacing tokens.

