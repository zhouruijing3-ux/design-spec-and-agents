# DSM — Digital Subscription Management

**Version.** v0.9 (2026-12-29; evidence link and inheritance references only)
**Status.** Active for bounded Coding slice — component pilot approved; targeted Figma cancellation regression passed; full Mid-fi acceptance and global visual tokens not yet approved.
**Owner.** Bernie Zhou

---

## 1. Vision and Intent

DSM is a system-level digital subscription
management experience designed to help users
understand, track and manage their recurring
subscriptions with minimal effort.

Its goal is to reduce unexpected charges,
unnecessary spending and the cognitive burden
of subscription management.

The system provides timely reminders and spending
reports while ensuring that users retain control
over their decisions.

---

## 2. User Context

### Primary audience

Users who manage multiple digital subscriptions
and experience difficulties tracking recurring
payments, renewal dates and subscription usage.

The current project is a mobile system-level
prototype for concept and usability testing.

### Shared trait

Users want greater control over their subscriptions
without adding another recurring management task.

### Archetypes

**Alex — Preliminary persona**

- Age: 30
- Occupation: Product Designer
- Frustration: Unexpected subscription charges
  and forgotten free trials.
- Motivation: Stay informed and reduce unnecessary
  spending with minimal effort.
- Validation: User research and usability testing.

### Adjacent audiences flagged

To be explored through further user research.

---

## 3. Design Principles

1. **User control.** The system provides information
   and reminders while users retain decision-making
   authority.

2. **Low cognitive load.** The product reduces
   the effort required to manage subscriptions.

3. **Clarity.** Subscription information, recurring
   payments and upcoming charges are presented
   clearly and transparently.

4. **Consistency.** Components follow consistent
   visual, structural and interaction patterns.

5. **Reusability.** Existing components, properties
   and variables are prioritised over unnecessary
   duplication.

6. **Accessibility.** Interfaces maintain readability,
   sufficient contrast and clear interaction states.

7. **Design integrity.** The latest designer-approved
   requirements take precedence over historical
   assumptions and must be preserved across iterations.

---

## 4. Scope and Constraints

### In scope for v1

- Subscription overview and management.
- Upcoming payment and renewal reminders.
- Monthly subscription spending reports.
- Mobile interface and interactive prototype.
- Reusable Figma components and variables.

### Out of scope for v1

- AI-generated subscription recommendations.
- Automated subscription cancellation.
- Automated financial decision-making.
- Real financial transactions.
- Production-level backend integration.

### Hard limits

- TransactionRow heights must be consistent within the same
  component family and text-size setting.
- UpcomingCard height adapts to transaction content using Hug Contents.
- Subscription names should remain fully visible on one line at the
  default reference layout. Flag any conflict with readability or
  available width for designer approval; do not silently shrink text,
  truncate names, or change the approved layout.
- Typography must remain readable and support larger text settings.
- Refer to [DSM Visual Foundations](dsm_visual_foundations.md) for
  proposed iOS-first typography, tokens, and component dimensions.
  Draft values are audit candidates, not locked design requirements.
- Existing low-fi measurements are implementation evidence, not
  approved tokens. Final dimensions require validation and approval.
- Existing approved components and variables
  must be reused where appropriate.
- Approved design requirements must not be changed
  without designer approval.
- Conflicting requirements and unresolved design
  decisions must be flagged for human review.
- Compliance must not be claimed without
  sufficient evidence.

---

## 5. Competitive Landscape

Pending formal competitive analysis.

---

## 6. Open Questions and Decisions Log

### Open questions

- Q1. What final row height and card dimensions pass layout tests
  with the provisional iOS-first visual foundations?
- Q2. Does the proposed 15 pt service-name style remain readable
  and fit with multilingual content and longer amounts?
- Q3. How should long names be handled when
  available space is insufficient?

### Decisions Log

**2026-12-25 — Subscription card consistency**

Subscription names are intended to remain fully visible on a single
line in the reference layout. TransactionRow heights remain consistent
within the same component family and text-size setting; UpcomingCard
uses Hug Contents and adapts to the number of transactions.
Approved by the designer during Component Audit 01. The existing
44 pt row height is a provisional measurement, not a locked dimension.

**2026-12-25 — Native-first visual foundations**

The designer requested an iOS-first visual foundation and a 15 pt
service-name starting style before formal component building.
The foundation is recorded separately as a draft pending validation;
its proposed values are not automatic approval to change Figma.

**2026-12-25 — Product scope**

AI-generated subscription recommendations are
excluded from v1.

---

**2026-12-25 — Home component batch acceptance**

The designer accepted Page 3 sections [11 · Home Batch component masters](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=340-180) and [12 · Home Batch review](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=341-169). This accepts SectionHeader, TransactionRow, UpcomingCard and MetricCard as the home reference batch. It is not acceptance of unusual overflow handling, a complete chart implementation, full Dynamic Type, or real-device QA. Use native iOS semantic colors in Light/Dark appearance, with increased contrast support documented in the visual foundations. Keep existing Page 2 prototype and prior pilot intact.

---

## 7. Pre-build Decision Queue and Coding Handoff

### Current state and scope

- Component planning and 32-case pilot regression: accepted by Bernie on 2026-12-28. The component gate is closed; no whole-inventory re-review.
- Page 5 Mid-fi: 75 mapped frames, 963 interaction objects structurally checked; three built-in provider cancellation paths were subsequently exercised in Figma Present with state changes. See [runtime evidence](component_traceability_audit.md#runtime-cancellation-regression--2026-12-28-v010). This is a focused pass, not approval of every screen or branch.
- Bernie stated Mid-fi was nearly finished on 2026-12-28 and chose to proceed with Coding using the existing design, not generate a new product. The first Coding slice is **subscription list → detail → manage renewal → simulated provider handoff → return/confirm → Home/Library/history**. Implement existing intent, not a new PRD or a new Figma library. Use mocked data and a recognizably simulated provider page; no real payment, login, email access or provider cancellation.
- Open visual decisions: global page-title/navigation weight, overflow policy at narrow widths/large accessibility text, final tokens, full Light/Dark, localization and real-device verification. Preserve visible approved reference roles without imposing draft tokens globally. Do not copy the Figma renderer workaround (two detached Home shells) into code; derive both Home and Library from shared state. The historical test fixture used ¥ values; the designer noted the English mockup currency symbol needs correction. Preserve numerical fixture values and label the currency consistently; do not assume a specific real currency or conversion rate without a decision.
- Manual-add cancellation, negative/abort paths, all other user journeys, complete visual acceptance, and formal concept validation are outstanding. Negative/abort path of the first Coding slice is required for this slice; other branches do not block its implementation. This is not production readiness or evidence of a completed real user study.

### First Coding slice — executable acceptance criteria

Use deterministic sample data. Existing active subscriptions: 3, upcoming payments: 2 totaling 40.00, recorded monthly spending: 68.00 (historical Figma test fixture; amounts are not actual money). Start every independent test from a known state and verify every affected surface after each action.

| ID | Action | Expected result (pass only if observed in the running app) |
|---|---|---|
| C01 | From the subscription list, open Tencent detail, select manage/cancel renewal and then follow the provider link. | Correct service and details, a distinct simulated provider destination; no false claim of real cancellation. Back-navigation returns to the intended source without losing state. |
| C02 | Return from provider/confirmation without confirming cancellation. | Active count 3; upcoming count 2 and total 40.00; recorded 68.00 unchanged; no new history entry; reminders remain scheduled. |
| C03 | Repeat C01, positively confirm cancellation of Tencent, return to Home and Library, check history. | Active count 2; upcoming count 1, amount 15.00; Tencent removed from active/upcoming, reminder stopped, in history once; recorded 68.00 unchanged. |
| C04 | Cancel NetEase, then iCloud+ using their corresponding simulated provider flows. | After NetEase: active 1/upcoming 0/amount 0.00; after iCloud+: active 0/upcoming 0/amount 0.00. Empty active groups hidden; appropriate empty message; all three distinct history entries; recorded 68.00 unchanged. |
| C05 | Replay the slice from the initial fixture; inspect populated/empty states, back/forward, titles, aligned financial values, long names at reference width and available Light/Dark variants. | Existing reference layout and semantic controls preserved; no clipped or missing labels, extra wrapper or misleading chevrons. No duplicate cancellation/history entry if an already-cancelled action is encountered; do not silently change typography, hide content, or invent unsupported real-world behavior. Report unresolved responsive/accessibility checks separately. |

**Implementation approach:** use a single subscription/transaction model and derived active counts, upcoming amounts, history, and recorded spending rather than hard-coded independent screens. Use existing component roles and reference links. Run actual user-path tests (observed rendered state, not just static links), automate repeatable state assertions where possible, and include the test entry point, expected/actual result and evidence in one review report. Coding implementation and tests have not yet been run as of this handoff.

Routine defects are repaired and re-tested within the authorised slice. Only a new product/visual decision or out-of-scope work goes into the designer decision queue; one consolidated human acceptance at the end. See the [execution contract](README.md#agent-execution-contract-dsm).

---

## 8. Artifacts

| Artifact | Status |
|---|---|
| [dsm_design_spec.md](dsm_design_spec.md) | Current stage and authoritative decisions (this file, §7). |
| [dsm_visual_foundations.md](dsm_visual_foundations.md) | Approved native-first direction/accepted role-specific decisions; global tokens remain candidate. |
| [component_audit_agent.md](component_audit_agent.md) | Reusable procedure only for new/changed components; accepted batch not reopened. |
| [component_planning_revision.md](component_planning_revision.md) | Component inventory and approval, reference only. |
| [component_traceability_audit.md](component_traceability_audit.md) | Historical traceability evidence; see latest runtime report for current stage. |
| [screen_assembly_agent.md](screen_assembly_agent.md) | Reusable assembly and stateful verification method. |
| [Component regression board](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=400-2576) | 32-case pilot result and designer batch approval recorded in planning/assembly artifacts. |
| [Page 5 Mid-fi](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=359-2240) / [Present from populated Home](https://www.figma.com/proto/YcVzE9P7os6EhJSCguSnkG/?node-id=359-2343&starting-point-node-id=359%3A2343) | Targeted mock provider regression passed; remaining branches and visual verification pending (see §7). |

---

## 9. Corrections Log

Historical checkpoints below are evidence of the stage then, not current approval gates. The current stage is in §7.

**2026-12-29 — Stale status, conflicting approval rules, and false runtime pass**

*What went wrong.* The design spec still blocked assembly after the designer approved the component regression. Separate files mixed draft tokens, old checkpoints and current rules. Structural interaction counts did not detect missing recognizable provider handoff or Home amounts that stayed unchanged after cancellation.

*What was changed.* The project reading order lives in [README](README.md#dsm-project--start-here-2026-12-29) and the reusable execution contract in [AGENTS.md](AGENTS.md), the current approval and first Coding slice live in §7, and historical evidence remains in the existing artifacts. Draft global tokens are still draft. The Figma focused runtime pass is separately recorded; Coding tests are not yet run.

*Rule and pass/fail criterion.* Read the current source-of-truth before acting; no repeated scope approval inside an authorized batch. Prove the scenario in the actual running entry point, including confirmation, abort, shared-state updates and historical spending. All C01–C05 must pass for the bounded Coding slice; untested is not passed. Update the single current source and link evidence instead of creating a duplicate rules file.

---

**2026-12-25 — Outdated feature introduced**

*What went wrong.*
The AI introduced a previously discarded AI
recommendation feature into the design spec.

*What was changed.*
Removed the feature from the approved product scope.

*Rule that prevents recurrence.*
Prioritise the latest designer-approved decisions
over historical project information. Flag conflicting
requirements for human confirmation before proceeding.

**2026-12-25 — Overbroad card height constraint**

*What went wrong.*
The original uniform card-height rule incorrectly treated a fixed
transaction row and a content-adaptive summary card as equivalent.
Low-fi numerical measurements were also at risk of being mistaken
for approved visual tokens.

*What was changed.*
Distinguished consistent TransactionRow height from UpcomingCard
Hug Contents behaviour and linked the draft visual foundations.

*Rule that prevents recurrence.*
Confirm component roles, layout behaviour, design stage and approval
status before enforcing a rule. Test draft values without treating
observed low-fi measurements as locked specifications.

---

**2026-12-26 — Batch scope and approval granularity**

*What went wrong.* The agent treated the approved pilot as the starting point for repeated small approvals rather than implementing all independent in-scope families in the authorised batch.

*What was changed.* Agent v0.5 authorises internal execution in groups while requiring a single consolidated final acceptance. Existing home masters and Page 2 are preserved. Native-first assets remain remote library instances, not new local copies.

*Rule that prevents recurrence.* Read the repository before execution, establish and classify the full inventory, complete all independent work, surface only unresolved decisions, and report actual artifacts and limitations at one acceptance gate. The designer remains the decision-maker.

### 2026-12-26 — Remaining batch evidence (pending human acceptance)

| Family | Disposition / evidence |
|---|---|
| SectionHeader, TransactionRow, UpcomingCard, MetricCard | Reuse accepted home batch; not rebuilt. |
| SubscriptionTile, SubscriptionIdentity, EmptyState, CategoryBarRow | New candidate masters and Light/Dark review. Existing semantic variables and text styles reused; 22/28 page-title style added. Logos remain placeholder swap instances. |
| SpendingChart | Monthly comparison composition separate from home time-series; chart samples reflect existing prototype values, not live data. Category bar slot scales proportionally; automatic numeric-to-geometry binding and MetricCard integration unverified. |
| Button, IconButton, TopBar, TabBar, ListRow, TextField, DatePicker, Keyboard, StatusBar, HomeIndicator, SystemReminder | Actual iOS/iPadOS 26 remote library instances on native review board; native source dimensions preserved. DSM navigation labels/icons and production interactions not yet wired. Notification text fit requires review. |
| ChoiceRow, SelectableItem | Native Row instances with verified nested checkmark true/false; final content mapping/interaction pending. |
| ScanProgress | Native progress indicator with DSM copy and cancel control composition; not running or interactive. |
| AmountField | Native TextField candidate; currency selector, format and behavior not integrated. |
| SearchField, Sheet | Imported sidebar search and inspector examples explicitly labelled references only; matching phone search and bottom-sheet implementation unresolved. |
| Light/Dark | Custom candidates rendered in both DSM modes; native Colors Dark mode applied to subset and rendered; no blanket contrast or Dynamic Type compliance claim. |

**Actual isolated responsive tests**: at grid widths 362/350/335 pt, Apple Music and Netflix tiles measure 175/169/161.5 pt wide respectively; both stay 112 pt tall with 15 pt type and one-line title. Extreme synthetic English service name wraps to 4 lines (80 pt text height), tile 160 pt versus neighbour 112 pt at 362 and 335 pt. Equal-height/single-line/readability conflict remains pending; do not silently shrink, truncate, or enforce new height values. Category bar sample ratio 68/108 remained approximately 0.62963 when width changed 330 → 318 → 303 pt (measured). Normal secondary label contrast, dark chart differentiation, notification clipping, full localization and Dynamic Type remain unverified or at risk. No screen assembly, real-device implementation, or production acceptance claimed.

---

**2026-12-26 — Notification collapsed overflow and appearance correction**

*What went wrong.* The imported collapsed notification used fixed 17.5 pt
body height for a two-line localized 15 pt message, with 0 pt title/body
gap, producing out-of-card overflow. Native Light preview also rendered
white titles/body on a white surface and its timestamp used LINEAR_DODGE,
making it invisible. Agent delivered a board without resolving these
ordinary visible errors.

*What was changed.* Designer manually adjusted the Dark review instance
([351:1422](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=351-1422)).
Agent measured the resulting 8 pt title/body gap, two-line 36 pt body
(15 pt text, 18 pt line height), 85.5 pt total height, 12 pt vertical and
14 pt horizontal padding, and 10 pt icon/content gap. The equivalent
layout adjustment was propagated to the Light review instance
([351:757](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=351-757)).
Light title/body use DSM primary label; Light timestamp blend set NORMAL;
Dark timestamp readability improved. Both review screenshots now show
all sample content, including time. Remote library master not changed.
Body width 309.67 pt exceeds the 241.67 pt title/description stack but
fits the enclosing 309.67 pt content area and is below the sibling time;
current sample visually fits, structural intent/long localization and
Dynamic Type remain unverified. 8 pt gap is observed designer-edited
candidate, not a new universal notification token.

*Rule that prevents recurrence.* Agent v0.6 requires actual populated-instance
visual and geometry preflight in both modes; direct node links for each
master; no missing or clipped text or unsupported pass claims.
Pending human batch acceptance.

---

**2026-12-26 — Mid-fi assembly batch 01 and populated text rendering**

*What went wrong.* On the assembled Library and Monthly Report screens,
some service/category labels and corresponding amounts were missing from
the rendered image even though the instance text properties were populated.
Component metadata alone did not establish visual correctness.

*What was changed.* Created an independent [Page 5 assembly review](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=359-2240)
for all 75 original screen states in 9 groups. Source Page 2 and Page 3
masters were preserved. Applied 1,462 initial paint bindings and 69
component substitutions across 35 screens. Loaded the relevant fonts and
refreshed populated text overrides; Library and Monthly Report screenshots
now visibly display the previously missing labels. Inspected representative
Home, Library, Detail, Report, and Lock screen renders; initial direct-child
bounds check found no out-of-screen children across all 75 frames.

*Rule that prevents recurrence.* [Screen Assembly Agent](screen_assembly_agent.md)
requires source-to-target mapping, populated rendered text checks (not
metadata alone), native component reuse, visual regression, and explicit
distinction between baseline styling, complete assembly and validated
prototype. No need for separate approval for routine fixes within an
authorised batch.

*Status.* In progress, not accepted. Remaining inherited controls,
typography/spacing normalization, localization, full Light/Dark application,
nested overflow, source content consistency and prototype link regression
remain open. The empty Home source has contradictory subscription/payment
counts; no product data change made. Full mapping and evidence are in
the Screen Assembly Agent.

---

**2026-12-26 — Designer rejects current Mid-fi quality; traceability gate**

*What went wrong.* Inherited and newly composed screen regions did not consistently trace back to the planning matrix: subscription detail information groups were not explicitly planned as compositions, plus controls clipped, a scroll spacer rendered, destructive actions had redundant white wrappers, typography weight conflicted between Page 3 and the repository, and several original click targets were lost or still linked to Low-fi. The designer also explicitly requested removing the middle dot from provider cancellation titles and no unintended page jumps.

*What was changed before pause.* Targeted Page 5 visual fixes: 3 Home header offsets and scroll spacer paints, 3 library plus layouts, 2 history gaps, 15 cancel wrappers; native row/metric/tile click recovery and tab hover checks. 63 tab targets read back with hover; actual live prototype and full dark mode not verified. Empty Home preview changed to zero values and empty-specific count unbound, pending designer review. Hover preview variables reset false. Page 2 and Page 3 remain intact. These repairs are not acceptance.

*New audit evidence.* [Component Traceability Audit](component_traceability_audit.md) inventories all 75 pairs. 22 target frames named 订阅信息 (detail/form/history contexts), 42 title-weight differences, 40 screens with no identified non-system component instance reuse in the limited inventory. 11 screens have reduced non-hover interaction occurrence counts; 45 direct old-page destinations across 17 screens. Conditional details, visual parity and full behavior remain to be audited. Do not infer perfect mapping from total counts.

*Rule that prevents recurrence.* [Screen Assembly Agent v0.2](screen_assembly_agent.md) now blocks assembly until source → Planning → target traceability, typography conflict, visibility/interaction parity and component coverage are reconciled and accepted. Do not add new components/screens or restyle globally while blocked; no new product behavior. The designer retains final decisions.

---

## Original discovery workflow (reuse for a new problem, not the current Coding gate)

1. **Start with Sections 1 through 4.** Vision, audience, principles, scope. Before formal component building or audit, also read the latest [DSM Visual Foundations](dsm_visual_foundations.md) and distinguish proposed values from approved requirements.
2. **Run the competitive research agent.** It populates Section 5 with distilled hypotheses.
3. **Run the user modeling agent.** It populates Section 2 with archetypes and adjacent audiences.
4. **Run the concept validation agent.** It populates Section 7 with the pre-build decision queue.
5. **Update Sections 6, 8 and 9 continuously.** Open questions, artifacts inventory and corrections log evolve throughout the workflow.

The spec is a living document. Every workflow run updates it. The header version bumps when material changes happen (new section content, locked decisions, scope shifts). Treat the spec as the source of truth and the artifacts as the supporting evidence.
