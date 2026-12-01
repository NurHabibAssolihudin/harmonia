# Quality rubric

## Critical gates

Each case identifies critical functional and accessibility checks. Freeze any additional gates from project requirements before running. Any critical FAIL makes the run unsuccessful. Any critical NOT_EVALUATED makes its success undetermined. Report other mandatory policy failures separately even when they are outside critical gates. An aesthetic score never clears a critical failure.

## Quality dimensions

Rate visual hierarchy, composition, typography, color consistency, component relevance, accessibility, functional clarity, and rule compliance independently. Use equal weight 1 initially. Freeze any changed weights before comparisons and justify them by case needs.

| Score | Anchor |
| --- | --- |
| 0 | Evidence shows the dimension obstructs the task or violates its essential requirement |
| 1 | Major observable problems require substantial correction |
| 2 | Task is understandable with multiple bounded issues |
| 3 | Task is clear with minor issues |
| 4 | Evidence supports clear, coherent execution across the tested states |

For each dimension, cite evidence and explain the rating. Mark unsupported dimensions NOT_EVALUATED and irrelevant dimensions NOT_APPLICABLE with a reason. For covered applicable dimensions, quality score = 100 × sum(weight × score) / (4 × sum(covered weights)). Also report covered applicable weight / total applicable weight. A score with incomplete coverage is partial. Compare aggregates only with matched coverage, or report dimension-level differences.

Report activation accuracy and context efficiency separately from quality. For the small initial case set, report correct activation decisions as counts with case IDs. For context, report observed loaded references, content or token measurements, elapsed time, and retries. Do not manufacture a combined efficiency score without a defined measurement basis.
