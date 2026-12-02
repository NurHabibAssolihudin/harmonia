# Foundations

This is decision guidance. It establishes no final visual profile.

## Typography

Use the project's type families and roles. Select hierarchy by reading order and content importance. Check long headings, localization, fallback fonts, zoom, and narrow viewports in the actual artifact. For a new identity, explain how proposed type choices serve the audience and content before adopting values.

## Color

Resolve semantic roles such as text, surface, action, warning, and error from project tokens. Inspect contrast on the actual adjacent background and each relevant state. Color can reinforce meaning alongside labels, symbols, or structure. An attractive palette alone provides no evidence of accessible state communication.

## Spacing

Use spacing to express content relationships and reading order. Distinguish internal padding from external separation. Resolve spacing from the active project scale and inspect its contextual effect.

When a project has no spacing scale, a 4 px base may be proposed as one candidate. Select it against platform, content, and product constraints. Existing compatible scales remain authoritative.

For spacing-system work, identify relevant spacing roles and map them to the project's token source. Examples include control padding, label-to-input separation, field grouping, and section separation. Small local changes can use suitable existing tokens directly without creating a new role map. Keep concrete values in their owning token source.

For affected spacing relationships, inspect effective distances and relevant layout states. Container gap, child margins, padding, and layout behavior can combine into unexpected distances even when declared values reference valid tokens. Select wrapping, long-label, error, viewport, and zoom checks according to the change. Use rendered evidence for grouping judgments and the project accessibility target for interactive-size checks. Padding alone cannot establish an adequate interactive target size. Report unavailable rendered checks as NOT_EVALUATED.

The margin/padding explanation and scale concept draw on SRC-001 below. Treating 4 px as an optional proposal, defining semantic roles, and selecting implementation checks are owner-approved Harmonia integration decisions. They do not establish measured improvements in user or model outcomes.

## Radius and elevation

Radius and elevation express surface relationships and identity. Evaluate whether a border, spacing, or background already establishes the required grouping before adding shadows.

## SPC-001 — Use the active spacing scale

- **Severity** SHOULD
- **Scope** Layout and component spacing
- **Applicability** A project spacing scale exists and governs the affected surface
- **Rule** Resolve spacing from that scale, or document a contextual deviation.
- **Rationale** Shared scales make relationships predictable and revisions manageable.
- **Exceptions** Optical corrections, platform constraints, or measured content fit with a stated reason.
- **Validation** Inspect computed spacing or resolved component metadata against active tokens. Source aliases alone do not prove runtime resolution.
- **Good** A form gap references the project's existing spacing token.
- **Bad** Similar adjacent form groups use unrelated values without explanation.
- **Provenance** Existing Harmonia policy preserved under owner-approved K-001 on December 2, 2026. SRC-001 supplements its explanatory context. Its statement, scope, severity, and exceptions are retained.

## SPC-002 — Make grouping perceptible through spacing

- **Severity** SHOULD
- **Scope** Content groups and form sections
- **Applicability** Whitespace communicates grouping among adjacent content groups or form sections
- **Rule** When whitespace communicates grouping, spacing should make intended within-group associations and between-group boundaries perceptible.
- **Rationale** Perceptible grouping helps users associate content with its relevant task or control.
- **Exceptions** Compact tables, aligned comparison layouts, or established project patterns may communicate grouping through shared structure, labels, separators, or surfaces. Explain the alternative cue and inspect it in context.
- **Validation** Identify intended groups from task semantics, inspect a rendering at supported viewports, and measure actual within-group and between-group gaps where relevant. Assess whether boundaries are understandable. A numeric difference alone cannot prove perceptual grouping.
- **Good** A form keeps each label close to its input and gives independent sections a clearly perceptible boundary using project tokens.
- **Bad** An input appears closer to the next field's label than its own, creating ambiguous association.
- **Related rules** SPC-001, HIE-001 in composition.md
- **Provenance** SRC-001 supplies the spacing/hierarchy starting point. The scoped recommendation, SHOULD severity, exceptions, and evidence method are Harmonia integration decisions approved as K-004 on December 2, 2026.

## Sources

SRC-001 is Bryson M., “Principles of Spacing in UI Design: A Beginner’s Guide to the 4-Point Spacing System,” UX Planet, published July 17, 2024, accessed December 2, 2026. Relevant sections are the spacing definition, scale setup, margins/padding, hierarchy, and practical examples. The text was accessible. Embedded illustration pixels were unavailable in the extracted article view and have not been visually verified. This is practitioner guidance with no controlled study presented in the accessible text. Integration decisions and limitations are recorded in the repository's source log. [Original article](https://uxplanet.org/principles-of-spacing-in-ui-design-a-beginners-guide-to-the-4-point-spacing-system-6e88233b527a)
