# Validation and evidence

Select checks by the requested artifact, applicable rules, and available tools. No universal UI validator is implemented. The executing agent uses project tooling and direct inspection.

| Evidence class | Suitable checks | Limits |
| --- | --- | --- |
| Source | Token references, semantic markup, declared variants | Cannot establish resolved appearance or behavior alone |
| Component metadata | Declared groups, roles, states, allowed values | Depends on metadata completeness and accuracy |
| Rendered output | Actual spacing, contrast sampling, clipping, hierarchy | Screenshots cannot prove keyboard behavior |
| Interaction execution | Focus, keyboard paths, recovery, responsive state changes | Record environment and exercised paths |
| AI judgment | Composition, contextual relevance, cognitive load | Requires artifact evidence and rationale |
| Human evaluation | Domain priorities, ambiguous usability, brand fit | Record evaluator and limitations |

Prefer deterministic measurements where they establish the property. Use visual and contextual judgment for properties that need it. Mark each finding PASS, FAIL, WARNING, NOT_APPLICABLE, or NOT_EVALUATED. PASS requires sufficient supporting evidence. FAIL means an applicable obligation was breached. WARNING records a recommendation deviation or qualified concern. NOT_APPLICABLE requires a trigger-based reason. NOT_EVALUATED records missing evidence or an unperformed check.

A finding contains rule ID or external requirement reference, artifact and location, applicability, method, observed evidence, expected condition, status, severity, and any exception. An exception record includes authority and reason. Mandatory exceptions remain visible in delivery and evaluation.

Run relevant project build or static checks, measure applicable values, inspect requested viewport and state coverage, and exercise important interactions. Avoid presenting source inspection as a rendered review. Summarize coverage gaps. Rerun checks affected by revisions.

Future HTML/CSS, React, Figma, and metadata adapters may emit this finding contract. Each adapter must declare supported rules and evidence classes. Unknown or unsupported checks remain NOT_EVALUATED.
