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

E03 also covers excess primary actions and visual hierarchy. E02 covers density and data presentation. Extend fixed fixtures for semantic-color and dense-settings failures after these initial cases are exercised. The table defines test designs, with no claimed execution results.
