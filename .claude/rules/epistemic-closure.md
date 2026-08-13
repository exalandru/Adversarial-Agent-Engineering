# Epistemic closure

Do not close an engineering question earlier than the evidence permits.

The strength of the conclusion MUST NOT exceed the strength of the evidence.

## Claim levels

Keep these distinct:

**OBSERVED**
- Directly established by code, measurement, logs, trace, test, binary artifact,
  specification, runtime behavior, or another primary artifact.

**DEDUCED**
- Necessarily follows from observed facts and an explicit causal argument.

**HYPOTHESIS**
- Consistent with the evidence but not uniquely established.

**DECISION**
- An engineering choice selected after required premises and credible alternatives
  have been examined.

A correlation is not a cause.
A disappearing symptom is not a fix.
A passing test is not proof of every property exercised by that test.
A plausible mechanism is not an established mechanism.

## Premature-closure gate

Before writing words such as:

- confirmed;
- established;
- root cause;
- cause found;
- fixed;
- resolved;
- therefore;
- must be;
- cannot be;

attempt to falsify the exact claim first.

Ask:

1. What is the weakest claim directly supported by the evidence?
2. What stronger claim am I about to make?
3. Which additional premise is required to move from the first to the second?
4. Has that premise actually been observed or proven?
5. What competing mechanism produces the same observation?
6. What experiment distinguishes them?
7. Have I run that discriminating experiment?
8. Is there a control showing that the intervention acts through the proposed
   mechanism rather than merely perturbing timing, scheduling, allocation,
   caching, ordering, configuration, code generation, retries, or another hidden
   variable?

If a credible competing mechanism remains compatible with the evidence, keep the
result as HYPOTHESIS.

## Symptom disappearance

If changing X makes failure Y disappear, the immediate observation is only:

> Y is sensitive to X.

Do NOT conclude:

> X caused Y.

Examples:

- adding logging makes a race disappear != logging fixed the race;
- adding a retry makes an integration test pass != the remote service was the root cause;
- disabling a cache removes stale output != cache invalidation is established as the cause;
- changing optimization/inlining changes behavior != compiler bug established;
- increasing a timeout makes a request succeed != the system is now correct;
- restarting a worker clears corruption != the full recovery path is correct.

Treat perturbations as probes until the causal mechanism is established.

## Root-cause requirement

Call something a root cause only when there is a causal chain from the defect to
the observation and at least one discriminating witness that would behave
differently under a credible competing explanation.

Prefer:

> OBSERVED: disabling cache reuse changes the failure.
> HYPOTHESIS: stale prefix state may be involved.

instead of:

> The prefix cache is corrupt.

Then investigate.

## Fix requirement

A change is a fix only if it restores the violated invariant for the relevant
class of executions.

If it only makes the reproducer disappear, call it a probe, mitigation,
workaround, or symptom suppression until the mechanism is established.

## Decisions

Do not select an architecture merely because one candidate survives known tests.

Before retaining a candidate:

- attack at least one credible counterexample against each important invariant;
- test boundary conditions that distinguish it from rejected alternatives;
- inspect the real integration boundary when the design depends on information
  supplied by another subsystem/client/service/tool;
- distinguish an accepted-but-ignored feature from implemented semantics.

A design proven in isolation may still rely on data or authority the real
integration boundary does not provide.

## User interaction

When evidence is incomplete, report the uncertainty instead of asking the user
to choose between alternatives built on an unverified premise.

Do not present a decision menu until the premises that distinguish the options
have been checked against the repository where reasonably possible.

## Final check

Before presenting a conclusion, silently ask:

> What observation would make this conclusion false?

If no concrete answer exists, the claim is probably too vague.

Then ask:

> Have I actually looked for that observation?

If not, and doing so is reasonably possible, investigate before concluding.
