---
name: witness-verification
description: >
  Use when a test, log marker, metric, benchmark, or fault-injection probe is
  load-bearing evidence for a property and has never been seen to fail — before
  relying on it, before recording a property as covered, when a plan claims a
  witness, or when someone else reports mutations. Prove the witness
  discriminates by mutating the implementation (never the oracle), watching the
  named test go red, and restoring exactly; treat green mutations as findings.
---

# Witness Verification

A test that has never been shown to fail is a claim, not a witness.

This procedure answers one question about each witness: **would a plausible
wrong implementation still pass it?** Answer it by writing the wrong
implementation and watching.

It is cheap, and it routinely finds that a property everyone believed covered
has no witness at all. That discovery is the valuable output, not an obstacle.

The governing rules are the "Tests are witnesses, not architecture" and
"Epistemic closure" sections of `AGENTS.md`. This skill is the procedure.

## When to use

- before relying on a test that protects an invariant;
- when a plan or a handoff claims a witness for a property;
- when another agent or colleague reports mutation results (redo them);
- before recording a property as covered in an architecture doc, ADR,
  non-guarantee ledger, or review;
- when a test has never been seen to fail — that alone is the trigger.

Skip it for tests whose failure mode is trivially visible (a compile error, a
missing file) and for throwaway scratch code.

## 1. First, prove the harness reaches the test

A test the build never compiles or never selects is the limiting case of an
unproven witness: the suite passes, the summary looks healthy, and the
assertion was never evaluated.

1. **The count must move.** Note the total before adding tests and after. New
   tests that leave the total unchanged did not run. With several test targets,
   read the count per suite.
2. **Your test's name must appear in the runner's output.** A passing summary is
   not evidence about *your* test.

Whatever declares which targets are tested (`test = false`, `--lib` vs
`--bins`, a test-path glob, a `testMatch` pattern, a package init that does not
import the module) can exclude a file silently. A pure function that needed a
dead-code suppression to satisfy the linter is usually in a file nothing tests.

## 2. The loop

For each witness whose value you need to establish:

1. **Snapshot** the file you will mutate (byte copy + hash), fresh for each
   round.
2. **Apply one mutation** to the implementation — the specific defect the
   witness exists to catch. Anchor on a string you asserted is unique
   (`count(anchor) == 1`); a non-unique anchor silently mutates several sites.
3. **Confirm the build actually recompiled** the mutated unit (see
   `references/mutation-sweeps.md`): an incremental build that judges the source
   up to date exits zero and runs the old binary.
4. **Run and record which tests failed, by name.** "It went red" is not enough:
   the *right* test must go red, and ideally only it. A mutation that reddens
   your test and four neighbours proves the codebase noticed, not that your
   assertion did — narrow it until the failing set is attributable.
5. **Restore by the exact inverse** and verify by hash or `diff` against the
   snapshot, never by the success of a string replacement (a formatter run
   between apply and restore makes the anchor stale).
6. **Persist the evidence** when the claim will be published: keep the red and
   green logs side by side under predictable names. A red you watched and did
   not persist is, to the next reader, a red that never happened.

### Never revoke a mutation with version control

`git checkout -- <file>`, `git restore`, `git reset`, and `git stash` discard or
displace **every** uncommitted change in the file or tree, including unrelated
work. `git stash … && git stash pop` is reversible only as a pair: a timeout or
a failing command between the halves leaves the tree bare. If a stash ever ran,
check `git stash list` immediately.

To measure behavior at another commit, use a separate worktree:

```bash
git worktree add <scratch>/base <commit>
cd <scratch>/base && <run the witness N times>
git worktree remove <scratch>/base --force
```

### Mutate the implementation only

Where a test holds an expected table beside the code, changing *both* sides
makes the oracle move with the code; the test passes by construction and will
never fail again. Freeze the expected values. Never "fix" a failing test by
editing it into agreement with the code it was written to check.

### Mutate the real module, never a copy

Mutating a copy in a scratch directory proves nothing when the tests import the
original. Patch in place with a byte-level backup.

### Choose mutations that can discriminate

- **Predict the effect before running it.** Compute the error the mutation
  should produce. An observed effect far below the prediction means the mutation
  missed (or was equivalent); far above means it hit something coarser.
- **Reject equivalent mutations.** A mutation that does not change behavior on
  the fixtures (replacing a sort with a library sort that already produces the
  same order) stays green and proves nothing. Pick one that cannot be
  equivalent.
- **A mutant that does not compile is not evidence.** Rewrite it as a
  compilable near-miss: drop exactly one conjunct, flip exactly one comparison.
  That is also the realistic defect.
- **Mutate the mechanism named by the defect**, not an adjacent guard. Trace the
  bad value to the consumer that would misuse it and mutate that boundary.
- **Mutate the production hand-off as well as the helper.** If removing the
  value at the real call site stays green because the test supplies that value
  itself, the test proves only its own wiring.

## 3. Shape the observable so satisfying it means something

The failure is vacuous satisfaction: asserting the *presence* of something that
is present either way.

| vacuous | load-bearing |
|---|---|
| field/key is present in the output | a record emitted only on the real path |
| endpoint returns 200 | response body asserts the specific state |
| metric is registered | metric's value crossed a threshold |
| log line matches a prefix | line names the outcome, not the operation |
| `result.is_ok()` | the value the ok path produces |

**The tell:** you can describe a broken implementation that still satisfies the
assertion. If "the feature is disabled entirely" is one of them, the assertion
is about plumbing. When an exact value is nondeterministic, the assertable
claim is usually `> 0`, not "is printed".

The mirror trap: **require a marker only where it is reachable.** Scope it to
configurations that can produce it, and state why each exclusion is a property
of the configuration. An exclusion whose reason you cannot state is usually a
witness you weakened.

**Build fixtures through the same code path the subject reads them with** (the
real encoder, the real layout), never with a convenient container of the right
total size. An "unused"/"never read" compiler warning on a line your test
depends on is a finding, not noise.

### Fixtures that share one shape

Before concluding a path is covered, ask whether every fixture shares a
property the code does not require (every transfer one unit, every buffer
contiguous, every offset aligned, every id below a width boundary, every origin
at zero). Measured uniformity is a fact about one run, never a contract.

**A conjunctive guard needs one fixture per term.** For `if (A && B)` (or a
validator collecting several rejection reasons), a fixture that violates every
term cannot tell which term is load-bearing. Add one fixture violating only `A`,
one violating only `B`, and keep the realistic all-violated case too.

### Implementations sharing a convention

A test asserting that N implementations **agree** is evidence only if one of
them could have disagreed. If all share a convention the contract does not
require, the cross-check passes by construction. Write the Nth implementation
from the specification, not from the N−1 in the tree; once a genuinely
divergent implementation exists, assert the divergence.

The cheapest audit, before any probe: tabulate what state each implementation
**carries** (one column per implementation, one row per piece of state the
contract implies). A missing cell is often a real defect no test can reach. It
is a finding to report, not a repair to improvise.

### Fault injection: where you arm decides what you witness

Arm on the last step before the property can break — the instant after which
every remaining step is what the fault would prevent. Armed earlier, the
operation aborts before doing the damage, and the checker's honest "nothing
broke" reads like a missing feature. Read the operation's step sequence first;
**assert the injection actually fired**; arm on the medium's own state, not on
a write count that changes whenever the implementation does.

When writing the next witness in a family (rollback per transaction type, leak
per operation), copy the setup, never the assertion: the assertion encodes the
mechanism, which is the part that differs. When a copied assertion fails,
suspect the assertion first and state in one sentence why the property should
hold for this case.

## 4. When a mutation stays GREEN

Green means the property has **no runtime witness on any path the harness
reaches**. It is the finding. Escalate in this order:

1. **Convert it into a compile-time refusal** when the property is arithmetic
   over constants (a static assertion, a type that makes the bad value
   unrepresentable). Then re-run the mutation: a guard never seen to reject is
   unproven, and a guard that compares a constant with its own definition can
   never fail. Name the single-line edit that would trip it.
2. **Anchor the guard on the real quantity** (derive a capacity from the
   allocation it protects) rather than on a parallel constant that can drift.
3. **Ask whether the thing you mutated was ever the cause.** Apply the removal
   mutation to your own fix: if everything stays green without it, the fix is
   not what turned the light green. Retract it rather than ship a change with a
   false rationale.
4. **Ask whether the rule already existed elsewhere.** A guard you just added on
   a new code path that changes nothing when removed often means the new path
   routed *around* a rule the old path enforces in a helper. Extract the rule to
   one home every path calls, reachable by a test, and mutate that.
5. **Record it as unwitnessed, naming what would reach it.** Distinguish:
   - *Unwitnessed* — the property is exercised, nothing observes it; a better
     harness closes this.
   - *Unreachable* — the precondition never occurs; no harness closes this, a
     design change does.

   Make the precondition an assertion (fail the case when the region a bound
   protects does not exist), and list the configurations you tried. For each
   gap, name the single change that would make it reachable; two gaps with
   different answers are two entries. Before building capacity to make a
   witness reachable, ask which existing caller would exercise it — a mechanism
   whose only consumer is its own test is speculative generality.

Never narrow the feature or weaken the assertion so the gap stops being
visible.

## 5. Attribution and flakiness

A mutation is a controlled A/B, valid only if the witness is deterministic.

- **Measure base rates, not single outcomes.** Run the witness N times on the
  change and N times on the base (separate worktree). 2/5 vs 1/6 is the same
  phenomenon; 5/5 vs 0/6 is a regression.
- **An identical failure signature is not determinism.** A race lands on the
  same wrong state every time it loses.
- **"Pre-existing" is a claim too.** A note, handoff, or ledger line saying a
  failure was already there is evidence about a past tree. Re-measure.
- **Bisect at N=1 to find candidates, then confirm at N≥5** on the endpoints you
  report. Resample any off-trend commit before reading it as flakiness.
- **A witness can change its subject without changing its name.** When a newly
  red witness's assertions still hold and only the conditions moved, fix the
  conditions; relaxing assertions to the new ordering silently retargets the
  test at a scenario nobody chose.
- Do not chase a flaky witness by re-blessing a golden, widening a mask, or
  loosening a tolerance. When the base rate proves the failure pre-existing,
  record the measured rates, the signature, and the fix that was tried and did
  not work.

## 6. The other sides of the harness

Mutating the implementation tests only the observable. Other parts of the
harness — the A/B knob, the oracle's inputs, tolerances, and comparisons — can
fail silently and produce precise-looking green results that no implementation
mutation reveals. Load
`references/oracle-independence.md` when the witness involves an A/B knob,
numeric tolerances, approximations, normalized comparisons, timing, or an
oracle that reads artifacts produced by the implementation.

Load `references/mutation-sweeps.md` before running a scripted sweep of many
mutations (restore hygiene, recompilation proof, verdict classification, fast
witnesses, evidence shelf life).

## 7. Verifying someone else's mutations

- **Redo every mutation yourself**, same anchors, same observation.
- **Add at least one they did not do**, aimed at something structural: the
  order of guard clauses, a reserved margin, an identity or tag rather than a
  payload.
- **For asynchronous delivery, verify each layer separately** (state, the real
  caller and its wakeup, the drain through the running endpoint) and record the
  narrower witnessed layer until the next one is exercised.
- **A test rewritten instead of implemented as specified is a strong signal.**
  Read the justification and check it arithmetically before anything else;
  rewrite rationales are frequently false.

## 8. Report

For each witness: the mutation applied (file, anchor, change), the tests that
failed by name, the restore check, and the verdict — `DISCRIMINATES`,
`BLIND (green)`, `NOT EVALUATED (infra/timeout/did not compile)`. For each blind
witness, the escalation outcome from §4. Re-derive every number you publish
from the log that produced it, and re-resolve every `file:line` citation
against the symbol it names.

## Pitfalls

1. Reporting a mutation you did not observe — a predicted red is not a red.
2. Accepting "some test failed" without names.
3. Reverting with git, or replaying a stale anchor after a formatter run.
4. Changing the expected table together with the code.
5. Treating a green mutation as noise.
6. Trusting a compile-time guard you never saw fire.
7. Leaving instrumentation or a mutation behind — confirm the tree is clean
   against the snapshot before anything is committed.
8. Running two validation suites concurrently when they write fixed paths
   (logs, goldens, reports): they overwrite each other, and a run reporting
   fewer cases than it has is interference, not regression.
9. Wrapping a test runner in a timeout or background job that can orphan its
   helper processes; check for survivors after any interrupted run.
10. Trusting a citation checker to validate identity: it proves `file:NNN`
    exists, not that the line still holds the symbol the sentence is about.
