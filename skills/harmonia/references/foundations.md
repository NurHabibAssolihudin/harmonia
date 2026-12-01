# Foundations

This is decision guidance. It establishes no final visual profile.

## Typography

Use the project's type families and roles. Select hierarchy by reading order and content importance. Check long headings, localization, fallback fonts, zoom, and narrow viewports in the actual artifact. For a new identity, explain how proposed type choices serve the audience and content before adopting values.

## Color

Resolve semantic roles such as text, surface, action, warning, and error from project tokens. Inspect contrast on the actual adjacent background and each relevant state. Color can reinforce meaning alongside labels, symbols, or structure. An attractive palette alone provides no evidence of accessible state communication.

## Spacing, radius, elevation

Use active project scales and explain one-off values by context. Group related content with proximity and separate independent tasks. Radius and elevation express surface relationships and identity. Evaluate whether a border, spacing, or background already establishes the required grouping before adding shadows.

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
