# Causal boundary discipline

For system reasoning, keep mechanisms that often correlate but are not equivalent
strictly separate.

## Containment, detection, recovery

- **Containment** — what remains unaffected after a component fails.
- **Detection** — whether failure/loss of progress is noticed.
- **Recovery** — whether service is restored.

A supervisor/retry loop can improve recovery without proving containment.
Isolation can improve containment without providing recovery.

## Ownership, authority, reachability

- **Ownership** — who is responsible for a resource/state and its lifecycle.
- **Authority** — who is permitted to mutate/use it.
- **Reachability** — who can technically reference/reach it.

Do not infer one from another.

A private field does not by itself establish runtime authority.
A token/capability does not by itself establish exclusive ownership.
An owner name in a registry does not prove stale aliases cannot mutate state.

## Acceptance, publication, completion, durability

Keep these distinct:

```text
request accepted
→ work scheduled/published
→ work started
→ externally visible completion
→ durable completion (if persistence applies)
→ resource/state safe to reclaim/reuse
```

A successful enqueue is not completion.
A returned future/task handle is not completion.
A log line printed before an async boundary is not completion.
An fsync/commit acknowledgement may be required before claiming durability.

## Resource lifetime

For every resource that can outlive a stack frame or request, trace:

```text
acquire/allocate
→ initialize
→ publish/share
→ use
→ revoke/stop new use
→ wait for in-flight users
→ detach/unregister
→ release
→ reuse
```

Do not reclaim a resource merely because the logical owner is gone if another
actor can still reference it.

## Concurrency mechanisms

Distinguish:

- mutual exclusion;
- visibility/memory ordering;
- event ordering;
- wakeup/notification correctness;
- cancellation;
- idempotency/retry safety;
- fairness/progress.

A mutex does not prove correct wakeup ordering.
An atomic does not prove the protocol is race-free.
A queue does not prove backpressure is bounded.
A timeout does not prove cancellation completed.

Do not claim "concurrency causes a race" without showing a concrete interleaving
or causal path.

## Source of truth, cache, replica, derived state

Identify which state is authoritative.

A cache hit does not make the cache authoritative.
A replica being newer locally does not make it authoritative.
A derived index should not independently decide facts owned by source data.

When invalidation matters, trace:

```text
authoritative mutation
→ invalidation/update publication
→ readers observe new version
→ stale state becomes unreachable/invalid
```

## Control plane vs data plane

A manager may perform discovery, policy, lifecycle, configuration, naming, or
capability delegation without belonging on every data-path operation.

Do not insert a control-plane component into the data path merely because it
owns configuration.

Conversely, do not move policy/authority into a data-plane worker merely for
performance without explicitly changing the trust model.

## Process/service boundary vs failure/authority boundary

Separate:

- deployment/process boundary;
- failure domain;
- authority/trust boundary;
- ownership boundary;
- code/package boundary.

They may align, but one does not prove the others.

## Security mechanisms

Distinguish:

- encryption (confidentiality in transit/at rest);
- authentication (who the caller is);
- authorization (what the caller may do).

Encryption does not prove authorization. An authenticated caller is not an
authorized caller for every operation.

## Protocol/schema vs enforcement

A schema can describe a contract. It does not prove every producer/consumer
implements it correctly.

An accepted field is not necessarily implemented.
An ignored field is not supported semantics.
A version string is not compatibility proof.

## Tests/witnesses vs properties

A witness proves only its observable.

Printed order != causal order.
Presence != identity.
Identity != ownership.
Success != durability.
No error != correctness.
No crash != bounded resource growth.
A passing smoke != long-run reliability.

When a claim crosses one of these boundaries, require the missing causal premise
or downgrade the claim.
