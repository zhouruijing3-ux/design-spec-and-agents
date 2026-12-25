# DSM — Digital Subscription Management

**Version.** v0.3 (2026-12-25)
**Status.** Draft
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
| dsm_design_spec.md | Draft v0.3 |
| [dsm_visual_foundations.md](dsm_visual_foundations.md) | Draft v0.3; home appearance decision recorded |
| [component_audit_agent.md](component_audit_agent.md) | Updated v0.4 |
| Component audit report | Home batch accepted; other families pending |
| Regression check report | [Home batch review](https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=341-169); remaining stress cases pending |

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

## How to use this template

1. **Start with Sections 1 through 4.** Vision, audience, principles, scope. Before formal component building or audit, also read the latest [DSM Visual Foundations](dsm_visual_foundations.md) and distinguish proposed values from approved requirements.
2. **Run the competitive research agent.** It populates Section 5 with distilled hypotheses.
3. **Run the user modeling agent.** It populates Section 2 with archetypes and adjacent audiences.
4. **Run the concept validation agent.** It populates Section 7 with the pre-build decision queue.
5. **Update Sections 6, 8 and 9 continuously.** Open questions, artifacts inventory and corrections log evolve throughout the workflow.

The spec is a living document. Every workflow run updates it. The header version bumps when material changes happen (new section content, locked decisions, scope shifts). Treat the spec as the source of truth and the artifacts as the supporting evidence.
