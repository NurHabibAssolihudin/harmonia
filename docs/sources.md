# Source integration log

## SRC-001 — Spacing guidance

- **Source** Bryson M., “Principles of Spacing in UI Design: A Beginner’s Guide to the 4-Point Spacing System,” UX Planet, July 17, 2024.
- **URL** [Original article](https://uxplanet.org/principles-of-spacing-in-ui-design-a-beginners-guide-to-the-4-point-spacing-system-6e88233b527a)
- **Access and approval date** December 2, 2026.
- **Evidence type** Practitioner guidance. The accessible article text presents no controlled measurement supporting its business-outcome claims. Illustration pixels were unavailable in the extracted view. No visual claims about those illustrations are adopted.
- **Owner request** Learn the article's spacing guidance and update Harmonia.
- **Approval record** After a retrospective review of provisional working-tree changes, the owner approved proposal candidates K-001 through K-007 with “oke, aku setujui semua” in this chat on December 2, 2026. Approval covers the proposed knowledge and dependent documentation/evaluation changes. It does not constitute empirical validation.

| Candidate and source section | Decision and destination | Reason and affected coverage |
| --- | --- | --- |
| Consistent scale, scale setup | Supplement SPC-001 in foundations | Existing project token precedence remains intact. E07 checks resolved values |
| Padding and external separation, margins/padding | Adopt explanatory knowledge in foundations | Clarifies the relationships an agent needs to inspect. E07 checks effective distances |
| Spacing as hierarchy, hierarchy section | Adapt as SPC-002 in foundations | Scoped recommendation with contextual exceptions. E07 covers grouping and alternative cues |
| Four-pixel scale, base-unit section | Retain as an optional new-system proposal | No universal migration requirement. Existing compatible scales take precedence |
| Example dimensions, practical examples | Defer as profile values | Concrete spacing requires product context. No profile or token values changed |
| Engagement and efficiency benefits, benefits section | Defer as outcome claims | Harmonia has no corresponding measured evaluation |

## Approved candidate mapping

| Candidate | Approved decision and canonical destination | Rule IDs and evidence limits |
| --- | --- | --- |
| K-001 | ADOPT padding/separation explanation, SUPPLEMENT foundations, PRESERVE the existing scale policy | SPC-001 retains its statement, scope, SHOULD severity, and exceptions |
| K-002 | ADAPT four-pixel scale as an optional candidate when no project scale exists | Explanatory MAY-level choice. No preset, migration, or concrete token values selected |
| K-003 | ADAPT semantic spacing roles as a recommendation for spacing-system work | Harmonia-authored procedure. Small edits can reuse suitable tokens without a new map |
| K-004 | ADAPT grouping guidance as a scoped normative recommendation in foundations | SPC-002, SHOULD. Alternative cues can justify contextual exceptions. Rendering is required for perceptual assessment |
| K-005 | SUPPLEMENT change-scoped implementation checks in foundations | Harmonia-authored validation guidance. Unavailable rendered evidence is NOT_EVALUATED |
| K-006 | ADAPT examples and E07 to the approved policies and scope | SPC-001/SPC-002 recommendation deviations use WARNING or quality scoring. Functional/accessibility gates remain separate. Cases are not executed |
| K-007 | ADAPT provenance and approval records as maintenance metadata | Source log and rule-standard documentation distinguish source claims, interpretation, owner decisions, and deferred outcome claims |

The approved grouping policy overlaps with general hierarchy guidance in HIE-001 but owns the specific spacing/grouping assessment. The scale policy concerns project-value consistency. A valid token value alone cannot establish perceptual grouping. This distinction avoids creating competing definitions.

The owner selected the proposed candidates rather than the discussed alternatives of omitting the new grouping rule, deferring the scale option, or omitting manual E07 coverage. Article example dimensions remain deferred as profile values. No fixed numeric gap ratio or universal four-pixel requirement is adopted.

Effective-layout checks, interaction-size caution, exceptions, and the manual regression scenarios are Harmonia integration decisions. No third-party images or source artifacts are redistributed. Article guidance is independently paraphrased.

The owning module remains [foundations](../skills/harmonia/references/foundations.md). Existing SKILL.md routing already loads it for screen, component, and token work. No activation or workflow change is required. Examples and [E07](../evals/cases/design-tasks.md) consume the owning rule IDs. Validators and visual profiles need no implementation change for this documentation update.

## K-E07-01 — Exception reporting refinement

- **Source** The separate E07 test session, chat ID `01a235bd-562e-7d10-a0b6-ba2456af950d`, and its report at workspace-relative `../_tmp/harmonia-e07-20261202/RUN.md`. This temporary workspace artifact is outside the distributable repository and may not be available in other checkouts.
- **Review and approval date** December 2, 2026.
- **Owner approval** The owner approved the refined proposal with “saya setuju dengan penyempurnaan di atas” in this chat. The approved scope is E07 exception reporting and its decision record.
- **Disposition** SUPPLEMENT. The existing exception row left the relationship between rule status and alternative-cue findings implicit. E07 now distinguishes these assessments, permits SPC-001 exceptions with property-appropriate evidence, and limits SPC-002 NOT_APPLICABLE to situations where its trigger is absent. Separator presence alone does not establish that absence.
- **Evidence** The test report records 147 fixture checks at two viewport widths, plus six additional exception combinations. The review inspected the report, contract, measurements, runner excerpts, and screenshots of negative grouping and a dense table. These observations support clarifying the reporting contract. They do not establish model effectiveness or a universal perceptual threshold.
- **Scope and severity** Evaluation reporting for SPC-001 and SPC-002. Their normative statements, SHOULD severity, and functional/accessibility critical gates retain their existing definitions. Evidence requirements follow the property being claimed, with unavailable required checks marked NOT_EVALUATED.
- **Alternatives considered** Preserve narrative interpretation, or mark every separator-based layout NOT_APPLICABLE. The owner selected explicit per-property reporting and trigger-based applicability, including mixed-cue layouts.
- **Affected consumers** E07 exception expectations and additional documented-scale-deviation and mixed-cue scenarios. Existing examples, skill routing, visual profiles, tokens, and validator implementations require no changes.
- **Verification boundary** The earlier synthetic run remains historical evidence. No new browser run or independent model comparison was performed for this reporting update. The mixed-cue scenario remains NOT_EVALUATED until exercised. Temporary run results do not set a universal completion status for E07.
