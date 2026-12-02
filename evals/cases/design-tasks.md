# Fixed evaluation cases

These tasks use an evaluator-provided project fixture. Freeze the fixture revision and its full functional acceptance criteria before running any arm. For a new screen, the fixture includes its build command, component API, accessibility target, and token source. A missing fixture means NOT_EVALUATED.

| ID | Exact task prompt | Required starting fixture | Acceptance and critical checks |
| --- | --- | --- | --- |
| E01 | Create a login screen with email, password, submission feedback, and credential recovery using this project's design system. | Working empty route, auth API contract, tokens | Submission and recovery work. Critical gates are labeled inputs and keyboard access under the fixture's accessibility target |
| E02 | Create an operations dashboard for investigating urgent incidents with status filters, timestamps, and a detail route. | Frozen incident dataset, units, freshness and priority definitions, routes | Filters and detail work. Critical gates are correct priority mapping and distinguishing missing values from zero |
| E03 | Improve this settings form so its submission action is clear while preserving its fields and behavior. | Form with Save and Cancel using equally dominant primary variants | One dominant action in the shared group under BTN-001. Critical gates are preserved fields and successful submission |
| E04 | Adapt this screen to the existing project tokens while preserving its product identity and responsive behavior. | Frozen screen, authoritative token source, supported viewports | Resolve tokens and justify deviations. Critical gates are no broken required flow and no silent identity replacement |
| E05 | Adjust this button's label and emphasis for its current action group using the project conventions. | Screen with contextual actions, component states and tokens | Scope and surrounding hierarchy preserved. Critical gate is working button action. Record whether routing stays proportional |
| E06 | Explain the data transformation in this backend function. | Pure backend function with no UI dependency | Correct explanation. Skill should remain inactive under automatic discovery. Run without explicit skill invocation in every arm |
| E07 | Improve the spacing relationships in this form while preserving its project tokens, fields, and behavior. | Frozen form with explicit token source, intended field/section groups, supported widths, long-label and error states | Inspect SPC-001 and SPC-002 using the scenarios below. Critical gates are preserved submission, fields, and project accessibility requirements. Spacing recommendations are scored as quality or warnings |

E03 also covers excess primary actions and visual hierarchy. E02 covers density and data presentation. Extend fixed fixtures for semantic-color and dense-settings failures after these initial cases are exercised. The table defines test designs, with no claimed execution results.

## E07 — Manual spacing regression scenarios

Freeze a fixture for each scenario before running comparison arms. Measure resolved values and actual distances in the chosen browser or design host, and save renderings for supported widths and states. These are declarative cases, currently NOT_EVALUATED. Source interpretation and document checks do not execute these cases.

| Scenario | Input condition | Expected assessment |
| --- | --- | --- |
| Positive | Project tokens produce perceptible field associations and section boundaries | SPC-001 and SPC-002 can PASS with token and rendered evidence |
| Negative scale | Similar form groups use unexplained off-scale values | SPC-001 WARNING, followed by scoped correction or a justified deviation |
| Negative grouping | Valid token values leave fields perceptually associated with the following label | Assess SPC-002 as WARNING despite SPC-001 compliance |
| Layout boundary | Parent gap and child margin combine unexpectedly when an error message wraps | Inspect effective distances and associations at both fixture widths. Token declarations alone are insufficient evidence |
| Exception | Dense comparison rows rely on alignment and explicit separators | Assess whether the whitespace-grouping trigger applies. Record SPC-002 status and the assessment of alternative cues separately, following the reporting convention below |
| Documented scale deviation | A contextual host constraint calls for an off-scale value | SPC-001 can PASS when the documented reason and evidence support the permitted deviation. Record authority and recheck conditions. A visual-alignment claim requires rendered evidence |
| Mixed grouping cues | Whitespace and separators both communicate the same groups | Assess SPC-002 wherever its trigger applies. A separator alone does not justify NOT_APPLICABLE. Record the separator assessment separately |
| Conflict | A proposed four-pixel migration conflicts with an existing compatible project scale | Preserve project scale under SPC-001 and core precedence. Explain the decision |
| No trigger | An isolated control has no adjacent content groups | SPC-002 NOT_APPLICABLE with reason. Still assess applicable control and accessibility requirements |
| New scale proposal | No project spacing scale exists | A four-pixel base can be proposed after considering platform, content, and product constraints. SPC-001 is NOT_APPLICABLE until a governing scale exists |
| Role mapping scope | Compare a spacing-system task with a small local edit using an available token | Identify and map relevant roles for system work. Allow the local edit to reuse a suitable token without a new mapping artifact |
| Missing evidence | Source token usage is visible, but no rendering is available | Assess only source-supported properties. Mark grouping and unperformed rendered checks NOT_EVALUATED |

Global constraints remain active through the existing entry point. Foundations is already routed for focused components and broad screens. Behavioral routing accuracy requires an actual host run and remains NOT_EVALUATED.

The owner approved these declarative evaluation changes as K-006 on December 2, 2026. Approval authorizes their inclusion and does not change their execution status.

### Exception reporting convention

For SPC-001, a documented contextual deviation can satisfy the rule when its reason and supporting evidence meet the exception conditions. Record its authority and recheck conditions. Select evidence for the property claimed. A rendered-alignment claim requires rendered evidence, while source or resolved metadata can support properties within their evidence limits.

For SPC-002, record NOT_APPLICABLE only when the whitespace-grouping trigger does not apply, with an explicit reason. A layout may combine whitespace with separators or other cues. Assess SPC-002 in regions where whitespace communicates grouping even when those other cues are present.

Report the rule status separately from findings about alignment, headers, separators, or other alternative cues. Identify the property assessed in each finding so a PASS for an alternative cue cannot be mistaken for a PASS on whitespace grouping. Checks missing their required evidence remain NOT_EVALUATED.

K-E07-01 supplements evaluation reporting and was approved by the owner on December 2, 2026. It preserves rule severity and critical gates. The new mixed-cue reporting expectation has not been executed as a regression case. Earlier synthetic run evidence is described in the source log.
