# Run record template

This file defines fields for a future run. It contains no evaluation result. Save completed records under a new run-specific filename.

## Identification and controls

Record run ID, date, case ID, arm, exact model version and configuration, host, repository revision, skill revision or working-tree digest, fixture revision, active token source and profile, full prompt, tools and permissions, other active instructions, viewport/state matrix, and iteration or time budget. Include baseline isolation and any differing conditions.

## Observability

Record references loaded when observable, instrumentation source, input or loaded-content tokens when available, elapsed time, retries, output artifact locations and revisions, screenshot paths, interaction traces, and evaluator identity. Explicitly label unknown instrumentation.

## Findings

For each rule or external requirement, record artifact location, applicability, evidence class, method, observed evidence, expectation, severity, status, and exception. Use the [finding contract](../../skills/harmonia/references/validation.md).

## Outcome

Record critical-gate results, unresolved mandatory failures, dimension scores and evidence, applicable and evaluated weights, quality score and coverage, activation decision, context observations, limitations, and reviewer disagreement. Mark the run unsuccessful, undetermined, or successful based on the rubric's gates. Comparisons identify matched run IDs and support only conclusions warranted by their artifacts and conditions.
