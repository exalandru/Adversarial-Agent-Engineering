# Adversarial Agent Engineering

A working agreement and a set of skills that make coding agents behave like
rigorous software engineers rather than optimistic code generators.

> Challenge assumptions before implementation, distinguish evidence from
> inference, test the boundaries that can falsify the design, and review changes
> independently before claiming success.

One `AGENTS.md`, one set of skills. The same files work in Claude Code, Codex,
and Cursor; only the install location differs.

## What is in the pack

```text
AGENTS.md        the working agreement: always-on reasoning rules
skills/          procedures the agent loads on demand
  adversarial-planning/
  adversarial-change-review/
  witness-verification/
  architecture-audit/
  architecture-decision-record/
  engineering-handoff/
```

### `AGENTS.md` — the rules

Loaded at the start of every session. Its sections are the rules:

| Section | What it enforces |
|---|---|
| Objective discipline | Keep CURRENT / TARGET / MIGRATION / ACCEPTANCE distinct; never let migration convenience or an accidental current property redefine the target. |
| Long-term engineering | Target-first design, durable mechanisms over symptom patches, without speculative abstraction. |
| Epistemic closure | OBSERVED / DEDUCED / HYPOTHESIS / DECISION; "root cause" and "fixed" are gated behind a falsification attempt; adversarial self-check of high-impact conclusions. |
| Causal boundary discipline | The single list of mechanisms that correlate but are not equivalent: containment vs recovery, ownership vs authority, acceptance vs completion vs durability, cache vs source of truth, schema vs enforcement, witness vs property, and more. |
| Executor authority and STOP | What an executor may decide alone, and six mandatory STOP conditions (falsified premise, new structural decision, blind witness, weakened acceptance, unsound dependency, scope breach). |
| Independent change-review gate | Non-trivial work is not complete on the executor's word. |
| Git safety | No commit, push, reset, stash, or history rewrite without an explicit request. |
| Working method, validation, state, trust boundaries, interfaces, tests, docs, completion | The engineering hygiene around the rules above. |

### `skills/` — the procedures

| Skill | Use it when |
|---|---|
| `adversarial-planning` | Before implementing or delegating any non-trivial change. Builds the plan from verified evidence, compares credible designs, runs a falsification pass, and produces the brief (with authority clause) for a delegated executor. |
| `adversarial-change-review` | Work is reported done. Treats the executor's report as claims, attacks both the implementation and its tests, returns an explicit verdict. Domain checklists load on demand. |
| `witness-verification` | A test, log marker, metric, or probe is load-bearing evidence and has never been seen to fail. Mutate the implementation, watch the named test go red, restore exactly; green mutations are findings. |
| `architecture-audit` | Asked whether a design is sound, what the target should be, or where a dormant project stands. |
| `architecture-decision-record` | Recording, revising, or superseding a durable design decision. |
| `engineering-handoff` | Pausing long work, switching sessions, delegating, or receiving a handoff. |

The heavy skills (`adversarial-planning`, `adversarial-change-review`) define a
FULL vs FOCUSED depth at the top. Prefer an honest FOCUSED pass over a FULL pass
filled with boilerplate; never weaken the content of a phase.

## Installation

Two pieces per tool: the **instructions** (`AGENTS.md`) and the **skills**
(the folders inside `skills/`).

### Claude Code

| | Instructions | Skills |
|---|---|---|
| Project | `AGENTS.md` at the repository root | `.claude/skills/` |
| Global | `~/.claude/CLAUDE.md` importing the file (see below) | `~/.claude/skills/` |

```bash
# project
cp AGENTS.md /path/to/repo/
mkdir -p /path/to/repo/.claude/skills && cp -R skills/* /path/to/repo/.claude/skills/

# global
cp AGENTS.md ~/.claude/adversarial-agents.md
echo '@~/.claude/adversarial-agents.md' >> ~/.claude/CLAUDE.md
mkdir -p ~/.claude/skills && cp -R skills/* ~/.claude/skills/
```

Claude Code reads `AGENTS.md` directly (v2.1.277+) **only when no `CLAUDE.md`
exists** in the working directory or above it. If the project has a
`CLAUDE.md`, add the line `@AGENTS.md` to it. Claude Code does not read
`.agents/skills/`.

### Codex

| | Instructions | Skills |
|---|---|---|
| Project | `AGENTS.md` at the repository root | `.agents/skills/` |
| Global | `~/.codex/AGENTS.md` | `~/.agents/skills/` |

```bash
# project
cp AGENTS.md /path/to/repo/
mkdir -p /path/to/repo/.agents/skills && cp -R skills/* /path/to/repo/.agents/skills/

# global
mkdir -p ~/.codex && cat AGENTS.md >> ~/.codex/AGENTS.md   # appends: run once
mkdir -p ~/.agents/skills && cp -R skills/* ~/.agents/skills/
```

### Cursor

| | Instructions | Skills |
|---|---|---|
| Project | `AGENTS.md` at the repository root | `.agents/skills/` (or `.cursor/skills/`) |
| Global | User Rules (Settings → Rules): paste `AGENTS.md` | `~/.agents/skills/` (or `~/.cursor/skills/`) |

```bash
# project
cp AGENTS.md /path/to/repo/
mkdir -p /path/to/repo/.agents/skills && cp -R skills/* /path/to/repo/.agents/skills/

# global skills
mkdir -p ~/.agents/skills && cp -R skills/* ~/.agents/skills/
```

### Several tools on one repository

`AGENTS.md` serves all three. `.agents/skills/` serves Codex and Cursor;
Claude Code needs `.claude/skills/`. Cursor also reads `.claude/skills/`, so
installing both may list each skill twice there. A symlink keeps a single copy:
`mkdir -p .claude && ln -s ../.agents/skills .claude/skills`.

### Other agents

Any agent that reads `AGENTS.md` gets the rules. Agents without a skill loader
can be pointed at a skill file directly: "follow
`skills/adversarial-planning/SKILL.md`".

### When the project already has an `AGENTS.md`

Merge: keep this pack's sections and add the project's own facts in a separate
section. Project-specific instructions belong there, not inside the skills:

- the project's actual sources of truth;
- repository layout and domain boundaries;
- build/test/run commands;
- supported platform/version matrix;
- project-specific high-risk invariants;
- generated-artifact and packaging/deployment rules.

Do not weaken the generic epistemic/STOP/review discipline because a project is
small. Scope which tasks trigger the heavy gates instead (see the depth modes).

## Maintaining the pack

- **One home per fact.** A rule lives in exactly one section of `AGENTS.md`.
  Skills cite it by section name ("Causal boundary discipline", "Executor
  authority and STOP discipline") and do not carry their own diverging copy.
- **Tool-neutral text.** No tool-specific paths, tool names, or commands in
  `AGENTS.md` or the skills; tool differences live only in this README.
- **On-demand depth.** Domain checklists and long recipes go in a skill's
  `references/` folder and are loaded only when the skill points to them.
- **Generic only.** Lessons enter the pack when they hold for any project;
  project- or person-specific preferences stay in that project's instructions.
  Everything must hold for any project and any technical stack: domain
  checklists describe defect classes, never a specific language, framework, or
  platform.

## License

MIT. See [LICENSE](LICENSE).
