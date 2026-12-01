# Component selection and actions

Select components by behavior and content relationships. Reuse project components with their supported states. Use cards for a meaningful bounded entity or task group. Examine repeated nesting for redundant containers and competing surface boundaries. Choose navigation around the user's information architecture and retain location and selected-state cues.

Forms need understandable labels, error recovery, submission feedback, and preserved input on recoverable failures. Feedback should identify the affected operation and offer the next useful action. Confirm destructive or consequential actions when required by the product's interaction model.

## BTN-001 — Primary action uniqueness

- **Severity** MUST
- **Scope** Action groups, form submissions, dialog footers
- **Applicability** Multiple actions share one immediate decision context
- **Rule** Give at most one action visually dominant primary treatment in that group.
- **Rationale** Competing dominant actions obscure the intended decision hierarchy.
- **Exceptions** Independent action groups serving distinct purposes. Define each group by task and content relationships, rather than by adding a wrapper solely to bypass the rule.
- **Validation** Identify groups from task context, inspect rendered emphasis and applicable states, then count dominant actions within each group. Metadata can count declared variants but cannot establish visual prominence alone.
- **Good** Save changes is primary and Cancel is secondary in the same footer.
- **Bad** Save changes and Cancel both receive equally dominant primary styling in that footer.
- **Related rules** HIE-001 in composition.md
