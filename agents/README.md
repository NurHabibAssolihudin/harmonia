# Agent integration responsibility

This directory is reserved for future host-specific agent configurations when an actual integration needs them. The current workflow runs in the invoking agent through `skills/harmonia/SKILL.md`. No separate agents or delegated orchestration are implemented.

Any future adapter should reference the portable skill, identify host requirements and permissions, and avoid duplicating design knowledge. Skill UI metadata, if later needed, belongs inside the skill's own `agents/` directory. A repository-level `AGENTS.md` would govern repository work and has a different responsibility.
