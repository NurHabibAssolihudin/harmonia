# Design rule standard

Normative policies live in the skill's topical references. Reasoning guidance and pattern prompts remain descriptive. Create a normative record only for an assessable obligation or recommendation.

## Required record

Use a heading containing stable ID and title, followed by these fields.

| Field | Meaning |
| --- | --- |
| Severity | MUST, MUST NOT, SHOULD, SHOULD NOT, or MAY |
| Scope | Artifact, region, state, or behavior governed |
| Applicability | Observable trigger deciding whether the rule applies |
| Rule | One assessable statement |
| Rationale | User or maintenance benefit |
| Exceptions | Bounded cases, or None |
| Validation | Method and required evidence class |
| Good | Contextual compliant example |
| Bad | Contextual violation example |
| Related rules | Optional stable IDs with owning reference |
| Provenance | Source identifier or owner decision, adaptation rationale, and evidence limitations for new or materially revised rules |

Provenance is maintenance metadata. For new rules or substantive revisions, reference the source/decision log and identify the owner approval, adaptation, and evidence limits there. It creates no additional design severity. The owner approved this convention as K-007 on December 2, 2026.

MUST and MUST NOT define mandatory obligations when applicable. SHOULD and SHOULD NOT permit justified deviations that remain visible in review. MAY identifies an optional choice and does not create a completion gate. Avoid mandatory aesthetic preferences.

Reserve stable prefixes such as PRI, TYP, CLR, SPC, RAD, HIE, LAY, DEN, BTN, CMP, INT, and A11Y. Use zero-padded numeric suffixes. A file move preserves IDs. Retire an obsolete ID with a replacement note instead of reusing it. Search the repository before assigning an ID. A heading in an example should not redefine an owning record.

Current policy owners are PRI-001 in core, SPC-001 and SPC-002 in foundations, BTN-001 in components, and HIE-001 in composition. These policies remain subject to evaluation and owner refinement. Source integration decisions are maintained in the [source log](sources.md).

Conflict resolution is owned by [core](../skills/harmonia/references/core.md). Finding statuses and exception records are owned by [validation](../skills/harmonia/references/validation.md). A rule's severity and a benchmark's hard-fail criteria are separate fields. Evaluation cases explicitly identify critical checks.
