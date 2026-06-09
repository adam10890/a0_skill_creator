# DOX contract - a0_skill_creator/skills

## Purpose

Skill authoring guidance, reference docs, scripts, and tests.

## Ownership

- `skill-creator/SKILL.md` owns the user-facing skill creation workflow.
- Script tests own executable expectations for benchmark/report helpers.

## Local Contracts

- Keep references aligned with script input/output formats.
- Do not store generated candidate skills here unless they are stable examples
  or fixtures.

## Work Guidance

- Update tests when script behavior changes.

## Verification

- Run focused tests under `skills/skill-creator/scripts/tests/` for script
  changes.
- Run `python -m py_compile` on touched Python scripts.

## Child DOX Index

No child AGENTS.md files yet.
