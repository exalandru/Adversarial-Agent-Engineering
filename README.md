# Adversarial Agent Engineering

A reusable set of skills, rules, and workflows for making coding agents
behave like rigorous software engineers rather than optimistic code generators.

The core idea is simple:

> Challenge assumptions before implementation, distinguish evidence from inference,
> test the boundaries that can falsify the design, and review changes independently
> before claiming success.

## Layout

Two entry points, one per agent family:

- **Claude Code** : `CLAUDE.md` (working agreement) + `.claude/rules/`
  (auto-loaded reasoning rules) + `.claude/skills/` (invocable skills).
- **Other agents** : `AGENTS.md`, a self-contained working agreement with all
  reasoning rules merged into the document (agents do not reliably load rule
  directories), plus `.agents/skills/` for the skill procedures referenced by
  name.

### Rules

Merged into `AGENTS.md` as sections; kept as separate auto-loaded files for
Claude Code in `.claude/rules/`:

- `architecture-objective.md` : preserve the user's stated objective; keep
  CURRENT / TARGET / MIGRATION / ACCEPTANCE distinct and never promote an
  accidental current property into a target invariant.
- `epistemic-closure.md` : never let the strength of a conclusion exceed the
  strength of the evidence; separates OBSERVED / DEDUCED / HYPOTHESIS / DECISION
  and gates words like "root cause" and "fixed" behind falsification attempts.
- `adversarial-self-check.md` : before finalizing a high-impact conclusion,
  attack your own reasoning: hunt counterexamples, competing mechanisms, and
  conflated causes, and downgrade claims the evidence does not prove.
- `executor-authority-stop-discipline.md` : bounds what an executor may decide
  on its own during execution and defines the mandatory STOP conditions
  (falsified premise, new structural decision, broken witness, weakened
  acceptance criterion, unsound dependency, scope breach).
- `git-safety.md` : never commit, push, rewrite history, or discard changes
  unless the user explicitly requests that exact operation.
- `independent-change-review-gate.md` : non-trivial or high-risk work is not
  complete on the executor's word; closure requires an independent
  `adversarial-change-review` verdict.
- `long-running-task-handoff.md` : when pausing, switching sessions, or handing
  work to another agent, produce an `engineering-handoff` instead of relying on
  the conversation's todo state.
- `long-term-engineering.md` : design for the system's intended lifetime:
  target-first reasoning, durable mechanisms over symptom patches, without
  drifting into speculative abstraction.
- `causal-boundaries.md` : keep correlated-but-distinct mechanisms separate
  (containment vs detection vs recovery, ownership vs authority vs reachability,
  acceptance vs completion vs durability, schema vs enforcement, etc.).

### Skills

Present in both `.agents/skills/` and `.claude/skills/`:

- `architecture-audit` : audit an architecture against its stated objective:
  contracts, boundaries, ownership, authority, lifecycle, concurrency,
  persistence, reliability, security; reports CURRENT vs TARGET without
  replacing the question with migration convenience.
- `adversarial-planning` : build implementation plans from verified repository
  evidence, compare credible designs, and run a falsification pass against the
  preferred plan before presenting it.
- `adversarial-change-review` : independently review a finished change against
  its objective and acceptance criteria, treating the executor's report as
  claims to verify; attacks both the implementation and its tests/witnesses and
  returns an explicit verdict.
- `architecture-decision-record` : create, review, revise, or supersede ADRs so
  durable design decisions and their alternatives stay recorded and current.
- `engineering-handoff` : produce or consume rigorous handoffs for long-running
  work: verified state, decisions, validation, blockers, non-guarantees, and the
  exact continuation boundary.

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

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
