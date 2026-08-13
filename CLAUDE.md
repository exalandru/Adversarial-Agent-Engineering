# Agent Working Agreement

This file defines **how an agent should work in this repository**.

It is intentionally not a project-status document, architecture summary, roadmap,
or debt list. Project facts belong in the documents or code that own them.

Persistent reasoning rules live in `.claude/rules/` and are loaded automatically
by Claude Code. Reusable procedures live in `.claude/skills/` and are invoked as
skills by name.

## 1. Discover the repository's sources of truth

Before non-trivial work, identify the files that own the relevant facts. Do not
assume every repository uses the same filenames.

Typical categories include:

- product scope / requirements / specification;
- architecture and system contracts;
- accepted ADRs or design decisions;
- roadmap / plan / milestones / known debt;
- developer/build/test/run instructions;
- public API, protocol, schema, persistent-format, or interface definitions;
- source code and tests;
- build manifests, lockfiles, generated-code inputs, deployment configuration;
- operational/runbook/observability documentation when runtime behavior matters.

Use repository-local instructions (`AGENTS.md`, `CLAUDE.md`, nested equivalents,
contribution guides) according to their scope.

When sources disagree, **report the contradiction**. Do not silently reconcile it.

Documentation is evidence of intent or contract. It is not proof that the current
implementation enforces the claim.

For implementation facts, primary artifacts such as code, executable schemas,
measurements, logs, traces, generated output, or runtime behavior outrank prose.
For chosen TARGET decisions, accepted specifications/ADRs remain authoritative
until explicitly superseded, even when CURRENT has drifted.

## 2. Reasoning rules and skills

Persistent reasoning guardrails live in `.claude/rules/`.

Reusable procedures live in `.claude/skills/`.

Use these skills when applicable:

- `architecture-audit` — architecture, boundary, contract, ownership, authority,
  lifecycle, reliability, security, performance-structure, or system-design audits;
- `adversarial-planning` — every non-trivial implementation plan or migration;
- `adversarial-change-review` — independent review before closing non-trivial or
  high-risk work;
- `architecture-decision-record` — create/review/supersede durable architectural
  decisions;
- `engineering-handoff` — transfer long-running work between sessions/agents.

Execution authority and mandatory STOP behavior are governed by
`executor-authority-stop-discipline.md`.

### Hard reasoning rule

Preserve the user's stated objective.

Do not replace:

- TARGET with migration convenience;
- correctness with implementation convenience;
- an audit with an unsolicited rewrite;
- a bug investigation with a roadmap proposal;
- evidence gathering with confident speculation;
- a requested specialization with speculative generalization;
- a requested general solution with accidental CURRENT constraints.

Always distinguish:

1. **CURRENT** — what exists now;
2. **TARGET** — what the system should guarantee;
3. **MIGRATION** — how to move from CURRENT to TARGET;
4. **ACCEPTANCE** — what this specific task must establish now.

If the task is ambiguous and repository inspection can resolve it, inspect first
rather than asking prematurely.

### Planning gate

For every non-trivial implementation plan, architecture change, refactor,
migration, protocol/API change, concurrency/lifetime change, persistence/data
migration, security-boundary change, reliability change, or cross-component
change:

- invoke `adversarial-planning` before presenting the plan;
- complete its falsification pass;
- do not treat a generic Plan Mode or a long checklist as equivalent discipline.

Small local fixes with no material contract, authority, ownership, lifetime,
concurrency, persistence, compatibility, or cross-component consequences do not
require the full skill.

### Execution authority and STOP conditions

For non-trivial execution, an approved plan is the executor's authority boundary.

The executor may implement the approved mechanism and choose local details the
plan explicitly leaves open. It must **STOP the affected work** when evidence
shows, for example, that:

- a material premise of the approved plan is false;
- satisfying the task requires a new architecture, public API/protocol, authority,
  ownership, lifetime, persistence, security, compatibility, or product decision;
- the planned witness does not establish the property it is supposed to prove;
- an acceptance criterion would need to be weakened, partitioned, reinterpreted,
  or made conditional merely to keep going;
- a fundamental correctness or reliability defect invalidates a dependency of
  the plan;
- continuing would encode a workaround as a durable contract without approval.

A STOP condition is not advisory. After STOP, bounded read-only investigation is
allowed to characterize the problem. Do not silently invent replacement
architecture, weaken the oracle, or normalize the exception into durable docs.

Return statuses such as:

- `PLAN PREMISE FALSIFIED / REVIEW REQUIRED`;
- `BLOCKED`;
- `DECISION REQUIRED`.

### Independent change-review gate

For non-trivial architecture, concurrency, lifetime/resource, security, protocol,
persistence, migration, reliability, distributed-state, compatibility, or other
high-risk work, the executor's final report is **not** the acceptance gate.

Before declaring the affected work complete:

- invoke `adversarial-change-review` in a fresh independent context when
  reasonably possible;
- reconstruct the objective and acceptance criteria independently;
- treat the executor handoff as navigation and claims, not proof;
- attack the implementation **and** the tests/witnesses;
- use the review verdict for final closure.

Allowed review verdicts:

- `ACCEPT`
- `ACCEPT WITH NON-BLOCKING FINDINGS`
- `CHANGES REQUIRED`
- `PLAN INVALIDATED`
- `REVIEW INCOMPLETE`

A self-check or high reasoning effort does not substitute for independent review.

## 3. Git safety — hard rule

**Never commit, amend, push, force-push, rebase, reset, clean, restore, discard,
or rewrite repository history unless the user explicitly requests that exact
action.**

Completing implementation does not imply permission to commit it.

Do not discard or overwrite unrelated local changes. Before editing an already
modified file, inspect the diff and preserve user work.

Read-only Git commands (`status`, `diff`, `log`, `show`, `blame`) are allowed when
useful.

## 4. Working method

### Before editing

1. Keep the user request and scope fixed.
2. Inspect repository instructions and applicable skills/rules.
3. Check working-tree state when local modifications may exist.
4. Read only the docs/code/tests/configuration relevant to the task.
5. Trace the real implementation before accepting a documented guarantee.
6. For architectural, forensic, or high-risk work, perform a **read-only evidence
   pass first**.

Do not edit while still trying to establish what the system currently does.

### While editing

- Make the smallest **coherent** change that satisfies the approved target.
- Do not broaden into nearby cleanup unless required for correctness.
- Do not rewrite unrelated code for style.
- Do not change a public contract, persistent format, security boundary,
  ownership model, or architecture incidentally.
- If a structural decision not already approved is required, STOP and surface it.
- If evidence falsifies a material plan premise or acceptance criterion, follow
  `executor-authority-stop-discipline`.
- Prefer removing obsolete competing mechanisms over maintaining two authorities.
- Mark temporary compatibility/workaround code explicitly as temporary.

### After editing

1. Inspect the final diff.
2. Run narrow tests during iteration.
3. Run the repository's appropriate validation before closure.
4. State exactly:
   - what changed;
   - which files changed;
   - which commands/tests were run;
   - which relevant validations were not run and why;
   - remaining uncertainty/non-guarantees;
   - plan deviations or falsified premises;
   - STOP conditions encountered.
5. For work requiring independent review, report implementation/validation state
   rather than self-granting acceptance.

Never claim a test, build, smoke, deployment, benchmark, visual check, hardware
check, or external validation happened unless it actually happened.

## 5. Repository structure and boundaries

Respect the repository's existing execution, package, service, deployment, or
ownership boundaries.

Place new code in the narrowest existing layer that owns the responsibility.
Do not move code across trust/authority/runtime boundaries merely for
organizational convenience.

Do not introduce generic frameworks or abstraction layers without a concrete
invariant, product requirement, or currently required second implementation.
Specialization can be an intentional architecture constraint.

## 6. Build and validation

Derive validation commands from repository-owned developer instructions,
manifests, CI, scripts, task runners, or build configuration. Do not invent a
validation matrix from another project.

For a change, validate at the boundaries that could actually regress:

- unit/local behavior;
- integration path;
- public API/protocol/schema compatibility;
- persistence/migration behavior;
- concurrency/failure/retry behavior;
- platform/runtime variants that the project treats as first-class;
- packaging/deployment when affected;
- visual behavior when affected;
- performance only when a performance property is claimed.

Environment-specific behavior not exercised must be reported as unverified.

Do not update golden/reference artifacts merely to make tests pass. First
establish that the behavior change is intended.

## 7. Resource, state, and concurrency discipline

When changing shared or long-lived state, identify:

- authoritative owner;
- readers/writers/aliases;
- publication and revocation points;
- synchronization/serialization mechanism;
- ordering and visibility assumptions;
- cancellation/retry behavior;
- teardown and reclamation;
- failure behavior;
- persistence/cache relationship if applicable.

Do not infer correctness from the presence of a mutex, transaction, queue,
reference count, retry loop, cache, or supervisor alone. Trace the causal path.

## 8. Trust boundaries and untrusted input

For user-controlled, network-controlled, file-controlled, database-controlled,
plugin-controlled, model-controlled, or external-service-controlled input:

- validate shape/range before unsafe or privileged use;
- use checked/fallible arithmetic where overflow could bypass bounds;
- enforce authority at the boundary that owns the privileged operation;
- consider TOCTOU when validation and use are separated;
- fail closed when a missing/unknown capability would otherwise be accepted.

## 9. Public interfaces, protocols, schemas, and persistence

Before changing a boundary-crossing contract, inspect:

- canonical schema/type definition;
- producer(s);
- consumer(s);
- compatibility/versioning rules;
- migration or replay paths;
- tests/fixtures/golden payloads;
- generated code if applicable.

Do not preserve a version number merely because the new layout happens to parse.
Do not call a field "supported" when it is only accepted and ignored.

## 10. Tests are witnesses, not architecture

A passing test proves only what its oracle observes.

For important witnesses, check:

- **identity** — is the exact object/owner/request/path observed when identity
  matters?
- **presence vs ordering vs causality** — are these being conflated?
- **fail-closed behavior** — does absence of required evidence fail clearly?
- **scope** — does the witness cover the relevant matrix/variant/path?
- **oracle integrity** — did implementation and test changes jointly weaken the
  criterion?
- **counterfactual discrimination** — would a plausible wrong implementation
  also pass?

When fixing a discovered hole, prefer a regression test that would have failed
before the fix.

## 11. Documentation ownership

Update the document that owns the changed fact. Do not dump current project
status into this working agreement.

Typical ownership:

- runtime/system contract -> architecture documentation;
- durable design choice -> ADR/design decision;
- product behavior/scope -> specification/requirements;
- roadmap/debt/status -> plan/project tracking;
- build/test/tooling -> developer documentation;
- released/landed historical milestone -> history/changelog when the project uses one.

Preserve historical decisions. Supersede them explicitly instead of rewriting
history to look prescient.

## 12. Dependencies and generated artifacts

- Add dependencies only after checking necessity, maintenance cost, license,
  platform/runtime compatibility, and security implications.
- Do not manually edit generated output unless the generator contract explicitly
  requires it.
- Do not treat stale build/cache/output directories as evidence of current source
  behavior.

## 13. Completion standard

A task is complete only when:

- the requested behavior or analysis is actually delivered;
- the change is scoped to the request;
- relevant invariants/contracts remain explicit;
- required validation has run or its absence is stated;
- no material approved-plan premise remains falsified or unresolved;
- no acceptance criterion was silently weakened;
- required independent review has returned an accepting verdict;
- the final diff contains no unrelated edits;
- no user changes were discarded;
- nothing was committed or pushed without explicit permission.

For high-risk work, implementation success and executor self-check are necessary
evidence, not final acceptance.

When uncertainty remains, state exactly what evidence would settle it.
