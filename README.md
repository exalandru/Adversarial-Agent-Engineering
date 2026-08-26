# Adversarial Agent Engineering

A reusable set of skills, rules, and workflows for making coding agents
behave like rigorous software engineers rather than optimistic code generators.

The core idea is simple:

> Challenge assumptions before implementation, distinguish evidence from inference,
> test the boundaries that can falsify the design, and review changes independently
> before claiming success.

## Layout

Three entry points, one per agent family:

- **Claude Code** : `CLAUDE.md` (working agreement) + `.claude/rules/`
  (auto-loaded reasoning rules) + `.claude/skills/` (invocable skills).
- **Other coding agents** (Codex, OpenCode, oh-my-pi, …) : `AGENTS.md`, a
  self-contained working agreement with all reasoning rules merged into the
  document (agents do not reliably load rule directories), plus
  `.agents/skills/` for the skill procedures referenced by name.
- **Hermes** : `.hermes/skills/`, the same five skills adapted for a
  supervising agent that delegates implementation to coding agents and
  independently verifies their reports. Fully self-contained (no rule files,
  no working agreement required).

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

The three skill trees are **optimized per agent family, not verbatim mirrors**:

- `.claude/skills/` may reference the auto-loaded rule files in
  `.claude/rules/` by name (Claude Code loads them automatically), and its
  review skill reads `CLAUDE.md` as the governing instruction file.
- `.agents/skills/` must stay usable by agents that load nothing besides
  `AGENTS.md` and the invoked skill: rule content it depends on is either
  referenced as a section of the governing `AGENTS.md` working agreement or
  inlined, never referenced as a `.claude/rules/` file path.
- `.hermes/skills/` must stay usable with no working agreement at all: rule
  content is inlined, and the supervisor-specific sections (delegation brief,
  report verification) are part of the skills themselves.

Sync policy:

- A substantive rule change must be applied in **two** places:
  `.claude/rules/<file>.md` and the corresponding section of `AGENTS.md`
  (the AGENTS.md wording is editorially integrated, not verbatim).
- A substantive skill change must be applied to **all** variants of that
  skill, adapting only the reference style described above. Run
  `diff -r .agents/skills .claude/skills` and compare against
  `.hermes/skills` after editing: every remaining difference must be an
  intentional per-variant adaptation.
- `causal-boundaries` (rule / AGENTS.md section 5) is the single authoritative
  list of causal conflations. Skills cite it and name the boundary they use;
  they do not carry their own diverging copies of the list.

### Depth modes

The heavy skills (`adversarial-planning`, `adversarial-change-review`) define
an explicit FULL vs FOCUSED depth choice at the top of the skill. This is the
supported way to scope the discipline for smaller tasks — prefer an honest
FOCUSED pass over a FULL pass filled with boilerplate, and never weaken the
phase content itself.

## Installation

Pick the variant matching your agent. Copy only what that agent reads —
mixing variants is unnecessary and the trees deliberately differ.

### Claude Code

Per project — copy into the repository root:

```bash
cp CLAUDE.md /path/to/your-repo/
cp -R .claude /path/to/your-repo/
```

Claude Code auto-loads `CLAUDE.md` and `.claude/rules/`, and invokes
`.claude/skills/` by name.

Global (every project) — copy the rules and skills into your user-level
Claude directory instead, and merge the `CLAUDE.md` content into
`~/.claude/CLAUDE.md`:

```bash
cp -R .claude/skills/* ~/.claude/skills/
cp -R .claude/rules/*  ~/.claude/rules/
```

### Codex, OpenCode, oh-my-pi, and other AGENTS.md-based agents

Per project — copy into the repository root:

```bash
cp AGENTS.md /path/to/your-repo/
cp -R .agents /path/to/your-repo/
```

`AGENTS.md` is self-contained (all reasoning rules are sections of the
document). Skills in `.agents/skills/` are referenced by name from
`AGENTS.md`; agents without a skill loader can be pointed at a skill file
directly in the prompt ("follow `.agents/skills/adversarial-planning/SKILL.md`").

### Hermes

Hermes discovers skills globally, not per repository. Copy the five skill
folders into the skills directory of the profile you use (default profile
shown; a category subdirectory keeps them grouped):

```bash
mkdir -p ~/.hermes/skills/adversarial-agent-engineering
cp -R .hermes/skills/* ~/.hermes/skills/adversarial-agent-engineering/
```

Restart Hermes (or start a new session) so the skill index refreshes. The
skills are self-contained; no rules or working agreement need to be
installed. They complement — not replace — repository-level installs: Hermes
supervises and reviews, while the coding agent it delegates to should have
the Claude Code or AGENTS.md variant installed in the target repository.

### Project-specific instructions

Add **project-specific** instructions separately rather than baking them into
these reusable skills:

- actual sources of truth;
- repository layout/domain boundaries;
- build/test/run commands;
- supported platform/version matrix;
- project-specific high-risk invariants;
- generated-artifact rules;
- packaging/deployment instructions.

Do not weaken the generic epistemic/STOP/review discipline merely because a
project is small. Instead scope which tasks trigger the heavy gates (see
"Depth modes").


The heavy skills remain intentionally rigorous. The goal is reuse of reasoning
discipline, not a universal project architecture.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
