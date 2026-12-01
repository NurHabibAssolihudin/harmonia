# Composition and visual complexity

Start with the user's next decision, then choose reading order, alignment, grouping, and navigation. Choose placement near the content or task it affects, respecting established platform and project conventions. Examine the entire decision context before emphasizing a local control.

## Visual Complexity Budget

For each view, write a brief contextual assessment of audience expertise, task complexity, viewport, and frequently needed information. Inspect visual groups, competing focal points, nesting depth, dominant actions, information density, navigation complexity, decoration, and cognitive load. Identify which complexity serves the task and which can be removed or deferred.

A login view usually concentrates on credential entry and recovery. An operations workspace may need concurrent alerts, filters, and detailed data. Evaluate density against retrieval speed, comparison tasks, and error risk. Numeric limits require a view-specific reason, applicability, and exceptions. Use progressive disclosure only when users can still discover and complete their work.

## HIE-001 — Keep emphasis tied to the current task

- **Severity** SHOULD
- **Scope** Screens and bounded task regions
- **Applicability** Multiple elements compete for initial attention
- **Rule** Make visual emphasis support the most relevant user decision in that region.
- **Rationale** Attention should support task completion and situational awareness.
- **Exceptions** Urgent information may require priority over routine actions.
- **Validation** Inspect a rendering, identify competing focal points, and compare their prominence with the task and urgency. Human review may resolve ambiguous priorities.
- **Good** An overdue incident is prominent in a triage workspace.
- **Bad** A decorative promotion visually overwhelms the incident queue.
