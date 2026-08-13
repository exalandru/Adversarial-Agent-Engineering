# Adversarial self-check

Before finalizing a high-impact architecture, security, concurrency, lifetime,
protocol, persistence, migration, reliability, or system-boundary conclusion,
adversarially review your own reasoning.

Do this yourself. Do not wait for the user to request a second pass.

For every Critical/High finding and every proposed TARGET invariant:

1. Identify the exact observed facts supporting it.
2. Reconstruct the causal mechanism step by step.
3. Look for a counterexample that would make the conclusion false.
4. Check whether the claimed cause is actually sufficient.
5. Check whether a weaker/different mechanism explains the same observation.
6. Check whether CURRENT was accidentally promoted into TARGET.
7. Check whether two independent mechanisms were conflated.
8. Check whether an accepted-but-ignored behavior was called supported.
9. Downgrade the claim to DEDUCED or HYPOTHESIS if evidence does not prove it.
10. State a falsifier when uncertainty remains.

Especially verify claims containing words such as:

- therefore;
- cannot;
- always;
- impossible;
- all;
- requires;
- guarantees;
- fully compatible;
- thread-safe;
- durable;
- idempotent;
- this closes the issue.

A finding is not finished when a plausible explanation has been found. It is
finished when the explanation has survived a serious attempt to disprove it.
