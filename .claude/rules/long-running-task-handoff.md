# Long-running task handoff

For non-trivial work, do not rely on the conversation's internal todo list as the
only record of progress.

Invoke `engineering-handoff` before changing conversation/session when:

- substantial implementation already exists in the working tree;
- context is becoming constrained;
- a separate investigation interrupts the current task;
- another agent/model/person will continue the work;
- a long-running task is paused at a meaningful boundary.

A side investigation receives the parent handoff only as needed and should
return an investigation result before the parent task resumes.

A handoff records verified repository state and continuation boundaries, not the
full cognitive history of the previous agent.
