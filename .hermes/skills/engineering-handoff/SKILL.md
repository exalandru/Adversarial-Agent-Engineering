---
name: engineering-handoff
description: >
  Use when pausing long-running work, switching sessions, handing work to
  another agent/model/person, or receiving such a handoff. Produce or consume
  rigorous engineering handoffs that preserve verified repository state,
  decisions, validation, blockers, non-guarantees, and the exact continuation
  boundary while discarding cognitive debris and false certainty.
---

# Engineering Handoff

A handoff is a **state transfer**, not a conversation summary.

Its job is to let a fresh engineer continue safely without trusting hidden
reasoning or reconstructing the entire previous session.

## Supervisor context

For a supervising agent (Hermes), handoffs flow in both directions:

- **PRODUCE** when writing the brief that starts a delegated run (`omp -p`,
  Claude Code, Codex, a subagent, an overnight job) or when pausing your own
  multi-session work. The delegate knows nothing outside the brief.
- **CONSUME** when reading a delegated agent's final report or a previous
  session's handoff. Verify its critical claims against the repository with
  your own tools before building on them — a report is claims, not evidence.

## Core principles

### Repository state outranks conversation state

Before producing a handoff, verify enough current repository state to know what
actually exists now.

Do not write "implemented" because the previous agent said so.

### Preserve facts, discard cognitive debris

Carry forward:

- objective and scope;
- approved TARGET/invariants/plan;
- decisions that survived review;
- current implementation state;
- files/subsystems affected;
- validation actually run;
- runtime witnesses;
- blockers/falsified premises;
- remaining steps/dependencies;
- explicit non-guarantees;
- exact resume boundary.

Normally exclude:

- abandoned approaches;
- exploratory instrumentation that no longer exists;
- falsified hypotheses except when needed to prevent repeated dead ends;
- lengthy chronology;
- reasoning that is no longer needed to continue safely.

### Do not transfer false certainty

Distinguish:

- implemented;
- validated;
- reasoned but not runtime-witnessed;
- observed failure;
- deduced mechanism;
- hypothesis;
- not investigated.

### Preserve falsification results

If investigation disproved a hypothesis, carry the corrected fact, not the stale
hypothesis.

Example:

> Ruled out: retry timeout as root cause. A forced timeout produces a different
> failure signature.

## Modes

### PRODUCE
For transfer to another session/agent/person or before context exhaustion.

### CONSUME
For receiving an existing handoff. Verify critical repository facts before
trusting it.

# PRODUCE mode

## Step 1 — Establish handoff boundary

Cover one coherent task/milestone/investigation. Do not mix unrelated work merely
because it occurred in the same conversation.

## Step 2 — Verify repository state

Inspect as needed:

- HEAD/branch/worktree identity;
- modified/untracked files;
- intended changes present;
- unrelated local changes;
- temporary instrumentation;
- validation actually executed;
- known failures still present or resolved.

Do not commit/reset/clean/restore merely to simplify a handoff.

## Step 3 — Classify work

For each planned item use one of:

- **DONE + VALIDATED**
- **DONE + PARTIALLY VALIDATED**
- **IMPLEMENTED, NOT VALIDATED**
- **IN PROGRESS**
- **BLOCKED**
- **NOT STARTED**
- **SUPERSEDED**

Do not mark DONE merely because code was written.

## Step 4 — Separate decisions from implementation

Example:

```text
DECISION:
The server has one authoritative inference worker.

IMPLEMENTATION:
The request queue and worker ownership path are implemented in X/Y.
```

This allows implementation repair without accidentally reopening architecture.

## Canonical handoff format

```markdown
# HANDOFF — <task / milestone>

## Objective
Exact objective and scope.

## Repository state
Branch/HEAD/worktree, modified files, unrelated changes, commit/push state.

## Governing decisions / target invariants
Only decisions already fixed/approved.

## Completed work
### <item>
Status:
What changed:
Files:
Validation:
Runtime witness:
Non-guarantees:

## Current interruption / blocker
Observed facts:
Falsified premise / blocker:
Why execution stopped:

## Remaining work
Ordered continuation steps and dependencies.

## Validation state
Commands actually run and exact results; required validation not run.

## Open questions
Only unresolved questions that matter to continuation.

## Explicit non-guarantees
What must not be inferred from current success.

## Files / subsystems most relevant to resume
Navigation pointers.

## Resume instruction
Exact next action; do not say merely "continue".
```

## Handoff quality rules

### Objective
State the original engineering objective, not the last thing the agent was doing.

### Completed work
Tie claims to repository evidence.

### Validation
Record exact commands/results when important. "Tests pass" is insufficient for
high-risk work.

### Runtime witnesses
Distinguish a witness from an inference. State what it actually observed.

### Open failures
Keep current failures visible even if unrelated to the most recent edit.

### Dependencies
State what must happen before later steps can begin.

### Decisions
Carry only decisions actually made/approved. Do not promote suggestions.

### Open questions
Do not turn unverified hypotheses into a decision menu.

### Temporary probes
Say whether any instrumentation/debug code remains and whether it is production
or temporary.

# Side-investigation workflow

When a side investigation interrupts a parent task:

1. freeze the parent boundary in a handoff;
2. give the investigation only context it needs;
3. return an investigation result;
4. update parent facts/decisions only with established results;
5. resume parent at the exact prior boundary.

## Investigation result format

```markdown
# INVESTIGATION RESULT — <subject>

## Objective
## Verdict
OBSERVED / DEDUCED / HYPOTHESIS as appropriate.

## Observed facts
## Causal mechanism
## Hypotheses ruled out
## Changes made
## Validation
## Remaining unknowns
## Impact on parent task
## Repository state
## Resume data
```

# CONSUME mode

## Step 1 — Read project instructions
Read governing repository instructions/skills first.

## Step 2 — Verify repository identity
Confirm the handoff still matches current branch/HEAD/worktree/diff.

## Step 3 — Verify critical completed claims
Check the smallest set of high-leverage facts needed to resume safely.

## Step 4 — Reconcile discrepancies
Repository state wins. Mark stale handoff claims rather than bending current
reality to the handoff.

## Step 5 — Resume at exact boundary
Do not redo completed work unless verification falsifies it.

# Independent reasoning after handoff

A handoff transfers state, not authority to inherit the previous agent's causal
conclusions. Re-evaluate material assumptions when the next step depends on them.

# Context exhaustion

When context pressure grows, prefer a durable handoff before quality degrades.
Do not wait until critical details must be guessed from a lossy summary.

# Documentation ownership

A handoff is not a substitute for durable project documentation. If a decision,
contract, or user-facing behavior belongs in an ADR/spec/architecture doc, update
that owning artifact separately when requested/approved.

# Final self-check

Before producing a handoff:

- Does repo state match every "completed" claim?
- Are decisions separate from implementation?
- Are validation and runtime witnesses explicit?
- Are hypotheses labeled?
- Are blockers/falsified premises visible?
- Are unrelated local changes preserved?
- Is the next action exact?
- Could a fresh agent continue without reading previous chain-of-thought?

# Git safety

Do not commit, push, reset, clean, restore, or discard changes merely to make a
handoff neat.
