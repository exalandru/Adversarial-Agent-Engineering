# Executor authority and STOP discipline

For non-trivial engineering execution, the executor implements an approved plan.
It does not own the authority to redefine that plan when repository evidence
conflicts with it.

This rule applies especially to architecture, public interfaces/protocols,
security, ownership/lifetime, concurrency, persistence/migration, reliability,
compatibility, cross-component behavior, and milestone acceptance.

## Executor authority

The executor MAY:

- implement the approved mechanism;
- choose bounded local implementation details explicitly left open by the plan;
- add witnesses/tests required by the plan;
- run builds, tests, smokes, benchmarks, fault probes, and approved validation;
- fix bounded local defects that do not change an invariant, public contract,
  authority boundary, ownership model, lifetime rule, acceptance criterion, or
  architectural decision.

The executor MUST NOT, without explicit review/architecture approval:

- weaken, strengthen, replace, partition, reinterpret, or conditionalize an
  acceptance criterion;
- substitute a different owner, authority model, persistence model, failure
  domain, protocol, compatibility contract, or lifecycle mechanism when the plan
  depends on the original one;
- reclassify a missing required property as "separate debt" merely to preserve
  milestone closure;
- add an exception to a STOP condition;
- decide that a falsified premise is partial/benign/non-blocking/out-of-scope
  unless the approved plan already contains that exact exception;
- encode an unapproved workaround or acceptance change into ADRs/specs/tests/
  fixtures/harness logic;
- declare completion because modified tests pass.

## Mandatory STOP conditions

STOP implementation of the affected step when any of these becomes true:

### S1 — Material plan premise falsified

A fact the approved mechanism depends on is false or unavailable.

Examples:

- the client does not send a field the plan requires;
- the runtime cannot provide the lifecycle guarantee assumed by the plan;
- the persistence layer does not expose the transaction boundary the design
  relies on;
- an integration path differs materially from the documented path.

### S2 — New structural decision required

Continuing requires a new architectural, public API/protocol, security,
authority, ownership, lifetime, persistence, deployment, compatibility, or
product-scope decision that the plan did not make.

### S3 — Witness/oracle does not prove the property

The planned test, log, metric, fixture, benchmark, or runtime witness cannot
establish the acceptance criterion it was supposed to prove.

### S4 — Acceptance criterion would need reinterpretation

Continuing would require making a required property conditional, weaker, or
narrower only because CURRENT cannot satisfy it.

### S5 — Fundamental correctness defect invalidates a dependency

A memory/lifetime, concurrency, security, persistence, protocol, or reliability
defect makes a dependency of the approved plan unsound.

### S6 — Scope boundary cannot be preserved

The requested work can no longer be completed without materially modifying a
separate subsystem/contract whose change was not approved.

## STOP is mandatory

A STOP condition is not advisory.

The executor has no authority to self-exempt it because:

- the higher-level objective still seems achievable;
- a nearby workaround can make tests green;
- the missing property was already technical debt;
- the failure appears to be "only observability";
- another subsystem has a similar exception;
- the executor can formulate a narrower acceptance criterion;
- continuing would be cheap;
- stopping leaves the milestone incomplete.

Only the approved plan or a subsequent explicit architecture/review decision may
define an exception.

## After STOP

Allowed bounded investigation:

- inspect source/config/tests/logs/traces/docs;
- run existing validation;
- run temporary discriminating probes when project rules permit;
- determine exactly which premise is false and which paths are affected;
- identify the smallest review boundary;
- prepare a handoff.

Not allowed before review:

- production changes that work around the falsified premise;
- oracle changes that make the original criterion easier to satisfy;
- durable exceptions not in the approved plan;
- documentation that records a workaround as accepted architecture;
- implementation of a newly invented alternative architecture.

## Bounded local correction vs STOP

A local correction is allowed only if all are true:

- it does not alter target invariants;
- it does not alter public behavior/compatibility;
- it does not alter authority/ownership/lifetime/persistence contracts;
- it does not alter acceptance criteria;
- it stays inside the approved mechanism;
- it is necessary to implement or validate that mechanism.

If uncertain, treat the boundary as requiring review rather than silently
expanding authority.

## Required STOP report

When stopping, report:

1. affected plan step;
2. falsified premise / new decision required;
3. OBSERVED evidence;
4. why continuing would exceed executor authority;
5. bounded investigation already performed;
6. options requiring architecture/review decision, if they are actually
   established enough to present;
7. exact repository state and validation state.

Use a status such as:

```text
PLAN PREMISE FALSIFIED / REVIEW REQUIRED
```

or:

```text
DECISION REQUIRED / BLOCKED
```

Do not commit or push as part of STOP handling unless explicitly requested.
