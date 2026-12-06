---
name: adversarial-change-review
description: >
  Use when non-trivial or agent-produced work is reported complete and must be
  independently reviewed before closure. Verify an implemented change, working
  tree, patch, milestone, or handoff against its approved objective, target
  invariants, acceptance criteria, repository reality, and validation claims —
  especially for architecture, protocols/APIs, concurrency/lifetime, security,
  persistence, migrations, compatibility, distributed state, or reliability.
  Treat the executor report as claims to verify, not evidence. Attack both
  implementation and witnesses and return the weakest defensible verdict
  without silently repairing or redefining the plan.
---

# Adversarial Change Review

A completed diff is not evidence that the intended property holds.
A passing suite is not evidence that every claimed invariant was observed.
An executor handoff is not evidence.

The purpose is to try to falsify the completion claim before accepting it.

## Review depth

Two depths exist. Choose explicitly and state the choice in the output.

**FULL review** — mandatory when the change touches architecture, public
contracts, concurrency/lifetime, security, persistence/migration, distributed
state, reliability, or when the work was produced by another agent/model with
material claims. Run every phase.

**FOCUSED review** — allowed for bounded changes with no contract, authority,
ownership, lifetime, concurrency, persistence, or compatibility consequences.
Minimum irreducible core, in order:

1. reconcile repository identity (Phase 1);
2. acceptance ledger (Phase 3);
3. read the actual diff, including surrounding code (Phase 4);
4. attack the witnesses and check for oracle weakening (Phases 9-10);
5. explicit verdict (Phase 18).

Never use FOCUSED depth to skip a phase that the change's risk class makes
relevant. Filling every checklist heading with boilerplate is worse than
running fewer phases honestly: each phase must produce findings or an explicit
"nothing found, here is what I looked at", never a restated heading.

## Core review contract

The reviewer MUST independently establish:

1. what the approved work was supposed to guarantee;
2. what repository state exists now;
3. what changed relative to the relevant base;
4. what causal mechanism the implementation now provides;
5. what each witness/test actually observes;
6. which acceptance criteria are satisfied, partial, unsatisfied, or based on
   falsified premises;
7. what remains explicitly unproven.

Never weaken an acceptance criterion because implementation made it inconvenient.
Never strengthen a witness because its output sounds persuasive.
Implementation effort already spent is not evidence.

## Independence requirement

When reviewing work produced by another agent/model:

- do not adopt its causal explanation;
- do not adopt its DONE classification;
- do not adopt its interpretation of test output;
- do not adopt its claim that a premise was verified;
- do not infer correctness from confidence/detail/polished prose.

Use the handoff to locate claimed files, witnesses, commands, falsifiers, and
unresolved items. Verify against primary artifacts.

If reviewing your own implementation in the same context, call it a strict
self-review, not an independent review.

### Reviewing delegated work

When the executor is another agent you dispatched (a subagent, a coding CLI, a
background job) or a previous session:

- its final message, transcript, or report IS the handoff: claims to verify,
  never evidence — including "tests pass", "file written", "pushed", and every
  causal explanation it offers;
- verify with your own tools against the real repository: read the files, run
  `git status`/`git diff`, re-run the decisive tests yourself; do not ask the
  executor to confirm its own claims;
- read test counts per suite, not the last summary line: with several test
  targets the final `N tests` line may cover only the last suite, and a
  shrunken count there looks like missing tests (or hides them);
- for claimed external side effects (upload, publish, remote write), require a
  verifiable handle (URL, path, ID) and check it directly;
- when your re-run finds a gap in a reported fix, send it back to the same
  executor when possible (it keeps its probes and context), quoting the exact
  failing command and output, and re-verify its follow-up the same way;
- if the executor died mid-run (rate limit, abort, timeout), writes may have
  landed after its last message: inspect `git diff --stat` and treat its partial
  logs as hints, not results.

## Read-only evidence first

Do not fix while reconstructing evidence.

During the review phase:

- inspect;
- trace;
- compare;
- reproduce;
- run justified validation;
- use temporary probes only when necessary and allowed;
- record findings before modifying production code/docs.

If the user requested review+repair, finish and record the review boundary first.

Do not commit/push/reset/clean/restore/discard unless explicitly requested.

## Phase 0 — Governing instructions

Read:

1. applicable `AGENTS.md` / nested instructions;
2. always-on rules;
3. applicable skills;
4. approved objective/plan/ADRs/specification;
5. repository-local validation requirements.

Project instructions outrank the executor handoff.

## Phase 1 — Reconcile repository identity

Establish:

- current HEAD/base/branch/worktree when relevant;
- modified/untracked/staged state;
- unrelated pre-existing modifications;
- temporary instrumentation;
- generated/golden artifact changes;
- root/shared files the executor rewrote rather than extended (`.gitignore`,
  workspace manifests, CI config): diff them explicitly — a freshly written
  `.gitignore` can expose previously ignored files to the next commit;
- every file the handoff claims to have created actually exists (`git ls-files`
  / `ls` per claimed path): a generator re-run after the claim can delete it;
- whether handoff and repository still refer to the same tree;
- whether the tree mixes the reviewed change with OTHER uncommitted work (an
  earlier unreviewed step, the user's own edits). Prove the change stands
  alone before it is committed alone: `git worktree add <scratch> HEAD`, copy
  only the files the handoff claims, build and run the decisive tests there,
  remove the worktree. A green suite on the mixed tree does not show the change
  works without the other work.

If they contradict, repository state wins. Establish the real review base before
continuing.

## Phase 2 — Reconstruct review contract independently

Derive from:

1. user-approved objective;
2. governing spec/architecture/ADRs;
3. approved adversarial plan/acceptance criteria;
4. repository-local test requirements;
5. current code where factual premises matter.

Keep distinct:

- CURRENT;
- TARGET;
- MIGRATION;
- ACCEPTANCE.

Write each acceptance criterion as a falsifiable property.

Prefer:

> A tool advertised to the model can complete a namespaced round-trip through the
> real client dispatcher.

over:

> Namespace support works.

Prefer:

> A resource is released only after every in-flight user can no longer reference it.

over:

> Shutdown cleanup works.

## Phase 3 — Acceptance ledger

Create one row per required criterion:

| Criterion | Required witness | Evidence found | Verdict | Notes |
|---|---|---|---|---|

Verdicts:

- `ESTABLISHED`
- `PARTIAL`
- `NOT ESTABLISHED`
- `PREMISE FALSIFIED`
- `NOT REVIEWED`

Do this before reading the executor's narrative in detail when practical, to
reduce anchoring.

## Phase 4 — Review actual change set

Inspect:

- full relevant diff;
- surrounding code, not only changed lines;
- new/deleted paths;
- generated files;
- tests/fixtures/docs changed with implementation;
- version/config/manifest changes;
- error/failure/cancellation paths;
- cleanup/teardown;
- compatibility paths.

Search for missing code as well as bad code. Correctness often fails because a
necessary path was never updated.

## Phase 5 — Plan fidelity and scope drift

Classify each deviation:

### LOCAL IMPLEMENTATION DETAIL
Within an explicitly open plan choice; no invariant/contract changed.

### JUSTIFIED LOCAL CORRECTION
Bounded fix necessary to implement the approved mechanism without changing its
architecture/acceptance.

### PLAN DEVIATION
Mechanism or scope changed materially and requires review.

### PLAN INVALIDATED
Evidence falsifies a premise/criterion or requires a new architectural/public
contract decision.

Do not normalize a PLAN DEVIATION into local detail merely because it works.

## Phase 6 — Reconstruct causal paths

For each critical property, trace the actual path.

Examples:

```text
request
→ parse/validate
→ normalize
→ execute
→ completion
→ response
```

```text
resource publish
→ concurrent use
→ cancellation/owner failure
→ stop new use
→ drain
→ release
→ reuse
```

```text
authoritative mutation
→ cache update/invalidation
→ reader observation
→ stale state retirement
```

```text
client capability definition
→ model-visible representation
→ model call
→ parsed output
→ client routing
→ tool result replay
```

Printed/logged order is not necessarily causal completion.

## Phase 7 — Attack identity and attribution

When a criterion is identity-sensitive, verify the exact object/owner/request/
client/path being observed.

Common traps:

- aggregate counters attributed to one resource;
- "some request completed" used as proof that the target request completed;
- a registry entry mistaken for active ownership;
- a function name matched without namespace/version identity;
- a cache hit reported without exact prefix/model identity.

## Phase 8 — Attack resource/state coverage

Search all relevant classes/paths:

- allocation/acquisition;
- aliases;
- publication;
- cancellation;
- timeout;
- retry;
- teardown;
- restart;
- cache/persistence;
- generated/derived state;
- version/platform/profile variants.

Do not accept "cleanup works" when only one resource class/path was witnessed.

### Domain checklists

When the change falls in one of these domains, load the matching checklist from
`references/domain-checklists.md` and walk it against the diff:

- invertible commands and persisted undo history;
- real-time or latency-critical threads;
- event reducers with supersession (start / retry / at-least-once completions);
- file transformation pipelines (convert, export, render);
- content-addressed stores and installers;
- crash and fault-injection harnesses for storage.

## Phase 9 — Attack every witness/test oracle

For each witness ask:

1. What exact property does it observe?
2. Is the identity exact?
3. Could a wrong implementation pass?
4. Is presence confused with ordering?
5. Is ordering confused with causality/completion/durability?
6. Does missing evidence fail closed?
7. Is the witness implementation-independent enough?
8. Is the relevant matrix covered?
9. Is the test deterministic enough to support the claim?
10. Is a timeout/delay being used as proof of state?
11. Does it test the real integration boundary when compatibility is claimed?
12. Was the oracle changed at the same time as the implementation?

When a witness's value is load-bearing and it has never been seen to fail, run
`witness-verification` on it: mutate the implementation, watch the named test
go red, restore exactly. A mutation report written by the executor is a claim
to redo, not evidence. Before trusting a green mutation, confirm the mutation
changes behavior on the fixtures at all: an equivalent mutation (e.g. replacing
a scalar-order sort with a library sort that already orders by scalars) stays
green and proves nothing about the test.

### Executor claims of "pre-existing", "unrelated", or "flaky"

Never accept them on the executor's word; each is a claim about a tree you have
not measured.

- **"Pre-existing failure, unrelated."** Re-measure on the base in a separate
  worktree (`git worktree add <scratch> <base>`), never by stashing or checking
  out over the reviewed tree. A test that fails because a fixture or asset moved
  is not noise: find where it lives now, re-run with the path override, and if
  it passes, repoint the default in the same review. Otherwise the suite stays
  red and every later executor reports the same "pre-existing" failures,
  hiding new ones among them.
- **"Flaky, passed on rerun."** Re-run the named test in a loop yourself (≥ 8
  runs; release/optimized build if timing-sensitive) and read the failing
  iterations. Compare failure rates on the change and on the base, not single
  outcomes.
- **Fault-injection harnesses.** First check that the injected fault is one the
  real stack can produce. A harness that fabricates corruption no real crash can
  cause (e.g. truncating a write-ahead log inside the region already
  checkpointed) proves nothing about the product. Fix an unrealistic fault
  model in the harness; fix a realistic one in the product. Make the harness
  assert that most tamper iterations actually changed something, so narrowing
  the fault model cannot silently turn it into no-ops.

## Phase 10 — Oracle weakening

Review test/fixture/golden changes adversarially.

Flag:

- assertion deletion;
- narrowed inputs without rationale;
- broadened tolerances;
- new skips/xfails;
- architecture/version/profile exclusions;
- changed golden outputs that merely mirror implementation;
- missing-field fallback that turns a fail into zero/no-op;
- accepted-but-ignored behavior relabeled as support.

A green suite after oracle weakening is not acceptance.

## Phase 11 — Attack causal boundaries

Apply the causal boundary discipline defined in the governing `AGENTS.md`
working agreement. The conflations to check against the actual diff and
claims:

- containment vs detection vs recovery;
- ownership vs authority vs reachability;
- scheduling/publication vs completion;
- completion vs durability;
- mutual exclusion vs ordering/wakeup;
- retry vs idempotency;
- source of truth vs cache/replica;
- schema acceptance vs implemented semantics;
- process/package boundary vs failure/trust boundary;
- control plane vs data plane;
- smoke success vs long-run reliability.

Cite the specific boundary crossed in each finding.

## Phase 12 — Cross-path validation matrix

Identify relevant dimensions, e.g.:

- version/client/runtime;
- streaming/non-streaming;
- cold/warm/cache hit/miss;
- success/failure/cancel/retry;
- first/subsequent request;
- migration forward/backward;
- platform/profile/deployment mode;
- optional capability present/absent;
- resource available/disappears.

Do not infer one cell from another without a justified shared mechanism.

## Phase 13 — Search for missing code

Look for:

- callers still using old mechanism;
- teardown/error paths not migrated;
- stale schema/fixture/version metadata;
- compatibility adapters missing one direction;
- generated code not regenerated;
- docs claiming behavior not implemented;
- duplicate authorities/legacy paths left active.

## Phase 13A — Auxiliary independent code review

If an external/first-party code-review tool is available, it may be run **after**
independent reconstruction, as an additional bug-finding source.

Classify its findings:

- `CONFIRMED`
- `REJECTED`
- `NOT REVIEWED`
- `PLAN PREMISE FALSIFIED`

Do not delegate verdict authority to the auxiliary reviewer. Its silence is not
proof of correctness.

## Phase 14 — Documentation/historical integrity

Verify:

- docs match established behavior;
- historical ADRs are not rewritten to hide changed assumptions;
- "supported" vs "accepted/no-op" terminology is accurate;
- limitations/non-guarantees remain visible;
- release/milestone status is not marked complete before acceptance.

## Phase 15 — Attack headline conclusions first

Before polishing minor findings, try to falsify the largest claims:

- root cause fixed;
- fully compatible;
- durable;
- race-free;
- bounded;
- secure;
- migration complete;
- no regressions;
- long-running stable.

If a headline falls, prioritize that finding.

## Phase 16 — Findings

### BLOCKER
Required acceptance property not established, plan premise falsified, major
correctness/security/data-loss issue, or completion claim materially false.

### MAJOR
Serious defect/risk requiring changes but not necessarily invalidating the whole
plan.

### MINOR
Non-blocking cleanup/clarity/limited robustness issue.

### UNRESOLVED
Insufficient evidence to classify safely.

Every finding should include:

```text
ID / severity
Claim or criterion affected
Observed evidence
Why current evidence/implementation is insufficient
Concrete counterexample/failure mode
Required correction or evidence
```

## Phase 17 — Blocker vs separate debt

A finding is separate debt only if it does **not** invalidate:

- the approved mechanism;
- a required acceptance criterion;
- a material premise;
- a claimed completion statement;
- safety/correctness of the affected change.

Do not call something debt merely because it predates the change.

## Phase 18 — Overall verdict

### ACCEPT
All required criteria established; no blocking findings.

### ACCEPT WITH NON-BLOCKING FINDINGS
All required criteria established; only non-blocking findings remain.

### CHANGES REQUIRED
One or more required properties are not established but the plan remains valid.

### PLAN INVALIDATED
Material premise/mechanism/criterion is false or a new architecture decision is required.

### REVIEW INCOMPLETE
Required evidence/environment/artifacts are unavailable; do not infer acceptance.

## Required output

### Review boundary
Tree/base/scope reviewed.

### Acceptance ledger
One row per criterion.

### Blocking findings
Detailed evidence/counterexamples.

### Non-blocking findings
Clearly separated.

### Plan deviations / falsified premises
Explicit classifications.

### Validation audit
Commands/artifacts actually checked and what they prove.

### Auxiliary review audit
If used, classify external review findings.

### Documentation audit
Claims/history/limitations.

### Explicit non-guarantees
What acceptance does not prove.

### Weakest defensible conclusion
Final verdict and exact scope.

## Mandatory final checklist

Before accepting:

- I reconstructed the objective independently.
- I verified repository identity/current diff.
- I did not treat handoff as evidence.
- I built an acceptance ledger.
- I traced critical causal paths.
- I attacked identity/attribution.
- I attacked lifecycle/cancellation/retry paths.
- I attacked every important witness/oracle.
- I checked for oracle weakening.
- I applied causal-boundary distinctions.
- I checked relevant matrix variants.
- I searched for missing/stale code.
- I checked docs/history claims.
- I attacked headline conclusions.
- I did not confuse accepted/no-op with supported semantics.
- I did not self-grant exceptions to approved criteria.
- I stated what remains unproven.

## Git safety

A reviewer does not commit/push/reset/clean/restore/discard unless explicitly
requested.
