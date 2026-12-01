# Evaluation protocol

Measure whether Harmonia changes observable outcomes. No benchmark runs have been executed or scored in this repository.

## Controlled comparison

Run each selected case in matched isolated projects under baseline without Harmonia, current Harmonia, and a prior Harmonia revision when one is available. Keep model and configuration, task prompt, starting artifact, project tokens, tools, permissions, viewport, available context, time or iteration budget, and measurement methods equivalent. Record unavoidable differences.

Use the exact case prompt in each arm, adding only the skill loading instruction for skill arms. Record full prompts and inspect the environment for competing skills or hidden design guidance. A baseline contaminated by Harmonia guidance cannot establish its effect.

Save artifacts and rendered evidence. Blind reviewers to the arm where practical and randomize presentation order. Repeat runs when estimating variability. A single pair supports a case observation, without establishing general performance.

Score using [the rubric](rubrics/quality.md) and capture runs using [the result template](results/run-template.md). Report critical failures before quality scores. Show coverage and missing evidence alongside every aggregate. Preserve NOT_EVALUATED statuses. Use the same evidence limits for each arm.

Observe activation precision with the focused-component and negative-scope cases. Observe context efficiency through reference lists when visible, loaded content size or host token measurements, time, and retries. Mark unavailable instrumentation as unknown. Reading every reference is not evidence of efficient routing.

Case prompts and fixtures are in [cases](cases/design-tasks.md). Add a case when an observed failure requires new coverage, with a stable identifier and reproducible inputs.
