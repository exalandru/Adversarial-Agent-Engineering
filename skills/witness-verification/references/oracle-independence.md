# Oracle independence, tolerances, and comparisons

Mutation tests one side of a witness: whether the observable reacts to a wrong
implementation. These sections cover the sides that fail silently and that no
implementation mutation reveals.

## The independent variable must still change the work

An A/B measurement whose knob is a string interpreted at runtime (feature flag,
environment variable, config key, console variable) reports the feature as
*free* once the knob is renamed or deleted: naming an unknown knob usually fails
silently and both arms run identical work.

- Prefer a knob that changes structure (pass count, dispatch count) over one
  that picks a branch.
- Assert that the enabled arm was actually honored (the runtime reports the
  path it took).
- Treat a near-zero delta as a harness fault before believing it, and write that
  rule into the analyzer.

## The oracle may read the implementation's output, never its parameters

An oracle that takes resolved geometry, configuration, or scale from the
artifact it checks confirms a systematic error twice: the same wrong value feeds
the code and the prediction, and they agree to machine precision. Pass the
*commanded* configuration in from the runner and assert the reported values
match it. Ratios do not rescue this — a common-mode error cancels in "doubling
the input doubled the output" — so pair every ratio with one absolute assertion
against a commanded input.

## Read the witness's input back from the production path

A readback that re-derives its input from a transcribed copy of the code's
constants compares two transcriptions of one intent; both can be wrong together.
Export the input from what the real path wrote (buffer, file, log), then
*separately* assert it equals the design, plus a non-degeneracy check ("at least
N distinct inputs"), or a collapsed constant input satisfies the equality
trivially.

## No shared magic constants

When the implementation treats values below some epsilon as a bypass and the
oracle applies the same epsilon, an authored value under it is ignored by both
and they agree exactly — "the stage silently did nothing" reads as a pass.
Either the oracle predicts from the authored value with no threshold of its
own, or the runtime refuses the sub-threshold value at load; never both sides
sharing the cutoff.

**The distinguishing question for all of the above: name where every number in
the comparison came from.** Anything appearing on both sides must enter from a
third place — the runner, the command line, the source data.

## A tolerance has an upper bound as well as a lower one

Tolerances are usually set from the noise floor upward. That says the correct
implementation passes, not that a wrong one fails. Derive the ceiling too — the
size of the smallest defect class you claim to catch — and check that the two
bounds leave a window. If no test input can open the window, record the
reasoning next to the constant so nobody "simplifies" it later.

## Price a deliberate approximation; never absorb it into the tolerance

When an exact implementation is replaced by an approximation for performance,
widening the tolerance until green destroys the witness: the approximation
error and every future defect share one unlabeled budget.

- Keep the oracle exact; the worst disagreement it reports IS the approximation
  error, and the commanded tolerance is its published bound. Print measured
  error beside the bound on every run.
- Export which path the runtime took (reduction factor, series order, cache
  verdict) and branch the oracle on that, not on a flag the runner asserts about
  itself.
- Guard the tolerance in both directions: fail when the runtime approximated and
  no tolerance was commanded, and fail when a tolerance was commanded but the
  runtime took the exact path.
- When the approximated intermediate is observable, price it there and feed the
  measured intermediate into exact downstream oracles with their original tight
  tolerances.
- Correct the systematic component of the approximation wherever it is
  computable instead of carrying it as error.
- Changing the implementation class invalidates the old mutation set: add
  mutants for the new decisions it introduces.

## A probe must be able to discriminate

A test that exercises the right path proves nothing if its INPUT cannot separate
right from wrong behavior. Never probe an interpolator with a straight line —
most wrong schemes reproduce a line exactly at the sample points. Choose the
probe by measuring both bounds first: the correct implementation lands well
inside the tolerance, the feared wrong one lands clearly outside. Then have the
test assert its own discriminating power.

## Some rules are unreachable from the public entry point

Before writing a witness, check the rule can actually be violated on the tested
path (a "never extrapolate" rule is unreachable when the caller derives the
output range from the input range). Test the unit that owns the rule, and assert
the probe reached the interesting region ("at least N samples below the range
were checked").

## A comparison whose arms are reduced differently measures the reduction

An A/B comparison is about the property only when both arms are normalized to
the same reference. **The tell:** the measured side lands on the tolerance
boundary instead of clearing it. Name the reference each arm was reduced to; if
the answers differ, the comparison is not about the property.

## Timing A/B

The machine's own state (thermal, clock scaling, background load) moves the
baseline under both arms. A delta is attributable to the change only if the
change alters the amount of work and the machine was stable for both arms.
