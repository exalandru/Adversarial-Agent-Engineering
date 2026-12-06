---
name: architecture-audit
description: >
  Use when asked whether a design is sound, what the target architecture
  should be, what structural defects exist, whether an ADR remains correct, or
  how CURRENT differs from TARGET. Audit a software/system architecture
  against its stated objective, contracts, boundaries, ownership, authority,
  lifecycle, concurrency, persistence, compatibility, reliability, security,
  observability, performance structure, and accepted decisions. Preserve the
  user's stated objective and never replace a target-architecture question
  with migration priority or prototype convenience.
---

# Architecture Audit

## Mission

Audit the architecture as a system of enforceable contracts, not merely as a
codebase that must pass its current tests.

The primary obligation is:

> Answer the architectural question the user actually asked.

Do not silently substitute:

- cheapest implementation now;
- smallest diff;
- preservation of current structure;
- current test-harness limitations;
- hypothetical genericity;
- migration order;

for the requested objective.

## 1. Objective lock — mandatory

Classify the task internally as one primary type:

1. **TARGET** — What should the long-term architecture guarantee?
2. **AUDIT** — What is structurally wrong, fragile, accidental, or missing now?
3. **MIGRATION** — In what order should CURRENT move toward an already chosen TARGET?
4. **BUG** — What mechanism explains a concrete failure?
5. **PERFORMANCE** — What is measured slow and which structural cause matters?
6. **DOCUMENTATION** — Which claims/decisions/specifications contradict reality?

If the user states an objective, that objective wins.

### Required behavior by task type

**TARGET**
1. target invariants;
2. architecture that enforces them;
3. boundary/ownership/lifecycle reasoning;
4. CURRENT gaps;
5. migration only if requested/useful.

**AUDIT**
1. observed CURRENT;
2. defects/risks;
3. violated/missing invariants;
4. desired correction;
5. priority separately.

**MIGRATION**
1. restate chosen TARGET;
2. identify dependencies;
3. sequence changes;
4. distinguish temporary bridges from architecture.

**BUG**
1. observed facts;
2. candidate mechanisms;
3. discriminating tests;
4. smallest sufficient fix;
5. architectural consequence only after mechanism is established.

**PERFORMANCE**
1. measurements;
2. bottleneck;
3. target performance property;
4. alternatives/tradeoffs;
5. optimize only measured paths.

## 2. Keep independent concepts separate

Apply the causal boundary discipline defined in the governing `AGENTS.md`
working agreement, and explicitly separate where relevant:

- containment / detection / recovery;
- ownership / authority / reachability;
- control plane / data plane;
- package boundary / process boundary / failure domain / trust boundary;
- source of truth / cache / replica / derived state;
- acceptance / scheduling / completion / durability / reclamation;
- mutual exclusion / ordering / visibility / wakeup / cancellation;
- CURRENT / TARGET / MIGRATION / ACCEPTANCE;
- correctness / performance;
- testability / runtime architecture;
- code reuse / shared authority;
- external defaults / project decisions.

Do not justify an authority-sharing or failure-domain decision merely because
components implement one interface or reuse code.

Do not preserve a worse runtime design solely because the current test harness
cannot observe the better one.

## 3. Evidence discipline

For each important conclusion classify evidence as:

- **OBSERVED** — source/config/test/trace/measurement/spec/primary artifact;
- **DEDUCED** — necessarily follows from named observations;
- **HYPOTHESIS** — plausible, with a falsifier;
- **PREFERENCE** — architectural/product judgment.

Documentation is a claim, not proof of implementation.

### Evidence priority

Use project-specific source-of-truth ownership. Typical evidence, when relevant:

1. governing repository instructions;
2. accepted specifications/ADRs;
3. canonical public schemas/interfaces;
4. source code;
5. tests/fixtures;
6. build/deployment configuration;
7. runtime logs/traces/metrics;
8. generated artifacts/binaries;
9. upstream dependency or platform specifications.

For high-risk claims, cross-check multiple independent boundaries when possible.

Examples:

- schema + producer + consumer;
- lifecycle code + cancellation/teardown path + test;
- transaction code + storage semantics + crash/restart witness;
- protocol adapter + captured wire fixture + real client smoke;
- concurrency logic + interleaving witness + sanitizer/model-checker where available.

## 4. Read-only audit first

Before recommending edits:

- inspect governing docs/ADRs;
- reconstruct relevant flows;
- identify owners and aliases;
- map state transitions;
- inspect failure/cancellation/teardown;
- inspect relevant tests and what they actually prove;
- identify cross-platform/runtime/version paths that matter;
- inspect real integration boundaries when compatibility is claimed.

Do not repair while still reconstructing CURRENT unless the user explicitly asks
for audit+repair and the review boundary has been recorded first.

## 5. Mandatory architecture checks

Apply only the checks relevant to the system, but do not omit a relevant category.

### Ownership and authority

For each important mutable resource/state:

- authoritative owner;
- who may mutate it;
- how authority is granted/revoked;
- aliases/readers;
- lifecycle;
- failure behavior;
- what happens when owner dies/restarts;
- whether ownership is unique where required.

### Interfaces and protocol boundaries

Verify:

- canonical schema/type;
- actual wire/runtime form;
- producer and consumer assumptions;
- unknown-field/tool behavior;
- version negotiation;
- accepted-vs-implemented semantics;
- replay/retry/idempotency;
- error mapping;
- compatibility fixtures against real clients when applicable.

### Resource lifetime

Trace:

```text
acquire
→ initialize
→ publish
→ use
→ stop new use
→ drain/cancel in-flight use
→ detach
→ release
→ reuse
```

Check every early-return, failure, cancellation, timeout, restart, and teardown path.

### Concurrency and async state

Identify:

- all contexts/tasks/threads/processes touching state;
- synchronization mechanism;
- ordering/visibility assumptions;
- lost-wakeup or missed-notification opportunities;
- cancellation races;
- retry duplication/idempotency;
- queue bounds/backpressure;
- shutdown behavior.

### Persistence and caches

Identify:

- source of truth;
- transaction/durability boundary;
- cache identity and invalidation;
- crash consistency;
- migration/versioning;
- stale state behavior;
- replay/recovery semantics;
- memory/disk bounds.

### Security/trust boundaries

Identify:

- untrusted inputs;
- authentication/authorization boundary;
- privileged operations;
- secret handling;
- validation/TOCTOU;
- fail-open/fail-closed behavior;
- plugin/tool/external-service authority.

### Failure and recovery

For each important component/resource:

- failure containment;
- failure detection;
- recovery/restart;
- duplicate/retry behavior;
- state reconstruction;
- orphaned resources;
- downstream notification.

### Observability and tests

For each claimed invariant:

- what witness observes it;
- whether identity matters;
- whether ordering/causality is actually observed;
- whether a wrong implementation could pass;
- whether missing evidence fails closed;
- whether the relevant matrix/path is covered.

### Performance structure

Only when performance matters:

- establish measurements;
- identify hot path;
- distinguish cold/warm/cache effects;
- inspect queueing and concurrency;
- check memory-growth/bounds;
- avoid redesign based on intuition alone.

### Specialization and scope

If the product is intentionally specialized:

- ensure abstractions do not erase useful domain assumptions;
- reject speculative multi-backend/multi-client frameworks;
- keep genericity only where a real boundary requires it.

If the product is intentionally general, verify the general contract is actually
implemented across supported variants rather than claimed from one example.

## 6. Adversarial review before recommendation

For every major recommendation:

1. State the invariant it establishes.
2. Construct at least one credible counterexample.
3. Identify what prevents that counterexample.
4. Check failure/cancellation/restart.
5. Check stale/duplicate/late events.
6. Check CURRENT dependencies that could make migration unsafe.
7. Check whether a simpler mechanism enforces the same invariant.
8. Check whether the recommendation adds speculative abstraction.
9. State remaining non-guarantees.

If the design survives only by assuming a fact not established at the real
integration boundary, keep it as a hypothesis/decision pending evidence.

## 7. Forbidden shortcuts

Do not:

- infer implementation from documentation alone;
- infer compatibility from successful parsing alone;
- call an ignored field/tool supported;
- equate process/package boundary with trust/failure boundary;
- infer durability from request success;
- infer completion from scheduling/publication;
- infer correctness from no crash;
- infer causality from log order;
- generalize one environment/version to all supported ones without evidence;
- preserve architecture solely because tests are built around it;
- invent a universal framework when specialization is a requirement.

## 8. Required output

Use this shape unless the user asks otherwise:

### Verdict
Short direct answer to the actual objective.

### Target architecture / required invariant
State TARGET independently from CURRENT.

### Why
Causal/architectural reasoning.

### Current gap
Observed mismatch between CURRENT and TARGET.

### Evidence
Mark important claims OBSERVED / DEDUCED / HYPOTHESIS / PREFERENCE where useful.

### Findings
For each material finding:

```text
[ID] Title
Severity: Critical / High / Medium / Low
Status: OBSERVED / DEDUCED / HYPOTHESIS / PREFERENCE
Affected invariant:
Evidence:
Causal mechanism:
Counterexample/falsifier:
Recommendation:
Non-guarantees:
```

### Migration
Only if requested/useful; keep separate from TARGET.

### Unknowns / falsifiers
State what evidence would settle remaining uncertainty.

## 9. Whole-project re-orientation audit

When someone returns to a dormant project and asks "where did I stop, what is
wrong, what next?" (often bundled with a redesign or a stack-change question):

1. **Reconstruct the stopping point first.** `git status`, branch, recent log,
   then the process artifacts at the root (plans, briefs, reports, handoffs).
   Check ignored files too (`ls -a`): globally ignored artifacts do not show in
   `git status`. Lead the answer with any unfinished uncommitted work — it is
   the owner's first concern.
2. **Re-run every gate yourself** (typecheck, lint, unit, build, end-to-end). A
   weeks-old report's green is a claim, not today's state.
3. **Check that the governing agent files exist on disk** (`AGENTS.md`, skills,
   tool-specific instruction files). Ignored files can vanish without git
   noticing, and plans that cite them silently lose their authority.
4. **Diff documentation against the tree.** For every test, file, or command a
   README or design doc cites, check it exists; `git log -S '<name>'` tells
   whether it was deleted (the doc went stale) or never existed (the doc was
   aspirational).
5. **Look at the running product before judging UX.** Capture the real build in
   each major view and critique from what is on screen, not from the code.
6. **Stack-change questions:** name what the current stack gives for free that
   the target must rebuild, and where the risk concentrates. Never invest in a
   redesign in the stack being abandoned; once the change is decided, freeze the
   old stack.
7. **Close with the decisions the owner must take**, each with one-line options
   and a recommendation.

Keep the audit read-only; findings get a severity table, not fixes.

## 10. Target-architecture proposals for stakeholders

When the TARGET is a proposal someone will present (consulting audit,
platform redesign):

1. Read the existing audit/decision documents first; restate settled choices as
   decided, never re-open them silently.
2. Write in the language and conventions of the existing documents.
3. Open with a numbered guarantees table (G1..Gn): each guarantee and the
   current defect it fixes. Every later choice cites a guarantee; a choice that
   serves none is outside the foundation.
4. Close with a decisions table: subject · options · recommendation. When a
   decision is taken, mark it decided in place (with the date) and drop the
   alternatives from the body.
5. State the non-guarantees of the chosen style (e.g. a modular monolith is a
   shared failure domain) instead of hiding them.
6. Verify platform constraints and library licenses against current vendor
   documentation before recommending them — including whether a library's
   native dependencies run on the chosen host. A wrong "free" or "runs
   anywhere" claim gets retracted later, publicly.
7. When the owner picks an operational answer over an engineering one (deploy
   windows instead of state persistence), record it as decided and keep the
   engineering option as "addable later without architecture change". Default
   to the zero-infrastructure version that matches what the legacy already
   does; add a component only when a named requirement forces it, and name the
   requirement.
8. If a desired behavior depends on undocumented platform behavior, state it as
   the target AND schedule a short measurement with a named fallback, instead of
   promising or rejecting it.
9. When asked "what is the difference between X and Y", answer with a
   criterion table weighted by the owner's actual case (existing estate,
   compliance needs, team skills), then one recommendation — not a generic
   comparison.
10. Do not publish capacity/staffing multipliers the owner has not endorsed;
   present every option the owner is likely to pick as a viable plan with
   conditions, never as a strawman.

## 11. Final self-check

Before answering:

- Did I answer the user's actual objective?
- Did I separate CURRENT/TARGET/MIGRATION/ACCEPTANCE?
- Did I verify material premises?
- Did I distinguish ownership/authority/reachability?
- Did I trace lifecycle and failure paths?
- Did I inspect the real integration boundary for compatibility claims?
- Did I attack the tests/witnesses?
- Did I infer cause from symptom disappearance?
- Did I accidentally generalize or specialize against the stated product scope?
- Did I state non-guarantees?
- Can I name an observation that would falsify each major conclusion?
