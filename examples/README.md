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
