# Architecture objective discipline

When reasoning about architecture, preserve the user's stated objective.

Always distinguish:

1. **CURRENT** — what exists now;
2. **TARGET** — what the system should guarantee;
3. **MIGRATION** — how to get there;
4. **ACCEPTANCE** — what the current task must establish.

Never replace:

- TARGET with migration priority;
- architectural correctness with short-term implementation cost;
- containment with recovery;
- ownership with mere reachability;
- authority with convention;
- code reuse with shared authority or co-location;
- an external/toolchain default with an intentional project decision;
- current implementation with desired architecture;
- testability limitations with runtime architecture;
- requested specialization with speculative generalization.

Do not promote an accidental CURRENT property into a TARGET invariant merely
because the existing implementation depends on it.

If the user asks what the architecture should be, answer TARGET first. Migration
ordering belongs in a separate section unless explicitly requested.
