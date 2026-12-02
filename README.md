![HARMONIA with a classical statue extending above a violet frame](assets/harmonia-banner.png)

Harmonia is an AI Design Intelligence Framework for understanding, planning, creating, refining, and evaluating interface designs. It helps an agent make decisions from product goals, user needs, existing systems, and observable evidence.

## Purpose

Interface generation often lacks a consistent connection between requirements, visual decisions, and verification. Harmonia makes that connection explicit. A conventional design system supplies a product's tokens and components. Harmonia supplies a decision workflow that can work with different product identities and design systems.

**Modular internally, unified externally.** One skill routes to focused knowledge, applies scoped policies, respects project identity, and verifies results with appropriate evidence.

## Repository

```text
agents/                     Future host-specific integration responsibility
assets/harmonia-banner.png  Existing project identity
docs/                       Architecture, rule standard, lifecycle, roadmap
evals/                      Protocol, fixed cases, rubric, result contract
examples/                   Annotated action-group comparison
skills/harmonia/
  SKILL.md                  Portable entry point and reference routing
  references/               Core, foundations, composition, components,
                            interaction/accessibility, patterns,
                            visual profiles, validation
```

All operational guidance travels with `skills/harmonia`. Repository docs describe maintenance and architecture. References are loaded according to the affected work, without a custom runtime.

## Use

Copy the complete `skills/harmonia` folder into your host's supported skills directory. For a Codex project, place it at `.agents/skills/harmonia/` in the target repository. Preserve the bundled `references` directory. Invoke `$harmonia` with a concrete task, for example `Use $harmonia to improve this settings form while preserving the existing design system.` Automatic discovery depends on the host and matching task description.

For hosts without skill discovery, provide `SKILL.md` and access to its relative references explicitly. This fallback uses manual instruction loading. It does not install a discovery mechanism.

The workflow discovers context, selects references, establishes a strategy, executes, validates, refines, and delivers. Existing project tokens supply identity. Findings distinguish measured results, visual judgment, and missing evidence.

## Current status

Foundation phase. One skill, five policies, a profile exchange contract, and a manual evaluation protocol are implemented as documentation. There is no universal validator, profile resolver, benchmark result, or evidence of improved AI quality yet. Fonts, palette, radius, final policy philosophy, and licensing remain owner decisions. No license grant is declared by this repository.

Read the [architecture](docs/architecture.md), [rule standard](docs/design-rule-standard.md), [skill lifecycle](docs/skill-lifecycle.md), [evaluation protocol](evals/README.md), and [roadmap](docs/roadmap.md).

The spacing integration was owner-approved on December 2, 2026 under K-001 through K-007. Its [source and decision record](docs/sources.md) distinguishes article guidance, Harmonia interpretations, and evaluation limits. Behavioral evaluation remains pending.

## Format references

The portable package follows the required `SKILL.md` metadata and progressive resource loading conventions in the [Agent Skills specification](https://agentskills.io/specification). Codex discovery and invocation guidance is documented in [OpenAI's skills guide](https://developers.openai.com/codex/skills).
