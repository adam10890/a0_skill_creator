# DOX contract - a0_skill_creator

## Purpose

Agent Zero skill creation and evaluation pipeline. It contains specialist agent
profiles, Skill.md authoring guidance, benchmark/report scripts, and web UI
assets for creating, grading, comparing, and improving skills.

## Ownership

- This folder is plugin source and reusable skill-authoring assets.
- Generated benchmark outputs, temporary candidate skills, and reports should
  stay in configured work/output locations unless a task explicitly asks to add
  fixtures.
- Specialist agent profiles are part of the plugin contract and must stay
  aligned with the skill pipeline.

## Local Contracts

- `plugin.yaml:name` must stay `a0_skill_creator`.
- Skill assets under `skills/skill-creator/` own the authoring workflow.
- Agent profiles under `agents/` own specialist roles and prompts.
- Evaluation scripts must keep input/output formats documented in nearby
  references.

## Work Guidance

- Read `README.md` and `skills/skill-creator/SKILL.md` before changing pipeline
  behavior.
- Keep grader/comparator/analyzer responsibilities separate.
- Do not rewrite generated skill candidates into this plugin unless they are
  intended as stable examples or tests.

## Verification

- Run `python -m py_compile` on touched Python scripts.
- Run focused tests under `skills/skill-creator/scripts/tests/` when changing
  script behavior.
- For prompt/profile changes, inspect the matching `agent.yaml` and prompt file.

## Child DOX Index

- `agents/AGENTS.md` — specialist agent profile contracts.
- `skills/AGENTS.md` — skill authoring assets and script/test contracts.
- `webui/AGENTS.md` — UI assets.
