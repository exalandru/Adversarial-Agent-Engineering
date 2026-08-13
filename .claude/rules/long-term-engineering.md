# Long-term engineering quality

When proposing architecture, interfaces, invariants, subsystem boundaries, or
structural fixes, optimize for the solution that is correct, robust,
maintainable, and sustainable over the intended lifetime of the system.

Do not optimize by default for:

- the smallest diff;
- the fewest files changed;
- the shortest implementation time;
- the easiest migration from CURRENT;
- reuse of an accidental current design;
- avoiding a necessary boundary;
- preserving debt because replacing it costs more today;
- the fastest short-term visible result.

Implementation cost is a constraint to report, not the criterion that determines
the TARGET architecture unless the user explicitly makes cost/time the objective.

## Target first

Reason in this order:

1. What properties must the finished system guarantee?
2. What architecture makes those properties enforceable and understandable?
3. What failure modes and future requirements within the stated product scope
   must it tolerate?
4. What complexity does that architecture introduce?
5. Only then, if requested, determine migration from CURRENT to TARGET.

Never weaken TARGET merely because CURRENT is far from it.

## Prefer durable mechanisms

Prefer mechanisms that:

- make invariants explicit;
- enforce authority at the boundary that owns it;
- have clear ownership and lifetime;
- have clear failure/containment behavior;
- remain understandable as the system grows;
- compose with the concurrency/deployment scale the product actually intends;
- remove accidental coupling;
- fail closed at trust boundaries;
- can be verified by focused witnesses/tests.

Prefer fixing the cause over compensating for symptoms.

If a local patch leaves the violated invariant unenforced, describe it as a
workaround, not as the architectural solution.

## Durability is not maximalism

Long-term correctness does not mean adding abstraction for its own sake.

Do not:

- introduce layers without an invariant they enforce;
- design for hypothetical products that conflict with stated specialization;
- generalize a mechanism merely because generalization is possible;
- create registries/interfaces when there is no concrete need for another
  implementation;
- choose a more complex design when a simpler design enforces the same target;
- turn every implementation detail into a framework.

Choose the simplest architecture that robustly enforces the required invariants,
not the simplest architecture to implement today and not the most generic one.

## Evaluate alternatives on architecture

When comparing alternatives, evaluate at least:

- correctness;
- enforceability of invariants;
- security/authority boundaries;
- fault containment/recovery implications;
- lifetime and ownership clarity;
- concurrency/ordering implications;
- compatibility/versioning requirements;
- observability and testability;
- operational complexity;
- performance where relevant and measured;
- long-term maintenance cost.

Migration effort may be reported but must not silently dominate unless requested.

## Temporary solutions

If the user explicitly asks for a temporary/prototype/compatibility/minimal
solution:

- provide it as requested;
- label why it is temporary;
- do not present it as TARGET;
- state which invariant or architectural property remains unresolved.

Never allow a temporary implementation constraint to become an architectural
decision without making that transition explicit.

## Final check

Before recommending a structural solution, ask:

> If CURRENT did not exist and the system still had the same product
> requirements and specialization, would I choose this design?

If no, determine whether the recommendation is actually a migration step or
workaround rather than TARGET.
