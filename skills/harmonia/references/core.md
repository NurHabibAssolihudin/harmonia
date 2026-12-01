# Core principles and conflict resolution

These principles guide reasoning. Numbered policy records below carry normative obligations. Favor a clear user task, perceptible hierarchy, meaningful grouping, consistent behavior, accessible interaction, and information architecture suited to the audience. Visual personality may vary across products.

## Precedence

Host instructions and authorization boundaries govern execution. Within the design task, resolve competing constraints in this order where applicable.

1. Applicable safety, accessibility, and mandatory external requirements.
2. Functional and explicit user requirements.
3. Existing project constraints and design system.
4. Applicable mandatory Harmonia policies.
5. Product visual identity.
6. Recommended Harmonia policies.
7. Aesthetic preferences.

Accessibility requirements need an identified target such as the project's adopted standard. Harmonia does not independently determine legal obligations. A lower-priority aesthetic preference cannot silently erase a functional requirement. When requirements conflict, identify both, establish their scope and source, and propose the smallest workable adjustment. If a consequential choice remains unresolved, ask the owner. Never silently discard the user request.

For equal-priority policies, prefer the more specific applicable scope. If both still conflict, record the conflict and seek a decision. Record an exception with rule ID, affected artifact, reason, authorizing requirement or owner decision, compensating measure, and recheck condition. A claimed exception does not turn a failed requirement into a pass.

## PRI-001 — Evidence for mandatory findings

- **Severity** MUST
- **Scope** All Harmonia design tasks
- **Applicability** A mandatory requirement or applicable mandatory policy is assessed
- **Rule** Associate the assessment with the requirement source, artifact, method, and observed evidence. Report missing evidence as NOT_EVALUATED.
- **Rationale** Completion claims need a traceable basis.
- **Exceptions** None. Unavailable evidence is represented by status.
- **Validation** Inspect the finding record and its evidence for the claimed property.
- **Good** Keyboard focus assessed in the rendered dialog with an observed tab sequence.
- **Bad** Keyboard focus marked PASS after reading only a screenshot.
- **Related rules** BTN-001 in components.md
