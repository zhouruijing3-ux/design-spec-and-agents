# DSM — Mid-fi Screen Assembly Agent
**Version:** v0.11 (2026-12-29; handoff clarification only)  
**Status:** Component pilot PASSED and designer approved; Page 5 cancellation-path runtime regression passed for the three built-in mock services. Broader interactive and visual acceptance remains pending. Do not infer complete prototype acceptance from this focused pass.

## Inputs and boundary
For the current Coding handoff and required runtime assertions use [Design Spec §7](dsm_design_spec.md#7-pre-build-decision-queue-and-coding-handoff). The dated Figma checkpoints below are evidence, not new prerequisites to rerun.

Read latest `dsm_design_spec.md`, `dsm_visual_foundations.md`, `component_audit_agent.md`, the actual Page 2 source and Page 3 component library. Draft visual values are candidates, not approved global rules. Preserve the approved product scope (no AI-assisted subscription recommendations; user decides). Work in a separate review page; never overwrite source or remote library masters. No repeated approval for routine work inside an authorised batch.

## Source-to-assembly traceability procedure (accepted component gate stays closed)
The designer accepted the corrected component pilot on 2026-12-28. Execute corrective assembly of existing Page 5 against [component_traceability_audit.md](component_traceability_audit.md); preserve unresolved global typography as candidate rules.
1. Trace every source screen and functional region to its planned component, actual master/instance and target screen. Explicitly mark missing, redundant, unauthorized, incorrect replacement and lost/misrouted interactions.
2. Review composition-level gaps, including SubscriptionDetailsGroup (read-only amount/status and static value rows); do not mistake a ListRow or SubscriptionIdentity for a complete information group. Verify grouping, variant/state boundaries, separator ownership, padding and text roles before build.
3. Compare actual Page 3 planning and repository token approval. Page 3 22/28 Medium vs GitHub Bold is a pending conflict, not authorization to apply Bold. Preserve copy; designer requested removing the middle dot from provider cancellation title. Never add unapproved transitions, headings or decorative markers.
4. Review hidden/visible state parity and actual interactions, including original conditional branches, variable binding and Page 2→Page 5 target mapping; do not assume a cloned interaction remains valid. Desktop hover is a feedback state, not a selected state or extra navigation. Verify actual rendered behavior.
5. Batch repairs, then re-run traceability and visual/prototype regression; present a single final consolidated Mid-fi acceptance, including interactive prototype.
6. The designer has authorized Page 5 corrective assembly. No new page/variant creation or automated global typography changes. No intermediate human review of routine fixes.

## Execution
1. Inventory every source screen and state, map source to target; group repeated states by workflow.
2. Populate existing DSM/native components (not new detached replicas), reuse tokens, preserve text, amount, dates, selection, states, hierarchy and actions. If no safe component match exists, retain source control and flag it as provisional.
3. Apply visual foundation candidates consistently: 402×874 reference, page margin 20/content 362, semantic typography and spacing, light/dark appearance. Never adopt a low-fi measurement as a new approved token.
4. Validate populated instances, not just component definitions. Load all fonts before changing text, confirm labels are actually rendered (overrides can be nonempty in metadata but invisible in screenshots), measure title and amount fit and verify gap/padding/overflow. Repair routine faults and rerender. Keep long-content and responsive tests distinct from nominal tests.
5. Check all flows, both appearance modes, localization, Dynamic Type, touch-target size, contrast, scroll and safe areas. Record actual evidence and unresolved items. Distinguish top-level geometry test from nested and rendered checks. Do not mark a screen or batch complete on cloning or paint binding alone.
6. Preserve existing interaction intent; remap and validate prototype links in a separate pass before claiming a clickable prototype. Keep unresolved product decisions in one decision queue; only request approvals for material decisions, then final acceptance once.
7. Record defect, remedy and recurrence-prevention rule in the spec; provide direct Figma links, verification scope and remaining work.

## Batch 01 — 2026-12-26
- Page 2 source: 232:2; Page 5 review: [359:2240](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=359-2240).
- 75 screens in 9 groups copied without overwriting source; 1,462 initial paint bindings. 69 component substitutions (65 first pass + 4 native data rows); 35 screens contain substitutions, others retain baseline controls. All 75 checked for direct-child bounds before final 4 substitutions; no out-of-bounds direct children detected. Nested, visual and interaction checks still open.
- Selected screenshots: Home 359:2343, Library 359:2624, Detail 359:3340, Report 359:3796, Lock screen 359:3847. Library/change-category labels absent on initial renders despite nonempty property values; loaded fonts and rewrote text overrides, verified library and report re-renders.
- Remaining: native toolbar/tab/search/form/calendar/keyboard and other inherited controls, complete typography and spacing normalization, icon assets, full text/geometry and dark-mode regression, source A/B consistency, prototype remapping. The empty Home source includes conflicting counts/payment totals; preserve source and await designer decision before any data changes.
- Status: **In progress, not final acceptance**. Light baseline and dark lock-screen example only; full dual appearance not verified.

## Source → review screen map
| Flow | Screen | Source ID | Review ID |
|---|---|---|---|
| 01 · 首次进入 | 欢迎使用 | 232:4 | 359:2242 |
| 01 · 首次进入 | 连接 Apple 账户 | 232:20 | 359:2258 |
| 02 · 首页与支出 | 首页 · 无订阅 | 232:37 | 359:2277 |
| 02 · 首页与支出 | 首页 · 已有订阅 | 232:114 | 359:2343 |
| 02 · 首页与支出 | 支出详情 · 完整记录 | 232:221 | 359:2427 |
| 02 · 首页与支出 | 支出详情 · 无付款记录 | 232:257 | 359:2465 |
| 02 · 首页与支出 | 首页 · 手动新增后 | 232:1738 | 359:2486 |
| 02 · 首页与支出 | 支出详情 · 仅有付款记录 | 232:1845 | 359:2576 |
| 03 · 订阅库 | 订阅库 · 已有订阅 | 232:277 | 359:2624 |
| 03 · 订阅库 | 订阅库 · 空状态 | 232:317 | 359:2671 |
| 03 · 订阅库 | 历史订阅 · 空状态 | 232:346 | 359:2701 |
| 03 · 订阅库 | 历史订阅 · 已取消记录 | 232:365 | 359:2722 |
| 04 · 邮箱识别 | 邮箱识别 · 未连接 | 232:390 | 359:2749 |
| 04 · 邮箱识别 | 邮箱登录 | 232:468 | 359:2783 |
| 04 · 邮箱识别 | 邮箱访问授权 | 232:480 | 359:2797 |
| 04 · 邮箱识别 | 邮箱选择 · 已连接一个 | 232:495 | 359:2814 |
| 04 · 邮箱识别 | 添加第二个邮箱 · 服务商 | 232:573 | 359:2837 |
| 04 · 邮箱识别 | 邮箱选择 · 已连接两个 | 232:602 | 359:2868 |
| 04 · 邮箱识别 | 正在识别 | 232:680 | 359:2898 |
| 04 · 邮箱识别 | 确认识别结果 · 选中两项 | 232:690 | 359:2910 |
| 04 · 邮箱识别 | 确认识别结果 · 未选中 | 232:713 | 359:2935 |
| 05 · 手动添加 | 添加订阅 · 入口 | 232:735 | 359:2961 |
| 05 · 手动添加 | 添加订阅 · 初始表单 | 232:784 | 359:3012 |
| 05 · 手动添加 | 选择类别 | 232:819 | 359:3051 |
| 05 · 手动添加 | 输入名称 | 232:829 | 359:3063 |
| 05 · 手动添加 | 输入金额 | 232:991 | 359:3107 |
| 05 · 手动添加 | 选择货币 | 232:1031 | 359:3149 |
| 05 · 手动添加 | 选择付款周期 | 232:1078 | 359:3198 |
| 05 · 手动添加 | 选择下次续订日期 | 232:1091 | 359:3213 |
| 05 · 手动添加 | 添加订阅 · 已完成表单 | 232:1151 | 359:3275 |
| 05 · 手动添加 | 使用 Siri 添加 · 概念 | 232:1186 | 359:3314 |
| 06 · 订阅详情与取消 | 订阅详情 · 腾讯视频 | 232:1210 | 359:3340 |
| 06 · 订阅详情与取消 | 取消引导 · 第三方收费 | 232:1248 | 359:3380 |
| 06 · 订阅详情与取消 | 取消后返回确认 | 232:1285 | 359:3419 |
| 06 · 订阅详情与取消 | 订阅详情 · 已取消续订 | 232:1322 | 359:3458 |
| 06 · 订阅详情与取消 | 订阅详情 · 手动新增 | 232:1358 | 359:3496 |
| 06 · 订阅详情与取消 | 手动新增 · 已知取消入口 | 232:1396 | 359:3539 |
| 06 · 订阅详情与取消 | 手动新增 · 未知取消入口 | 232:1435 | 359:3580 |
| 07 · 数据与报告 | 数据 | 232:1473 | 359:3620 |
| 07 · 数据与报告 | Apple 账户 | 232:1505 | 359:3657 |
| 07 · 数据与报告 | 电子邮件账户 · 未连接 | 232:1526 | 359:3680 |
| 07 · 数据与报告 | 电子邮件账户 · 已连接两个 | 232:1571 | 359:3707 |
| 07 · 数据与报告 | 订阅记录 | 232:1616 | 359:3740 |
| 07 · 数据与报告 | 月度报告 · 入口 | 232:1648 | 359:3766 |
| 07 · 数据与报告 | 月度报告 · 2026年11月 | 232:1674 | 359:3796 |
| 08 · 续订提醒 | 系统锁屏 · 续订提醒 | 232:1723 | 359:3847 |
| 09 · V2 交互补充状态（用于原型） | 订阅详情 · 网易云音乐 | 260:705 | 359:3863 |
| 09 · V2 交互补充状态（用于原型） | 取消引导 · 网易云音乐 | 260:755 | 359:3903 |
| 09 · V2 交互补充状态（用于原型） | 取消后返回确认 · 网易云音乐 | 260:804 | 359:3942 |
| 09 · V2 交互补充状态（用于原型） | 已取消续订 · 网易云音乐 | 260:853 | 359:3981 |
| 09 · V2 交互补充状态（用于原型） | 订阅详情 · iCloud+ | 260:901 | 359:4019 |
| 09 · V2 交互补充状态（用于原型） | 取消引导 · iCloud+ | 260:951 | 359:4059 |
| 09 · V2 交互补充状态（用于原型） | 取消后返回确认 · iCloud+ | 260:1000 | 359:4098 |
| 09 · V2 交互补充状态（用于原型） | 已取消续订 · iCloud+ | 260:1049 | 359:4137 |
| 09 · V2 交互补充状态（用于原型） | 服务商取消操作 · 腾讯视频 | 260:1097 | 359:4175 |
| 09 · V2 交互补充状态（用于原型） | 服务商取消操作 · 网易云音乐 | 260:1147 | 359:4215 |
| 09 · V2 交互补充状态（用于原型） | 服务商取消操作 · iCloud+ | 260:1197 | 359:4255 |
| 09 · V2 交互补充状态（用于原型） | 历史订阅 · 动态取消记录 | 260:1247 | 359:4295 |
| 09 · V2 交互补充状态（用于原型） | 手动新增 · 已取消续订 | 260:1304 | 359:4342 |
| 09 · V2 交互补充状态（用于原型） | 选择货币 · 2/3 | 260:1352 | 359:4380 |
| 09 · V2 交互补充状态（用于原型） | 选择货币 · 3/3 | 260:1413 | 359:4431 |
| 09 · V2 交互补充状态（用于原型） | 电子邮件账户 · 已连接一个 | 260:1474 | 359:4482 |
| 09 · V2 交互补充状态（用于原型） | 邮箱识别 · 无新增（保留现有订阅） | 263:858 | 359:4515 |
| 09 · V2 交互补充状态（用于原型） | 选择下次续订日期 · 2027年1月 | 264:1103 | 359:4540 |
| 09 · V2 交互补充状态（用于原型） | 选择下次续订日期 · 2027年2月 | 264:1270 | 359:4621 |
| 09 · V2 交互补充状态（用于原型） | 选择下次续订日期 · 2027年3月 | 264:1428 | 359:4696 |
| 09 · V2 交互补充状态（用于原型） | 选择下次续订日期 · 2027年4月 | 264:1595 | 359:4777 |
| 09 · V2 交互补充状态（用于原型） | 选择下次续订日期 · 2027年5月 | 264:1759 | 359:4856 |
| 09 · V2 交互补充状态（用于原型） | 选择下次续订日期 · 2027年6月 | 264:1926 | 359:4937 |
| 09 · V2 交互补充状态（用于原型） | 选择下次续订日期 · 2027年7月 | 264:2090 | 359:5016 |
| 09 · V2 交互补充状态（用于原型） | 选择下次续订日期 · 2027年8月 | 264:2257 | 359:5097 |
| 09 · V2 交互补充状态（用于原型） | 选择下次续订日期 · 2027年9月 | 264:2424 | 359:5178 |
| 09 · V2 交互补充状态（用于原型） | 选择下次续订日期 · 2027年10月 | 264:2588 | 359:5257 |
| 09 · V2 交互补充状态（用于原型） | 选择下次续订日期 · 2027年11月 | 264:2755 | 359:5338 |
| 09 · V2 交互补充状态（用于原型） | 选择下次续订日期 · 2027年12月 | 264:2919 | 359:5417 |


## Planning revision prerequisite
Read [component_planning_revision.md](component_planning_revision.md) and its recorded Human Approval first. Draft specimens are not masters. For a new component scope, verify planning, master pilots and source parity before acceptance; the DSM pilot already passed and was approved on 2026-12-28. Do not re-open that gate for existing Mid-fi or Coding. No speculative components, decorative copy, or extra navigation. Present consolidated exceptions instead of asking designer to audit every screen.


## Actual master lookup (2026-12-26)
Use Page 3 group 18 candidates: details `392:1371`, grouped surface `392:1388`, cumulative chart `392:1626`, compact current-subscription row `392:2710`, native search `392:1499`. Do not replace the source right-aligned amount with stacked payment-row layout. Native sheet shell `392:1504` / `392:2693` is a fit trial only, not verified final business overlay. Keep current gate until exact source parity, native accessories, visual mode and state regression are verified. Refer to revised planning and audit agent, not new ad hoc instructions. All source product states and original interactions remain authoritative; no new destinations, duplicate decorations, or copy invented.

Native Inspector failed source-height rendering. Use source-compatible Sheet/Shell `394:1533` (248/268/336pt source heights) instead of the removed trial `392:2693`. Do not add business text or actions to the shell master; assemble original title, body and buttons as content above it, preserve original dimmer and overlay semantics. Verify visual and interaction parity before assembly sign-off.


## 2026-12-28 — Component regression and screen parity gate (historical checkpoint; see later approval/runtime evidence)

**Component pilot visual/geometry regression: PASS (32 inspected cases). Page 5: NOT PASSED.** This supersedes the previous dark nested-swap failure; it is not designer approval or an end-to-end prototype acceptance.

- [Four current-group width/mode tests](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=399-3882): 362 and 330pt, light/dark. New stable member of GroupedListCard family `399:3850` uses fixed semantic nested TransactionRow/Current slots, optional rows 1–4 and empty-state visibility, rather than cross-master swap. Existing approved Home master preserved. Old mixed swap pilot `392:1680` fourth row hidden; do not use that pilot for current-subscription assembly.
- [24 case regression matrix](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=400-2576): both modes; current group empty/four rows at 330pt; details active/cancelled/provider (330pt); cumulative chart recorded/empty (298pt); long Adobe Creative Cloud + ¥129.99/month at 330pt, no wrap; Sheet/Shell 402×248/268/336; SearchField 330×44, without microphone. No unintended date or extra row in three-row rendering. Provider reminder hidden with its divider. Sheet geometry only; search and overlay behavior still need testing.
- [Four native list localization tests](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=401-1918): Add and account, 330pt in both modes. Chinese glyphs were missing in native SF Pro labels; corrected localized row title font to Noto Sans SC Regular, unchanged size/weight, in generic master `392:1388`, account pilot `392:1628` and test instances. Keep source-specific icons and triggers on assembly. Both DSM and native variable collections must resolve the intended light/dark modes.
- Empty count 0 is a test fixture reconciling contradictory source empty label (3); four-row sample uses source Netflix ¥25/月 entry. Dynamic count/visibility bindings and chart live data are not proven by these fixtures. No blanket typography change. No mutation of Page 2 or Page 5.

**Page parity inspection:** all 75 source/target frames mapped, 402×874. Interaction-context inventory: source 848; target 945 including 126 hover, leaving 819 non-hover. 45 direct destination occurrences still point to Low-fi across 17 target screens, and 11 target screens have lower non-hover counts. 537 target conditional interaction occurrences not independently executed. Inventory counts include hidden layers and do not prove behavior. Preserve original triggers, destinations mapped to Page 5, variable actions, conditions, overlays/dismissal, and all source states; verify exact behavior in next screen repair and regression. Existing approval gate remains; provide one consolidated designer review of component pilots, then repair core screens without repeated per-component approvals.


## Human Approval — 2026-12-28
Designer Bernie explicitly approved the component pilot as a whole after the 32-case regression. Component planning and pilot review gate is CLOSED / PASSED. Authorize repair of existing Page 5 Mid-fi screens against Page 2 and the approved Page 3 library; no new product scope, no redundant component-planning reviews. Next and only human review is the combined Mid-fi visual + interactive prototype acceptance. Agent first corrects routine defects, verifies all affected paths, conditions, state bindings and overlay/scroll/hover behavior, and reports any residual technical limits. Page 5 is not yet accepted. Do not interpret this as approval of unresolved global typography or a new product function.


## Corrective assembly — prototype checkpoint, 2026-12-28
After the designer approved the component pilot, full Page 5 interaction detail found 45 direct and 853 nested conditional Low-fi destination occurrences across 44 screens (945 interaction occurrences). Remapped 44 direct occurrences and 12 conditional destinations; full detail readback confirms 1 direct and 841 conditional occurrences remain across 27 screens, 945 total interaction occurrences unchanged and no unsupported actions in the detail readback. Two 44×44 back control wrappers repaired with complete original six-branch action lists, source destinations mapped to Page 5, original visible text nodes preserved: `359:2755`→`404:1503` and `359:2819`→`404:1506`. Old interaction IDs replaced only for these two controls due to interface limitation. Page 2/3 unchanged. Direct remaining `359:3414`, interaction `261:913`, appears supported in detail but reports unsupported in the edit API; do not overwrite blindly.

**Safety rule:** editing a single conditional action or creating/removing an interaction alongside existing legacy conditionals can cause the edit API to expose other actions as unsupported. Do not perform a blind batch rewrite. Read and preserve full original ordered action/condition lists; test safe replacement and read back every branch before proceeding. Metadata verification is not live click-through. No final visual assembly, 11 screen action-count deficits, or end-to-end playback acceptance claimed. Final human review must be combined visual + interactive, without another component gate.


## Corrective assembly — consolidated review handoff (2026-12-28)

- Scope: existing Page 5 `359:2240`, 75 mapped Mid-fi frames; Page 2 and Page 3 preserved. Do not re-open component acceptance.
- Regression: all 945 pre-existing interaction occurrences retained after direct and conditional destination remapping; restored 18 original provider/selection row interactions. Final traversal counts 963 interaction occurrences on 75 mapped frames, zero references to source Low-fi frames, zero missing destination nodes, zero reported unsupported actions. Counts refer to interaction objects, not live button presses or successful user scenarios. All remapped ordered action lists were individually read back; where the legacy API required rebuilding wrappers, preserve original visible layers, order, conditions and variable assignments.
- Restored the six email provider choices at each of two entry points, four visible scan-result toggles and two hidden no-new-result rows, selected-check visibility bindings, and corrected the hidden manual subscription tile destination. Native row click actions remain attached to the corresponding row.
- Installed 19 approved SubscriptionDetailsGroup instances, including 3 provider screens without reminder rows; preserved source content and variable bindings. Installed 3 approved cumulative chart instances (recorded/empty variants) and 2 GroupedListCard instances on Data, retaining native row navigation. Kept bespoke home row icon/connection structure where replacing it would change the approved source; the two editable manual-entry form sections are not read-only details cards.
- Corrected homepage header alignment and bottom scroll spacer appearance, history-entry spacing, library Add icon position, standalone destructive buttons, and all enabled main-tab hover targets. Preserved source-disabled background navigation on two overlay/background frames and the active Data tab's no-op click. The library + is a source-approved Add entry, not a new feature. Normalized 38 back symbols to a centered left chevron in a 44pt target; native forward disclosure glyphs preserved; removed 3 unapproved middle dots from provider cancellation titles.
- Rendered and inspected key Home, Library, provider choice, cancellation/details and spending screens; structural checks traverse the entire mapped batch. Full in-Present click-through, exhaustive screenshot review of every frame, global typography approval and device-level accessibility/Dynamic Type validation have not been performed. No claim of production readiness. Designer reviews visual and interactive behavior together in Figma Present mode, using existing entry flows. Only return consolidated issues that remain; agent independently resolves routine defects, does focused regression, and requests a single final acceptance after the complete batch.
- Handoff: [Page 5 Mid-fi](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=359-2240), starting frame `359:2242`, populated Home `359:2343`. 

## Runtime cancellation regression — 2026-12-28 (v0.10)

Designer identified two blockers: provider cancellation handoff was not recognizably a separate page, and returning Home after confirmed cancellation did not reflect the removed subscription.

- Restore the source handoff, not just a label: existing provider mock frames `359:4175` (Tencent), `359:4215` (NetEase) and `359:4255` (Apple subscription management) now explicitly identify the separate simulated provider screen. Each has a return confirmation with the correct provider name, and positive confirmation changes state. No real provider account is accessed or cancelled.
- Maintain source-of-truth state through replacement: restore visibility and text bindings for upcoming payment rows, current subscription counts, library cards, and history. Hide empty categories and supply the zero-upcoming-payment message. The confirmed cancellation moves the subscription into history and stops reminders. Only future obligations are removed; already-recorded spending remains in the monthly total and chart. Recalculate aggregates across all 11 Page 5 mutation paths using the existing numeric variables and formatting expressions; derive visibility from the actual active state.
- **Runtime renderer exception:** the UpcomingCard instance's dynamic amount remained at ¥40 even after native characters binding and text-property alias binding were verified; the actual Figma Present test proved the variable itself updated only when displayed by a plain text node outside the outer instance. Two Page 5 Home states use locally detached runtime card shells `428:1110`, `430:135`; the approved Page 3 master remains unchanged, nested TransactionRow instances and their click interactions are maintained, and the original assembly instances remain hidden as rollback references during acceptance. The amount retains its SF Pro Bold specification (34pt, weight 700); the cloud Present viewer reported missing fonts and displayed dynamic values lighter than the design specification. Do not treat this exception as permission to detach unrelated components. Revisit native instance-binding support before production handoff.
- For the empty Home with prior recorded expense, reuse the existing MetricCard instance with historical visibility rather than zeroing past transactions; the initial empty design remains separately visible when no history exists. No additional top-level screens or unrelated features were added.

### Observed live Figma Present regression

Starting from populated Home, actual click-through confirmed Tencent → provider simulation → return confirmation → cancelled status → Home and history; then NetEase through the same sequence and iCloud+ through the Apple management simulation. After final fixes, sequential confirmation in one session produced:

| State | Current subscriptions | Upcoming payments | Upcoming amount | Recorded monthly spend |
| --- | ---: | ---: | ---: | ---: |
| Initial | 3 | 2 | ¥40.00 | ¥68.00 |
| Tencent cancelled | 2 | 1 | ¥15.00 | ¥68.00 |
| NetEase also cancelled | 1 | 0 | ¥0.00 | ¥68.00 |
| iCloud+ also cancelled | 0 | 0 | ¥0.00 | ¥68.00 |

Observed all three entries in history and empty active library; removed empty entertainment group after second cancellation. Clicked the surviving Home payment row to confirm navigation still worked. Only these built-in cancellation flows are runtime-verified: manual-entry Home, other user journeys, every visual screen, typography in a local-font environment, and negative/cancel-abort branches have not been exhaustively replayed.

### New acceptance requirement: stateful end-to-end regression

A metadata, binding, or screenshot audit alone does not pass. After any component or screen replacement, in Present mode exercise the original user scenario all the way to its outcome and revisit all affected surfaces. Test both confirmation and abort, repeated/multiple state changes, zero and nonzero count/amount, historical records, conditional visibility, back/forward navigation, and valid destinations. Observe displayed values and visibility rather than only action counts. Fix and repeat failures before consolidated designer acceptance; report remaining untested branches and any deviations from approved components. Preserve original source and the approved master. Do not ask the designer to debug routine state regressions or approve additional intermediate component gates.
