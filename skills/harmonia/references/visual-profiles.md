# Visual profile contract

A profile maps a product identity to concrete tokens and component roles. Policies own quality decisions. The active project owns its token values. No default font, palette, radius, or component allowlist is shipped in this phase.

## Resolution

Inspect project design-system files, theme configuration, and existing components. Identify the active profile and mode. Reuse compatible tokens. If none exists, propose values for the current task and record owner-approved decisions before promoting them into a reusable profile. An identity change never silently replaces mandatory functional or accessibility requirements.

## Portable record

Use a project-local JSON record when machine-readable profile exchange becomes useful. Version 1 records have these fields. Paths resolve relative to the record's directory.

| Field | Contract |
| --- | --- |
| schemaVersion | Integer 1 |
| id | Stable product-specific identifier |
| source | Project-relative token source path and optional revision |
| modes | Supported mode names such as light and dark, taken from the project |
| roles | Map of semantic role names to references in the token source |
| density | Contextual density guidance for supported view types |
| overrides | Scoped deviations with reason, authority, and affected roles |

Roles may cover color, typography, spacing, radius, elevation, iconography, and component appearance. Units, types, alias syntax, and mode resolution belong to the identified token format. Declare that format before validation. Keep each concrete value in its owning source and reference it elsewhere. Detect unresolved aliases and cycles when resolving tokens. Do not assume this record can parse every token format.

This is a documented exchange contract. Runtime resolution, schema enforcement, and presets are future work. A task can use an existing project design system directly without creating this record.
