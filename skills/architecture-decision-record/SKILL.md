---
name: architecture-decision-record
description: >
  Use when documenting an architectural decision, comparing alternatives,
  recording why a design was chosen, updating an ADR status, or checking that
  implementation/documentation still match an accepted decision. Create,
  review, revise, or supersede Architecture Decision Records (ADRs).
---

# Architecture Decision Record

An ADR records a durable decision and the reasoning that justified it at the
time. It is not a changelog, implementation diary, roadmap, or retrospective
rewrite of history.

## Core principles

### Preserve history

Do not silently rewrite an accepted ADR because implementation drifted,
assumptions changed, later evidence invalidated part of the reasoning, a better
design appeared, or terminology changed.

Instead amend status/context explicitly or create a new ADR that supersedes it.

### Record decisions, not implementation accidents

Keep distinct:

1. CURRENT;
2. DECISION;
3. TARGET invariant/property;
4. MIGRATION.

Do not turn CURRENT into DECISION merely because code exists.
Do not turn a migration step into final architecture.

### Evidence before rationale

For each material premise distinguish OBSERVED, DEDUCED, HYPOTHESIS, PREFERENCE.
Do not invent rationale after choosing a preferred solution.

If a premise is uncertain and affects the decision, say so and state its
falsifier.

### The decision must enforce something

State the property the decision is intended to establish.

Prefer:

> Each mutable object has one authoritative owner and bounded derived caches.

over:

> Introduce a manager service.

Prefer:

> Every advertised client capability has a complete routable round-trip.

over:

> Add compatibility support.

## Before writing

Inspect enough evidence to answer:

- What problem actually requires a durable decision?
- What does CURRENT do?
- Which constraints are real vs prototype accidents?
- Which invariants must TARGET guarantee?
- Which alternatives are credible?
- Has an earlier ADR already decided part of this?
- Does this amend or supersede another ADR?
- Which important assumptions could be falsified?

Do not modify code merely to make it agree with a proposed ADR.

## ADR structure

Follow the repository template if one exists. Otherwise:

```markdown
# ADR NNNN — <Decision title>

## Status
Proposed | Accepted | Rejected | Deprecated | Superseded by ADR NNNN

## Context
Facts, constraints, problem, relevant prior decisions.

## Decision drivers
Properties by which credible alternatives are judged.

## Alternatives considered
Mechanism, benefits, costs, rejected reason.

## Decision
The chosen mechanism and explicit target invariant(s).

## Consequences
Positive, negative, operational, migration, compatibility, security,
performance, maintenance consequences.

## Validation
How the decision's important premises/invariants can be witnessed.

## Open questions
Only unresolved questions that do not prevent the current decision.

## References
Primary artifacts, measurements, specs, issues, prior ADRs.
```

## Decision drivers

Use only drivers relevant to the decision, such as:

- correctness/enforceability;
- ownership/authority clarity;
- failure containment/recovery;
- lifecycle/resource safety;
- compatibility/versioning;
- persistence/durability;
- security/privacy;
- latency/throughput/memory;
- observability/testability;
- operational complexity;
- specialization vs generality when product scope makes it relevant;
- migration cost.

Do not let implementation convenience silently become the primary driver unless
explicitly required.

## Alternatives

Include only credible alternatives.

For each, explain:

- what mechanism it uses;
- which invariants it enforces or fails to enforce;
- why it was retained/rejected;
- important costs/non-guarantees.

Avoid strawman alternatives.

## Decision

The Decision section must be precise enough that a future reviewer can tell
whether implementation has diverged.

State:

- owner(s);
- boundary/boundaries;
- lifecycle/state model where relevant;
- compatibility/version behavior where relevant;
- failure/recovery behavior where relevant;
- explicit non-goals/non-guarantees when ambiguity would matter.

## Consequences

Do not write only benefits.

Include new complexity, operational cost, migration burden, performance cost,
failure modes, maintenance obligations, compatibility constraints, or future
work introduced by the decision.

## Validation

An ADR is not proven by writing it.

State what would validate or falsify important premises:

- integration test;
- captured protocol fixture;
- crash/restart test;
- concurrency stress/model-check;
- performance benchmark;
- migration rehearsal;
- real-client smoke;
- security review;
- production/runtime observation.

Be explicit when validation remains future work.

## Updating an existing ADR

### Implementation diverged, decision still stands
Record divergence separately; do not rewrite the original reasoning.

### Evidence changed
Add a dated/contextual note or create a superseding ADR if the changed premise
materially affects the decision.

### Decision changed
Create a new ADR and mark the old one superseded.

### Terminology changed only
Use a minimal clarification that preserves historical meaning.

### Evidence arrived after acceptance

When an accepted decision had an explicit unproven premise and a later
hardware, crash, performance, or interoperability witness proves it, add a short
**Validation note** to that same ADR: the observed scenario, the measurable
result, and any residual limitation. Do not create a new ADR — the decision did
not change.

When a new implementation choice changes persistence or user-visible semantic
boundaries (e.g. keeping volatile third-party state outside undo history),
create a separate ADR stating precisely which state is exempt, its durable
keying/lifecycle, and the invariant that keeps it from silently changing the
existing semantics.

### Accepted but not yet implemented, rules revised

Add a dated **Amendment N** section naming exactly which rules and invariants
it replaces, plus a status suffix ("amended: …") in the ADR and the index. The
original text stays readable above it.

## Converting a decision log to ADRs

When a project switches from a decision table (D1, D2…) to ADRs:

- one file per decision under the ADR directory (e.g. `docs/adr/NNNN-<slug>.md`),
  plus an index (number, title, status); keep the old numbering when possible;
- carry the measured evidence (benchmark tables, spike paths) into Context and
  Validation, and state what is NOT yet proven;
- grep every document AND code comment/config for the old ids
  (`\bD[0-9]{1,2}\b`) and the old file name, and rewrite them to ADR numbers —
  stale ids in comments survive otherwise;
- if an ADR is deleted before the repository is public, renumber the rest to
  leave no gap and rebuild the index from the files' own titles and statuses.

## Seeding ADRs from a sibling project

When a new project re-takes decisions already measured elsewhere:

- write them as this project's own ADRs, cite the sibling ADR and spike paths
  in References, carry the sibling's numbers into Context, and say in
  Validation that the premise must be re-witnessed on THIS implementation —
  another language or stack does not inherit the proof;
- re-check each alternative the sibling rejected against the new scope instead
  of copying the decision;
- a decision whose premise is unproven in the new context is **Proposed —
  premises to witness in <spike>**, with the exact witness scenario; never
  Accepted on the sibling's evidence alone;
- keep product intent and module layout in their own documents; ADRs reference
  them, never duplicate them.

## Decisions spanning several repositories

When one project centralizes something its siblings each do (storage, shared
code, updates):

- measure CURRENT across every sibling before writing (paths, formats, pinned
  dependency versions, actual overlap); a claimed saving or duplication without
  numbers is a HYPOTHESIS;
- choose locations and identifiers that stay valid for the strictest future
  distribution target, so a later move needs no migration; mark platform
  behavior as a premise to witness;
- remove the per-project variants in the decision (no hidden fallback) and give
  a grep gate in Validation that proves no second path remains;
- an ADR states the RULE that classifies items; the changing per-item list lives
  in a registry document the ADR points to — a list inside an ADR goes stale at
  the next item.

## Quality checks

Before finalizing:

- Is this truly a durable architecture decision?
- Are CURRENT/TARGET/MIGRATION distinct?
- Is the target invariant explicit?
- Are material premises evidenced?
- Are credible alternatives represented fairly?
- Are negative consequences included?
- Is specialization/generalization aligned with product scope?
- Is validation/falsification described?
- Does it preserve historical integrity?
- Does it avoid claiming implementation has already landed unless verified?
