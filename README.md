# Adversarial Agent Engineering

A reusable set of skills, rules, and workflows for making coding agents
behave like rigorous software engineers rather than optimistic code generators.

The core idea is simple:

> Challenge assumptions before implementation, distinguish evidence from inference,
> test the boundaries that can falsify the design, and review changes independently
> before claiming success.

## Layout

Two entry points, one per agent family:

- **Claude Code** — `CLAUDE.md` (working agreement) + `.claude/rules/`
  (auto-loaded reasoning rules) + `.claude/skills/` (invocable skills).
- **Other agents** — `AGENTS.md`, a self-contained working agreement with all
  reasoning rules merged into the document (agents do not reliably load rule
  directories), plus `.agents/skills/` for the skill procedures referenced by
  name.

### Rules

Merged into `AGENTS.md` as sections; kept as separate auto-loaded files for
Claude Code in `.claude/rules/`:

- `architecture-objective.md`
- `epistemic-closure.md`
- `adversarial-self-check.md`
- `executor-authority-stop-discipline.md`
- `git-safety.md`
- `independent-change-review-gate.md`
- `long-running-task-handoff.md`
- `long-term-engineering.md`
- `causal-boundaries.md`

### Skills

Present in both `.agents/skills/` and `.claude/skills/`:

- `architecture-audit`
- `adversarial-planning`
- `adversarial-change-review`
- `architecture-decision-record`
- `engineering-handoff`

## Keeping copies in sync

- A substantive rule change must be applied in **two** places:
  `.claude/rules/<file>.md` and the corresponding section of `AGENTS.md`
  (the AGENTS.md wording is editorially integrated, not verbatim).
- Skills are mirrored: when editing a skill, update `.agents/skills/` and
  `.claude/skills/` identically.

## How to use in a project

1. Copy `AGENTS.md` and `CLAUDE.md` to the repository root.
2. Copy `.agents/` and `.claude/`.
3. Add **project-specific** instructions separately rather than baking them into
   reusable skills:
   - actual sources of truth;
   - repository layout/domain boundaries;
   - build/test/run commands;
   - supported platform/version matrix;
   - project-specific high-risk invariants;
   - generated-artifact rules;
   - packaging/deployment instructions.
4. Do not weaken the generic epistemic/STOP/review discipline merely because a
   project is small. Instead scope which tasks trigger the heavy gates.


The heavy skills remain intentionally rigorous. The goal is reuse of reasoning
discipline, not a universal project architecture.
