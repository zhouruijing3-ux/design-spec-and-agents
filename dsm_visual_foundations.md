# DSM — Visual Foundations

**Version:** v0.4 (2026-12-29; status and precedence only)
**Status:** Native-first direction and accepted role-specific decisions retained; global token values remain draft, pending explicit approval. Read [current status and precedence](dsm_design_spec.md#7-pre-build-decision-queue-and-coding-handoff).
**Platform:** iOS
**Owner:** Bernie Zhou
**Approach:** iOS Native-first

---

## 1. Visual Direction

- Follow Apple Human Interface Guidelines.
- Prioritise native iOS components and text styles.
- Maintain a clear visual hierarchy.
- Support system Light and Dark appearances.
- Avoid unnecessary custom styling.
- Preserve the approved DSM product structure.

---

## 2. Screen and Layout

All dimensions use logical iOS points.

### Reference Device

- Screen width: 402
- Screen height: 874
- Reference top safe area: 62
- Reference bottom safe area: 34

### DSM Layout Tokens

- Page margin: 20
- Reference content width: 362
- Section spacing: 24
- Group spacing: 16
- Component spacing: 12
- Inline spacing: 8
- Compact spacing: 4

Device dimensions and safe areas must adapt
to the actual device in production.

---

## 3. Typography

### Font Family

- Latin: SF Pro
- Chinese: Native iOS system CJK font
- Figma Chinese fallback: Noto Sans SC

### Native iOS Typography Scale

Default Dynamic Type category: Large.

| Style | Size | Line Height | Default Weight |
|---|---|---|---|
| Large Title | 34 | 41 | Regular |
| Title 1 | 28 | 34 | Regular |
| Title 2 | 22 | 28 | Regular |
| Title 3 | 20 | 25 | Regular |
| Headline | 17 | 22 | Semibold |
| Body | 17 | 22 | Regular |
| Callout | 16 | 21 | Regular |
| Subhead | 15 | 20 | Regular |
| Footnote | 13 | 18 | Regular |
| Caption 1 | 12 | 16 | Regular |
| Caption 2 | 11 | 13 | Regular |

### DSM Semantic Typography

Candidate scale, not global approval. Page 3 planning uses 22/28 Medium for page titles and 17/22 Medium for detail/form navigation; the Bold/Semibold proposals below conflict and remain unresolved. Preserve approved reference-specific styles; do not enforce a blanket change. The [planning reconciliation](component_planning_revision.md#2-b--typography-reconciliation-proposal-approval-required) preserves the proposal and evidence.

| Token | Size | Line Height | Weight |
|---|---|---|---|
| text.largeTitle | 34 | 41 | Bold |
| text.pageTitle | 22 | 28 | Bold |
| text.navigation | 17 | 22 | Semibold |
| text.sectionTitle | 17 | 22 | Semibold |
| text.cardTitle | 17 | 22 | Semibold |
| text.body | 17 | 22 | Regular |
| text.serviceName | 15 | 20 | Regular |
| text.secondary | 15 | 20 | Regular |
| text.date | 13 | 18 | Regular |
| text.caption | 12 | 16 | Regular |
| text.metadata | 11 | 13 | Regular |
| text.amount.primary | 34 | 41 | Bold |
| text.amount.secondary | 17 | 22 | Semibold |
| text.button | 17 | 22 | Semibold |

### Typography Rules

- Support native Dynamic Type.
- Use tabular numerals for aligned financial values.
- Apply 15 pt as the default subscription name size.
- Maintain consistent typography across instances.
- Do not arbitrarily reduce font size to fit content.
- Do not use metadata styles for primary information.
- Test multilingual and long subscription names.
- Prioritise readability and layout adaptation.

---

## 4. Color System

Use native iOS semantic colors.

Figma HEX values are approximate preview values,
not fixed production system colors.

| Token | Light | Dark |
|---|---|---|
| background.page | #F2F2F7 | #000000 |
| background.card | #FFFFFF | #1C1C1E |
| background.nested | #F2F2F7 | #2C2C2E |
| text.primary | #000000 | #FFFFFF |
| text.secondary | #3C3C4399 | #EBEBF599 |
| text.tertiary | #3C3C434D | #EBEBF54D |
| border.separator | #3C3C434A | #54545899 |
| action.primary | #007AFF | #0A84FF |
| status.success | #34C759 | #30D158 |
| status.warning | #FF9500 | #FF9F0A |
| status.destructive | #FF3B30 | #FF453A |

### Native Semantic Mapping

| Token | iOS System Color |
|---|---|
| background.page | systemGroupedBackground |
| background.card | secondarySystemGroupedBackground |
| background.nested | tertiarySystemGroupedBackground |
| text.primary | label |
| text.secondary | secondaryLabel |
| text.tertiary | tertiaryLabel |
| border.separator | separator |
| action.primary | systemBlue |
| status.success | systemGreen |
| status.warning | systemOrange |
| status.destructive | systemRed |

### Color Rules

**Designer decision (2026-12-25):** the Page 3 home component batch 11 and review board 12 are accepted. Use native iOS semantic colors for normal Light and Dark appearances. The Figma values represent approximate previews of UIKit semantic colors, not a fixed production palette.

- Production uses dynamic UIColor.label, UIColor.secondaryLabel, UIColor.systemGroupedBackground, UIColor.secondarySystemGroupedBackground, UIColor.separator and UIColor.systemGray, rather than hardcoded preview HEX. Follow system appearance and Increase Contrast settings.
- The normal Light/Dark previews remain unchanged. The home batch variable collection now also includes Light · Increase Contrast and Dark · Increase Contrast. For Figma only, the secondary text token aliases the primary label in the higher-contrast preview modes; this is a conservative accessibility approximation, not Apple's exact increased-contrast secondaryLabel value.
- Normal preview secondary text on a white card measures approximately 3.44:1; on a dark card approximately 5.95:1. The higher-contrast preview resolves secondary text to black on white (21:1) or white on #1C1C1E (about 17:1). Verify native system settings, actual backgrounds, and text contrast at development/design QA; do not claim full accessibility certification.
- Keep dates and amounts readable and avoid relying on color alone. Reuse the approved semantic mapping rather than inventing new per-component color values.


- Create Light and Dark variable modes.
- Use semantic variables throughout components.
- Support system appearance changes.
- Validate contrast in both appearances.
- Never communicate status through color alone.
- Avoid Liquid Glass on ordinary content cards.
- Use native adaptive navigation materials.

---

## 5. Spacing Scale

DSM project-specific spacing tokens.

| Token | Value |
|---|---|
| spacing.0 | 0 |
| spacing.1 | 4 |
| spacing.2 | 8 |
| spacing.3 | 12 |
| spacing.4 | 16 |
| spacing.5 | 20 |
| spacing.6 | 24 |
| spacing.7 | 32 |
| spacing.8 | 40 |
| spacing.9 | 48 |

Use spacing tokens consistently.

Native system components retain their
native spacing and padding specifications.

---

## 6. Corner Radius

DSM custom component radius tokens.

| Token | Value |
|---|---|
| radius.small | 8 |
| radius.medium | 12 |
| radius.large | 16 |
| radius.extraLarge | 20 |
| radius.pill | 999 |

### Default Applications

- Content card: 16
- Subscription tile: 16
- Custom input container: 12
- Small badge: 8
- Circular element: 50% of dimension

Native iOS controls retain native shapes.

---

## 7. Iconography

Prefer SF Symbols for system actions.

| Token | Value |
|---|---|
| icon.small | 16 |
| icon.standard | 20 |
| icon.navigation | 24 |
| icon.large | 32 |
| logo.transaction | 24 |
| logo.subscriptionTile | 40 |
| logo.subscriptionIdentity | 56 |

Recommended minimum interaction target: 44 x 44.

Native system icons and controls retain
their original sizing where appropriate.

---

## 8. Component Foundations

Custom component values are initial DSM defaults
and must pass layout stress testing.

### TransactionRow

- Default minimum height: 44
- Height consistency: Required within the same family
- Horizontal gap: 8
- Logo size: 24
- Service name: text.serviceName
- Amount: text.amount.secondary
- Date: text.date
- Entire row: Interactive when linked to details

### ListRow / ChoiceRow / SelectableItem

- Minimum height: 44
- Standard height: 52
- Horizontal padding: 16
- Vertical padding: 12
- Content gap: 8
- Multiline content: Adaptive height

### UpcomingCard

- Width: Fill Container
- Height: Hug Contents
- Padding: 16
- Internal gap: 8
- Corner radius: 16
- Transactions: Slot
- TransactionRow: Reusable instance

Card height adapts to the number of transactions.

### MetricCard

- Width: Fill Container
- Height: Hug Contents
- Padding: 16
- Internal gap: 8
- Corner radius: 16
- Title: text.cardTitle
- Amount: text.amount.primary

### SubscriptionTile

- Columns: 2
- Column gap: 12
- Reference width: 175
- Minimum height: 112
- Padding: 16
- Logo size: 40
- Corner radius: 16
- Name: text.serviceName

Tiles maintain consistent heights within
the same grid and text-size setting.

### SubscriptionIdentity

- Width: Fill Container
- Height: Hug Contents
- Logo size: 56
- Content gap: 8
- Title: text.pageTitle

### Native System Components

Prefer official iOS UI Kit components for:

- Button
- IconButton
- TopBar
- TabBar
- SearchField
- TextField
- AmountField
- Sheet
- DatePicker
- Keyboard
- StatusBar
- HomeIndicator
- SystemReminder

Preserve native dimensions, visual states,
interaction behaviour and safe-area handling.

Do not introduce custom dimensions unless
required and approved by the designer.

---

## 9. Content Overflow and Layout Robustness

### Design Requirements

- Maintain consistent component heights
  where structurally appropriate.
- Preserve complete subscription names on
  a single line at the reference layout
  where feasible.
- Maintain readable typography.
- Preserve approved component structure.

### Adaptation Rules

- Prefer layout adaptation over font shrinking.
- Use Fill Container for flexible content widths.
- Use Hug Contents for content-dependent heights.
- Use Fixed sizing only where justified.
- Do not allow unintended wrapping or clipping.
- Do not introduce truncation without approval.
- Do not treat low-fi dimensions as permanent tokens.
- Flag conflicts between fixed heights,
  complete names and accessibility requirements.
- Allow approved adaptive layouts for larger
  Dynamic Type settings.

### Responsive Layout — Component and Screen Checks

- Treat the 402 pt screen / 330 pt TransactionRow as the current reference, not as a fixed production width.
- At the reference width, available row width = screen width minus horizontal page margins (2 x 20 pt) and card padding (2 x 16 pt). Recalculate when an approved container changes.
- Keep the logo's visual size and approved spacing/padding tokens consistent; flexible containers and content use Fill, content-dependent heights use Hug, and only justified elements use Fixed.
- Resize the same test component's parent while holding content, typography and spacing constant. At each width inspect computed bounds, gaps, overlap, clipping, wrapping, alignment, and row-height consistency. Then combine long names and large amounts as a separate stress test.
- Reference: 330 pt row (402 pt screen). Planned comparison widths: 318 pt (390 pt screen) and 303 pt (375 pt screen), assuming identical margins/padding. 288 pt is an exploratory narrow-container stress case, not a committed device support minimum.
- Component-level responsive checks happen during component audit; whole-screen reflow, safe areas and real-device validation follow at screen assembly and development/design QA. Test text scaling separately at constant width; a title-only font increase does not establish full Dynamic Type support.
- Do not silently shrink type, reduce required spacing, hide content, choose truncation, or change height rules to achieve a pass. Document conflicts and ask the designer to approve the overflow/adaptation policy and supported width range.

### TransactionRow Regression Evidence — Candidate Only (2026-12-25)

Isolated Figma test board: https://www.figma.com/design/YcVzE9P7os6EhJSCguSnkG/?node-id=332-179

Candidate geometry: flexible row and right content, fixed 32 pt logo wrapper (24 pt visual logo + 4 pt on each side), 8 pt horizontal gap, 4 pt title-to-metadata vertical gap, amount/date Space Between. At 330 pt, right content width is 290 pt. Candidate title 15/20 Regular; amount 13/22 Semibold; date 13/18 Regular. The observed normal row height is 46 pt. These are row-specific test measurements, not final global token changes.

| Case | Condition | Observed result |
|---|---|---|
| 02–05 | 330 pt, 15/13 pt, short/long Chinese, long English and German | Single-line titles; height 46 pt; amounts and dates fit |
| 06 | 288 pt, long English and larger amount | Title wraps; height 66 pt; amount/date fit. Combined stress test, not an isolated width comparison. |
| 07 | 330 pt, title alone increased to 19 pt, short English | One line; height 50 pt |
| 08 | 330 pt, title alone increased to 19 pt, long English | Wraps; height 74 pt |
| 09 | 330 pt, 15/13 pt, synthetic extreme English name | Wraps; height 66 pt |

Full Dynamic Type, intermediate widths, wider screen layouts and production components remain unverified. Overflow policy and final row height/token acceptance remain pending human approval.

### Required Stress Tests

- Short and long subscription names.
- Chinese and English content.
- Additional languages and scripts.
- Large financial amounts.
- Different currency formats.
- Increased Dynamic Type settings.
- Narrower screen widths.
- Empty, single-item and multi-item content.
- Light and Dark modes.

Unresolved conflicts require human approval.

---

## 10. Accessibility

- Recommended minimum hit region: 44 x 44.
- Recommended default body text: 17 pt.
- Recommended minimum text size: 11 pt.
- Normal text contrast target: at least 4.5:1.
- Support Dynamic Type.
- Support Light and Dark appearances.
- Maintain meaningful accessibility labels.
- Do not communicate information through color alone.

---

## 11. Agent Audit Requirements

Before creating or modifying components:

1. Read the latest dsm_design_spec.md.
2. Read the latest dsm_visual_foundations.md.
3. Verify document versions and approval status.
4. Prioritise native iOS components and styles.
5. Check typography and design token bindings.
6. Check component structure and dependencies.
7. Perform layout robustness tests.
8. Report unresolved requirements.
9. Follow the [single-batch execution contract](README.md#agent-execution-contract-dsm). Request approval for material new decisions or work outside authorised scope, not each routine implementation fix. The accepted component batch stays closed.
10. Perform regression checks after approved changes.
11. Propose updates to the Corrections Log.

No low-fi value becomes an approved design
standard without human approval.

---

## 12. References

- Apple HIG — Typography
  https://developer.apple.com/design/human-interface-guidelines/typography

- Apple HIG — Layout
  https://developer.apple.com/design/human-interface-guidelines/layout

- Apple HIG — Color
  https://developer.apple.com/design/human-interface-guidelines/color

- Apple HIG — Dark Mode
  https://developer.apple.com/design/human-interface-guidelines/dark-mode

- Apple HIG — Labels
  https://developer.apple.com/design/human-interface-guidelines/labels

- UIKit UI element colors
  https://developer.apple.com/documentation/uikit/ui-element-colors

- Apple HIG — Accessibility
  https://developer.apple.com/design/human-interface-guidelines/accessibility

- Apple Design Resources
  https://developer.apple.com/design/resources/
