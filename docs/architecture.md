# Architecture

## Initial audit

The initial repository at commit `db7d20c` contained an Indonesian README, an existing banner, and six `.gitkeep` placeholders under agents, skills, references, templates, examples, and evals. There was no operational skill, executable code, design knowledge, evaluation protocol, or token system. The folder names expressed planned responsibilities, but root references and templates would have sat outside a portable skill package.

## Responsibility model

| Concept | Responsibility and owning location |
| --- | --- |
| Skill | Workflow and direct reference routing in `skills/harmonia/SKILL.md` |
| Agent | Host execution, tools, permissions, and integration. Future integration notes belong in `agents/` |
| Knowledge | On-demand guidance in the skill's `references/` |
| Principles | Decision rationale in `references/core.md` |
| Policies | Scoped normative records in their owning topical references |
| Rules | Stable, individually assessable policy records using the rule standard |
| Patterns | Contextual task and information structures in `references/patterns.md` |
| Visual profiles | Product identity mapping contract in `references/visual-profiles.md` |
| Tokens | Concrete values owned by the target project's identified token source |
| Validation | Per-artifact evidence and findings defined in `references/validation.md` |
| Evaluation | Comparative effectiveness protocol, cases, rubric, and run records in `evals/` |
| Examples | Annotated teaching artifacts in `examples/`, referencing owning rule IDs |
| Repository documentation | Maintenance contracts and decisions in `docs/` |
| Branding | Preserved README banner under root `assets/` |

The five conceptual layers are universal principles, scoped design policies, product visual identity, contextual patterns, and execution/validation. They describe distinct responsibilities even when adjacent guidance shares one concise reference file.

## Decisions and reasons

- One portable entry point keeps activation unified while workflow boundaries are still being learned. Typography and spacing are knowledge topics rather than independent activation workflows.
- Eight compact references replace the proposed large taxonomy. This reduces empty structure while giving every initial topic an explicit home. Split a reference when observed task loading becomes unnecessarily expensive.
- Operational references live inside the skill. Copying only the skill directory preserves routing and guidance. Root docs are maintenance material and are not needed during ordinary use.
- Root references and templates placeholders were removed. New guidance lives in the skill. A result template lives with evaluations. Skill assets and scripts will be introduced when actual reusable artifacts or deterministic operations exist.
- Core precedence and validation semantics each have one authoritative operational reference. Docs point to those owners rather than restating policy text.
- Profiles refer to existing token sources. No speculative visual presets or default values are introduced.
- Evaluation is initially manual and artifact-based. It separates critical failures from quality scoring and makes coverage gaps visible. Adapter implementations need concrete artifacts and supported checks first.
- Licensing remains undecided. No LICENSE file is generated without the owner's selection. Banner reuse provenance and intended distribution terms should be clarified before licensing assets.

## Flow and dependency boundary

The host reads the entry point, loads core, and selects topical references based on the work. It resolves product identity from the target project, produces the artifact, and collects validation evidence. Evaluation compares artifacts and evidence across controlled conditions. No model-specific runtime is required.

The entry point links every operational reference directly. Topical references assume core is loaded and never recursively load each other. Related rule mentions are navigational identifiers. Maintenance docs link operational owners and do not become runtime dependencies.

Source inspection, metadata, rendered checks, AI judgment, and human review have different evidence limits. Future adapters can share a finding contract while declaring their supported artifact types and checks. No current implementation parses arbitrary framework output.

## Open decisions

Owner review is needed for final design philosophy, stricter policy choices, licensing, asset provenance, and priority evaluation contexts. Product identities remain contextual. Installation and behavioral effectiveness require host trials and comparative runs. Structural compatibility alone does not establish quality gains.
