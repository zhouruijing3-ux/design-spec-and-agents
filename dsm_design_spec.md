# DSM — Digital Subscription Management

**Version.** v0.7 (2026-12-26)
**Status.** Draft — Mid-fi assembly blocked pending Component Traceability Audit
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

## 7. Pre-build Decision Queue

Pending concept validation.

---

## 8. Artifacts

| Artifact | Status |
|---|---|
| dsm_design_spec.md | Draft v0.5 |
| [dsm_visual_foundations.md](dsm_visual_foundations.md) | Draft v0.3; home appearance decision recorded |
| [component_audit_agent.md](component_audit_agent.md) | Updated v0.6; mandatory populated-instance visual and geometry preflight |
| Component audit report | Home batch accepted; [Remaining masters](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=350-335), [appearance review](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=350-369), [native asset candidates](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=351-411); pending final acceptance |
| Regression check report | [Home batch review](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=341-169); [remaining component layout evidence](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=351-1081); unresolved tests below |

---

## 9. Corrections Log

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

## How to use this template

1. **Start with Sections 1 through 4.** Vision, audience, principles, scope. Before formal component building or audit, also read the latest [DSM Visual Foundations](dsm_visual_foundations.md) and distinguish proposed values from approved requirements.
2. **Run the competitive research agent.** It populates Section 5 with distilled hypotheses.
3. **Run the user modeling agent.** It populates Section 2 with archetypes and adjacent audiences.
4. **Run the concept validation agent.** It populates Section 7 with the pre-build decision queue.
5. **Update Sections 6, 8 and 9 continuously.** Open questions, artifacts inventory and corrections log evolve throughout the workflow.

The spec is a living document. Every workflow run updates it. The header version bumps when material changes happen (new section content, locked decisions, scope shifts). Treat the spec as the source of truth and the artifacts as the supporting evidence.
