# Independent change-review gate

For non-trivial architecture, protocol/API, concurrency, resource/lifetime,
security, persistence/data migration, distributed-state, reliability,
compatibility, build/deployment, or other high-risk work produced by another
agent/model, do not declare the step or milestone complete from the executor's
handoff or validation summary alone.

Before closure, invoke `adversarial-change-review` in an independent/fresh review
context when reasonably possible.

The executor handoff is a navigation aid and a set of claims to verify, not
evidence.

If the review reports `CHANGES REQUIRED`, `PLAN INVALIDATED`, or
`REVIEW INCOMPLETE`, the affected work must not be reported as complete.

If a material plan premise is falsified, do not silently revise the acceptance
criterion or invent replacement architecture during execution. Return the
decision to architecture/review.

Completing implementation never grants permission to commit or push.
