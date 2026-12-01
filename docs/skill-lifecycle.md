# Skill lifecycle

## Authoring and compatibility

The distributable unit is `skills/harmonia`. Keep its name aligned with frontmatter `name`, maintain a discriminating description, and use relative links to bundled resources. The current metadata contains only required fields. No host-specific tool allowlist or invocation policy is needed.

The package was designed against the [Agent Skills specification](https://agentskills.io/specification) and [OpenAI skills documentation](https://developers.openai.com/codex/skills). The former requires YAML frontmatter with name and description. Host discovery and loading still need verification in each supported environment.

## Change process

1. Identify a recurring task or observed failure and the evidence motivating a change.
2. Update the owning reference. Add a stable rule record when the change is normative. Keep the entry point focused on workflow and routing.
3. Check metadata, local links, rule ID uniqueness, and rule record completeness. Run the skill-creator `quick_validate.py` when available in the maintainer environment, or the Agent Skills `skills-ref validate` tool. These are maintainer checks rather than installed runtime dependencies.
4. Exercise relevant evaluation cases in an isolated target project with authorized tools. Record model, prompts, artifact revisions, loaded references when observable, and evidence gaps.
5. Compare hard failures and quality coverage before accepting improvements. Commit and publish only when authorized.

## Expansion gate

Extract a skill only after evidence establishes distinct activation, workflow, inputs, outputs, independent evaluation, and reuse. Audit, design-system, and handoff workflows are possible future candidates. Do not split by a growing number of design categories alone.

Use repository commits to identify skill versions in evaluation runs. The current working-tree revision must be accompanied by a diff or content digest when uncommitted changes affect the experiment.
