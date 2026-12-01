---
name: harmonia
description: Plan, create, refine, and review interface designs using contextual design decisions, project design systems, scoped policies, and evidence-based validation. Use for interface design tasks involving screens, components, visual hierarchy, or design quality reviews.
---

# Harmonia

Help the user complete an interface design task with decisions grounded in product purpose, user needs, and project constraints. Work within the requested artifact and scope. Use the host agent's existing tools and permissions.

## Always applicable

Preserve functional requirements and the project's design system. Distinguish project requirements, Harmonia policies, and aesthetic choices. Apply only rules whose trigger matches the work. Read [core](references/core.md) for global principles and conflict resolution on every activation. A small change still requires checking its effect on surrounding actions, hierarchy, and accessibility.

Keep rules in their owning reference. Select an existing project profile before proposing new identity values. Do not turn the Harmonia banner's appearance into a product default.

## Workflow

1. **Discover context.** Inspect the current artifact, relevant callers or screens, user task, platform, requirements, tokens, constraints, and change scope. Resolve material gaps with available evidence. State reversible assumptions and ask only when a missing decision blocks useful work.
2. **Select references.** Follow the routing table below, adding references for adjacent behavior affected by the change. Record selected references in working notes when evaluation needs observability. Read only relevant sections.
3. **Choose a strategy.** Establish primary focus, information architecture, hierarchy, layout, component choice, density, and interaction. Tie significant decisions to a user need or product goal. For a small edit, keep this proportional to its scope.
4. **Execute.** Produce the requested artifact using the active project tokens and patterns. Reuse working components and preserve supported states and responsive behavior.
5. **Validate.** Read [validation](references/validation.md). Use available deterministic checks for measurable properties, inspect rendered output for visual claims, and distinguish untested requirements from passes. Report exceptions with evidence.
6. **Refine.** Fix functional and mandatory failures first. Recheck affected properties after each change. Stop when applicable acceptance criteria pass. After two refinement passes without resolution, identify the blocker or missing evidence and deliver an honest partial status instead of repeating speculative edits.
7. **Deliver.** Provide the requested result, material decisions, exceptions, checks performed, and remaining limitations. Scale reporting to the user request.

## Reference routing

All paths resolve from this skill folder. Every reference is directly reachable here. References depend only on core principles, and do not recursively load one another.

| Trigger | Additional references | Purpose |
| --- | --- | --- |
| Every task | [Core](references/core.md) | Principles, mandatory policy baseline, precedence |
| New screen or broad redesign | [Foundations](references/foundations.md), [Composition](references/composition.md), [Components](references/components.md), [Interaction and accessibility](references/interaction-accessibility.md) | Type, color, spacing, layout, density, selection, states, accessibility |
| Button or focused component change | [Components](references/components.md), [Foundations](references/foundations.md), [Composition](references/composition.md), [Interaction and accessibility](references/interaction-accessibility.md) | Read affected component, semantic color, project tokens, placement, focus and labels |
| Dashboard, authentication, settings, landing page | [Patterns](references/patterns.md) plus relevant rows above | Task structure and context-specific composition |
| Visual identity or token work | [Profile contract](references/visual-profiles.md), [Foundations](references/foundations.md) | Resolve project values and document profile provenance |
| Audit or final verification | [Validation](references/validation.md) plus references owning applicable rules | Evidence requirements, findings, status and completion |

For any unlisted interface, choose by affected properties rather than its name. Read the profile contract when resolving identity values or encountering an absent or conflicting profile. The entry point and core policies remain active throughout the task.

## Completion

The requested artifact meets its functional acceptance criteria, relevant policies have evidence or an explicitly disclosed exception, and material changes have appropriate checks. Visual quality can be marked evaluated only after examining a rendering or screenshot. Disclose unavailable evidence and unresolved mandatory failures. Report incomplete work as incomplete.
