# Design Spec and Agents

A starter kit for building agentic AI workflows in product design. Developed as part of the IxDF Master Class taught by Rafael Hernandez — *How to Build Agentic AI Workflows for Product Design*.

---

## Start a new project — reusable inheritance kit

Copy **only these seven files** into the new project's repository. Keep `AGENTS.md` at its root. The three original research agents remain unchanged; the component and assembly agents now contain generic methods only.

| Inherit | Role |
|---|---|
| [AGENTS.md](AGENTS.md) | Shared reading order, scope, batching, evidence, acceptance, correction and coding-handoff rules. |
| [Design Spec Template](design_spec_template.md) | Initialize the new product's own requirements, visual foundations, state and acceptance criteria. |
| [Competitive Analysis Agent](competitive_analysis_agent.md) | Evidence-based competitor hypotheses. |
| [User Modeling Agent](user_modeling_agent.md) | Hypothesized users and real research plan. |
| [Concept Validation Agent](concept_validation_agent.md) | Concept risks and decisions before build. |
| [Component Audit Agent](component_audit_agent.md) | Source-driven component planning, reuse, visual/structural audit and regression. |
| [Screen Assembly Agent](screen_assembly_agent.md) | Source-to-target assembly, actual runtime verification and coding handoff. |

New projects inherit the rules, not the old product's Figma IDs, product content, design values, decisions, evidence or approvals. Start by copying the spec template into a new project spec and filling Sections 1–4, current stage and artifact references. Run the agents appropriate to that stage. For tools without automatic AGENTS.md loading, use this instruction once: **Read AGENTS.md and the active project Design Spec. Execute only the authorized current stage using its acceptance criteria.**

## DSM project — start here (2026-12-29)

DSM is a worked project kept separately from the reusable kit. Start with [DSM Design Spec §7](dsm_design_spec.md#7-pre-build-decision-queue-and-coding-handoff) for its bounded Coding slice. Do not copy these four project files into a new product.

| Project artifact | Role |
|---|---|
| [DSM Design Spec](dsm_design_spec.md) | Product scope, decisions, current stage, Coding criteria and corrections. |
| [Visual Foundations](dsm_visual_foundations.md) | DSM-specific approved values and draft candidates. |
| [Component Planning Revision](component_planning_revision.md) | DSM inventory, role mapping, historical approval and pilot evidence. |
| [Component Traceability Audit](component_traceability_audit.md) | DSM historical and runtime evidence, including [screen assembly regression](component_traceability_audit.md#runtime-cancellation-regression--2026-12-28-v010). |

### Agent execution contract (DSM)

The shared [AGENTS.md](AGENTS.md) governs execution; the DSM spec governs the project. Historical checks are not new prerequisites. The component pilot remains accepted, the focused Figma cancellation regression passed, and the Coding tests have not run. For new or changed components use the generic Component Audit Agent; for assembly and runtime checks use the generic Screen Assembly Agent.

---

## What this is

Most designers use AI by prompting. This kit teaches you to design workflows.

The difference: a workflow has memory. It has principles. It has a persistent document that every AI session and every agent reads before doing anything. The output compounds across sessions. The system gets smarter with every run.

The original kit provides a design spec and three research agents. The extended kit adds a shared agent contract, component audit and screen assembly.

---

## What is in this repo

### `design_spec_template.md`
The foundation. A tool-agnostic planning document written in plain language, structured for both human readability and AI context. Nine sections covering vision, audience, principles, scope, competitive landscape, open questions, artifacts and a corrections log.

Write Sections 1–4 first — vision, audience, principles, scope. These are the foundation and should exist before any agent runs. The remaining sections are populated by agents and updated continuously as the project moves.

**The corrections log (Section 9) is the most important section.** It is the mechanism that makes the system improve over time. Every time an agent gets something wrong, you log the fix. Future sessions read that log and check the prevention criterion before acceptance.

### `competitive_analysis_agent.md`
A first-pass competitive analysis agent. It reads your design spec, derives analysis dimensions from your design principles, proposes a competitive set for your approval, then produces hypotheses — not conclusions — grounded in what is observable.

Every output is labeled as a hypothesis with a validation method. The agent refuses to produce feature matrices or confidence-dressed-as-fact analysis.

Run this after Sections 1–4 of the spec exist.

### `user_modeling_agent.md`
A directional user modeling agent. It generates primary archetypes for the audience defined in your spec, surfaces adjacent audiences worth considering, and produces a research plan you can actually run with real users.

This agent does not simulate users or generate user quotes. It models hypothesized behavior and motivation, then tells you exactly how to validate each hypothesis with real people. The research plan is the artifact that earns this agent's place in the workflow.

Run this after the competitive research agent has produced its synthesis.

### `concept_validation_agent.md`
A pre-research concept validation agent. It reads everything the workflow has produced — spec, competitive analysis, user modeling — and evaluates whether the design decisions cohere against criteria it derives from the spec's own purpose and principles.

It tells you what the workflow already supports, what is at risk and what only real users can answer. The handoff to user research is explicit. The designer decision queue surfaces what you still owe yourself before build begins.

Run this after both the competitive research and user modeling agents have run.

### `IxDF_Agentic_Workflows_Design_Spec_Agents.zip`
Original IxDF packaged download (historical starter; it does not contain the updated inheritance kit). Use the seven live Markdown files listed above for new projects.

---

## How to use this kit

1. Copy the seven inheritance files and initialize the active project spec. A project-specific spec and supporting artifacts are created as needed, not inherited from DSM.
2. Run discovery agents if the current project needs discovery. Validate hypotheses with real users.
3. From approved source designs, use the component agent for planning and verification, then assembly agent for mid-fi and actual user-flow checks.
4. Code a bounded slice against the accepted design and spec's current acceptance criteria. Run tests and report observed outcomes.
5. Update the project spec and the existing evidence. Generalize a correction into the relevant reusable rule only when it applies beyond this project.

---

## The four-component agent anatomy

Every agent in this kit follows the same structure. When you modify them or write your own, use this as the skeleton:

| Component | What it does |
|---|---|
| **Purpose** | One paragraph. What job does this agent do, and why does it exist in the workflow? |
| **Scope** | What the agent covers, what it deliberately does not touch, and what it refuses to produce. |
| **Instructions** | Step-by-step logic. The agent follows these in order. Each step either reads something, produces something or asks the designer a question. |
| **Output format** | Exactly what the agent returns — structure, length, tone. Removes ambiguity about what a successful run looks like. |

---

## Design principles this kit is built on

These are not rules for using the kit. They are the principles baked into how the kit was designed. They are worth knowing.

**The design spec is the system.** Prompts are instructions. A design spec is a system. One persists. The other resets.

**Plan before you execute.** The first prompt should ask AI to help you plan the work, not do it. The plan reveals the bottlenecks. The bottlenecks tell you where human judgment is required.

**Research outputs are hypotheses until validated.** Component and assembly agents distinguish measured or observed evidence from hypotheses, draft decisions and untested states. Confidence dressed as fact is a liability in design work.

**Human judgment is the product.** AI handles the volume. You handle what it means. The workflow is only as good as the principles you put into the spec.

---

## Context

This kit was built and demonstrated live during IxDF Master Class #2. The RSS feed aggregator walkthrough — competitive research, user modeling and concept validation run end-to-end using these exact files — is the reference implementation.

The design spec format is adapted from [Kiro's steering file pattern](https://kiro.dev), a structured approach to persistent agent context developed for software engineering workflows and applied here to product design.

---

## License

MIT. Use it, modify it, build on it. If you improve the agent files in ways that would help other designers, consider contributing back.
