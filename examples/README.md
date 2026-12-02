# Annotated examples

These examples teach interpretation. They are conceptual text fixtures and have no rendered quality score.

## One settings action group

Context is a submitted settings form with Save changes and Cancel in the same footer.

| Variant | Treatment | Assessment |
| --- | --- | --- |
| Good | Save changes uses the project's primary treatment. Cancel uses its secondary treatment | Gives the submission a clear priority under BTN-001 |
| Bad | Both actions use the same dominant primary treatment | Violates BTN-001 if rendering confirms both actions compete within the same decision context |
| Context-dependent | Independent forms each have their own primary action | Assess task groups independently. A screen-wide action count cannot establish a violation |

The owning rule is in [components](../skills/harmonia/references/components.md). Before treating an implementation as compliant, inspect its actual rendered prominence, labels, states, and keyboard operation. Future screenshot examples should include source provenance, viewport, state, and revision.

## Spacing relationships

These conceptual examples illustrate SPC-001 and SPC-002 in [foundations](../skills/harmonia/references/foundations.md). They are Harmonia-authored scenarios rather than reproductions of article illustrations.

| Variant | Situation | Review expectation |
| --- | --- | --- |
| Good | Labels remain associated with their fields, while independent sections have clear separation using project tokens | Inspect resolved values for SPC-001 and rendered grouping for SPC-002 |
| Bad | Every gap uses a valid token, but each input appears associated with the following field's label | Scale compliance does not resolve the grouping concern under SPC-002 |
| Exception | A dense comparison table uses consistent row alignment and separators to communicate groups | Record the alternative cue and inspect it before accepting the exception |
| Project constraint | An existing compatible scale uses values outside four-pixel multiples | Preserve project tokens and evaluate the relationships in context |
| Small local edit | An existing control needs a spacing adjustment and a suitable project token is available | Reuse the token directly. The system-work role-mapping recommendation does not require a new map for this edit |

Rendering and interaction evidence are still required to assess an actual implementation.
