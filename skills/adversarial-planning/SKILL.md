---
name: adversarial-planning
description: >
  Use before implementing or delegating any non-trivial engineering change:
  architecture, refactors, concurrency/lifetime, security boundaries,
  APIs/protocols, persistence/migrations, distributed state, reliability,
  build/deployment, compatibility, or any task where a plausible but incorrect
  plan could pass superficial review. Derive target invariants from verified
  repository evidence, evaluate credible designs, and attempt to falsify the
  preferred solution before presenting it. The approved plan then bounds the
  executor's authority, and becomes the brief when work is delegated.
---

# Adversarial Planning

A polished plan is not evidence that the plan is correct.

Spend more effort trying to falsify the plan than making the plan look complete.

Do not implement while using this skill unless the user explicitly requested
planning and implementation together or approved the resulting plan.

## Plan depth

Two depths exist. Choose explicitly and state the choice in the plan.

**FULL plan** — mandatory when the change touches architecture, public
contracts, concurrency/lifetime, security, persistence/migration, distributed
state, reliability, or spans components. Run every phase.

**FOCUSED plan** — allowed for bounded changes where the mechanism is already
constrained by existing decisions and no new invariant is introduced. Minimum
irreducible core, in order:

1. lock the objective (Phase 0);
2. verify the material premises against the repository (Phase 1);
3. state the invariants the change must preserve (Phase 2);
4. attack the acceptance witnesses (Phase 4.4);
5. implementation sequence with STOP conditions (Phase 6).

Never use FOCUSED depth to skip a phase the change's risk class makes
relevant. A phase must produce content or an explicit "not applicable because
X", never boilerplate.

## Phase 0 — Lock the objective

Determine:

1. What is the actual objective?
2. What must be true when finished?
3. Which properties belong to TARGET?
4. Which concerns are only migration constraints?
5. What is this task's ACCEPTANCE boundary?
6. Which requirements must not be weakened merely because CURRENT is far away?

Never silently replace:

- TARGET with MIGRATION;
- correctness with implementation cost;
- containment with recovery;
- authority with convention;
- ownership with reachability;
- durability with successful acknowledgement;
- completion with scheduling/publication;
- a passing test with proof of an invariant;
- requested specialization with speculative genericity;
- external defaults with deliberate architecture.

## Phase 1 — Establish facts

Inspect the repository before proposing a solution.

Classify material premises as:

- OBSERVED;
- DEDUCED;
- HYPOTHESIS;
- PREFERENCE.

Do not plan from filenames, comments, stale handoffs, or assumed architecture
when the real implementation can be inspected.

Reconstruct relevant causal paths. Generic examples:

```text
resource acquire
→ ownership
→ publication
→ use
→ revocation
→ drain/cancel
→ release
→ reuse
```

```text
request
→ validation
→ state transition
→ async work
→ completion
→ response
→ durable state (if applicable)
```

```text
authority grant
→ lookup
→ validation
→ operation
→ revocation
```

```text
source mutation
→ cache invalidation/update
→ publication
→ reader observation
→ stale-state retirement
```

```text
client request
→ adapter normalization
→ internal representation
→ backend execution
→ parsed result
→ wire response
```

Search for all relevant producers, consumers, owners, aliases, grants, lifetime
transitions, teardown paths, retries, failure paths, version/platform paths, and
asynchronous paths.

## Phase 2 — State target invariants

Use invariants, not feature names.

Prefer:

> A resource is reclaimed only after no in-flight operation can reference it.

over:

> Fix shutdown.

Prefer:

> Every request advertised as supported has a complete executable round-trip.

over:

> Add client compatibility.

Prefer:

> There is exactly one authoritative mutable source; caches are bounded derived state.

over:

> Add caching.

For each important invariant determine:

- state/resource concerned;
- owner;
- enforcement point;
- authority boundary;
- lifecycle;
- concurrency/ordering assumptions;
- failure/retry/cancellation behavior;
- compatibility/version implications;
- observable witness.

## Phase 3 — Generate credible designs

Produce at least two credible mechanisms when a material architecture choice
exists, unless repository decisions already constrain the choice to one.

For each design state:

- mechanism;
- invariant enforcement;
- ownership/authority;
- lifecycle;
- failure behavior;
- compatibility impact;
- operational complexity;
- validation approach;
- migration implications;
- speculative abstractions introduced.

Reject designs for causal reasons, not aesthetic preference.

Do not create alternatives merely to satisfy a template when only one viable
mechanism exists after established constraints.

## Phase 4 — Mandatory adversarial pass

This phase is mandatory for non-trivial/high-risk plans.

### 4.1 Construct counterexamples

For each retained invariant/design, ask how it fails under:

- duplicate request/event;
- stale state;
- reordered event;
- partial initialization;
- partial teardown;
- cancellation at every async boundary;
- retry after unknown completion;
- owner failure/restart;
- client disconnect;
- resource exhaustion;
- cache eviction/invalidation;
- version mismatch;
- malformed/untrusted input;
- concurrent mutation;
- late completion after logical cancellation;
- rollback/restart/crash where persistence applies.

### 4.2 Attack boundary cases

Inspect exact transitions at:

- empty/zero/full/max values;
- first/last item;
- cold/warm state;
- missing/unknown capability;
- absent optional subsystem;
- version boundaries;
- restart/reconnect;
- external resource disappearing;
- timeouts and backpressure;
- migration boundaries.

### 4.3 Separate independent mechanisms

Do not allow one mechanism to stand in for another. Apply the causal boundary
discipline defined in the governing `AGENTS.md` working agreement. Conflations
to check:

- retry != idempotency;
- containment != recovery;
- mutual exclusion != ordering/wakeup correctness;
- cache identity != source-of-truth authority;
- accepted schema != implemented semantics;
- request ordering != backend completion;
- encryption != authorization;
- process separation != authority separation;
- passing smoke != long-run reliability.

### 4.4 Attack tests/witnesses

For every acceptance witness ask:

- What exact property does it observe?
- Does identity matter?
- Could a plausible wrong implementation also pass?
- Does it prove presence, ordering, causality, durability, or only one of them?
- Does the oracle fail closed when evidence is missing?
- Is the relevant version/platform/runtime/path matrix covered?
- Did the plan accidentally make implementation and oracle share the same bug?

If no witness can establish a required invariant, the plan is incomplete.

## Phase 5 — Dependencies and blockers

Classify discovered issues as:

### BLOCKER
A prerequisite whose absence makes the planned mechanism or acceptance criterion
invalid.

### SEPARATE DEBT
A real issue that does not invalidate the planned mechanism or required witness.

Do not reclassify a blocker as debt merely to preserve scope.

If a material premise is already falsified during planning, do not present an
implementation plan that pretends otherwise. Present the decision/blocker first.

Before labelling something a blocker, search the repository for a sibling
component that already solved the same problem and reuse that mechanism: a
"new mechanism" blocker the codebase already answers wastes a decision round.
For a capability limit (a component too costly above some size), offer the
scope-limiting option explicitly beside any engineering option.

Do not schedule a mechanism into a contract step before its second real
consumer exists (a one-of-N selection with only one implementation, tests with
fake variants): place it in the step where the second real consumer lands, so
it is built and witnessed against real code, not a stand-in.

Before planning a change in a sibling repository, check its working tree
(`git status --short`). If it holds someone else's uncommitted work, do not
edit or build in that tree: produce the needed artifact from a separate
worktree of its HEAD plus the minimal patch, and schedule the same patch into
the sibling for after that work is committed.

## Phase 6 — Build implementation sequence

Sequence work so each step has:

- one coherent causal purpose;
- explicit files/subsystems likely affected;
- invariant established or prerequisite created;
- tests/witnesses added with the mechanism;
- STOP conditions;
- dependencies on earlier steps;
- rollback/removal of superseded paths where appropriate.

Prefer early proof of architectural premises before expensive downstream work.

Avoid long sequences where all validation happens only at the end.

Sequence so every step leaves a working system. When data moves to a new home,
split it: first the new home works for data that already uses it while the old
path stays untouched; then a separate step migrates the old data and removes
the old path. A single step that does both leaves the system half-broken if it
is interrupted or rejected.

**Rewrite/port plans** (old implementation → new stack): build a behavior
inventory of the old implementation from its source (commands, keymaps,
completions, menus, background jobs, file handling) before writing steps, and
map each item to a step or an explicit "dropped" decision. Behavior absent from
the specification or mockups is the behavior that gets silently lost. Sequence
so a usable slice exists early (the main workflow around the first proven
core) rather than polishing secondary features first.

**Persistence, migration, and cross-process state:** decide the mechanism in
the plan — executors implement a wrong order faithfully and write tests that
pin it. Recurring decisions (crash-safe multi-file write order, lazy format
upgrades, kill-safe migration convergence, shared containers with one live
owner, cross-process locks/leases/garbage collection):
`references/persistence-and-migration-patterns.md`.

## Phase 7 — Required plan format

### Objective
What this work must accomplish.

### Current state
Only verified facts relevant to the plan.

### Target invariants
Precise falsifiable properties.

### Decisions
Chosen mechanism and why alternatives were rejected.

### Blockers discovered
Blockers vs separate debt.

### Implementation sequence
For each step:

```text
Step N — <title>
Purpose:
Mechanism:
Files/subsystems:
Invariant/witness:
Dependencies:
STOP conditions:
Validation:
```

### Validation matrix
List relevant variants such as versions, platforms, modes, cold/warm, failure
paths, streaming/non-streaming, migration directions, or feature profiles.

### Remaining non-guarantees
Properties intentionally not established by this plan.

### Documentation
Which durable docs/ADRs/specs must change and why.

### Risks
Only concrete risks with mitigations/falsifiers.

## Phase 8 — Final adversarial self-review

Before presenting the plan:

1. What premise is most likely false?
2. What would falsify the chosen architecture?
3. Did I inspect the real integration boundary?
4. Did CURRENT leak into TARGET?
5. Did migration convenience choose the architecture?
6. Did I conflate independent mechanisms?
7. Does each acceptance witness prove its claimed property?
8. Could implementation and tests collude to go green incorrectly?
9. Are failure/cancel/retry/restart paths covered?
10. Are ownership, authority, and lifetime explicit?
11. Is the cache/replica/source-of-truth relationship explicit where relevant?
12. Are unknown capabilities fail-closed where required?
13. Did I introduce abstraction only for hypothetical future use?
14. Are STOP conditions clear enough for an executor to obey?
15. What remains explicitly unproven?

## Resolve ambiguity before execution

Resolve every ambiguity you notice while writing the plan or a brief before
execution starts: amend the specification/plan and state the rule. A line saying
"implement the literal reading and report it" hands a contract decision to the
executor and pins its guess in tests.

An open-ended answer from the decision owner ("free to redesign the format")
does not hand the design to the executor: derive the concrete mechanism
(layout, naming, versioning, migration of old data), write it into the plan as
a decision, and show it to the owner for veto before execution.

## Execution after approval

Once approved, the executor's authority is bounded by this plan and the
"Executor authority and STOP discipline" section of `AGENTS.md`.

Do not silently redesign during execution when evidence falsifies a premise.

A review finding that belongs to a LATER step (e.g. a race only a later
component will expose) goes into that step's plan text immediately, with the
mechanism decided; otherwise the later step is executed without it.

### Delegation brief

When the plan is executed by another agent (a subagent, a coding CLI, a
background job), the approved plan becomes the brief. The executor knows
nothing outside it, so the brief must carry the authority boundary itself.
Write the plan to a file in the repository and pass its path rather than
pasting it: the plan survives the session and the executor reads the
authoritative text. Include verbatim:

1. the objective, target invariants, and acceptance criteria (falsifiable
   form);
2. the implementation sequence with per-step STOP conditions;
3. this authority clause:

```text
You are the executor of this approved plan. You may implement the approved
mechanism and choose local details the plan explicitly leaves open. You MUST
STOP the affected work and report — instead of continuing — when:
- a material premise of this plan turns out to be false;
- continuing requires a new architectural, API/protocol, security, ownership,
  lifetime, persistence, or compatibility decision this plan did not make;
- a planned test/witness cannot establish the property it was supposed to
  prove;
- an acceptance criterion would need to be weakened, narrowed, or made
  conditional to keep going.
On STOP, report: the affected step, the falsified premise or required
decision, the observed evidence, and the exact repository state. Do not
weaken tests, do not encode workarounds, do not commit or push.
```

Review the executor's result with `adversarial-change-review`; its report is
claims, not evidence.

If an executor dies mid-run (rate limit, abort, timeout), dispatch a fresh one
with the dead run's transcript, the files it left on disk, and the instruction
to re-measure every acceptance criterion itself: partial logs are hints, not
results.
