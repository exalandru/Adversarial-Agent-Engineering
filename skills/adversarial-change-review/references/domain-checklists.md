# Domain checklists for change review

Load the section matching the change under review and walk it against the
actual diff. Each item names a defect class that ordinary suites tend to pass.
The checklists are stack-neutral: translate each item into the language and
platform of the project.

## Invertible commands and persisted undo history

When the change is an editor-style model whose commands are invertible and whose
history is persisted:

- **Ids are monotonic across undo.** If undo rewinds the id counter, a new edit
  after undo reuses an id that external holders (database rows, stored keys, UI
  selection, resources pending release) still mean as the old entity. Required:
  the counter only increases; redo restores original ids.
- **Applying a stored inverse is fallible and atomic.** History loaded from disk
  is input, not trusted state: a mismatched entry must return an error and leave
  the document unchanged — no crash/abort on the apply path.
- **Inverses are per-field, not whole-snapshot.** Undoing one setting must not
  roll back other settings edited later; each inverse entry carries the value it
  expects to find, so out-of-order undo is rejected as stale.
- **Tests whose wording changed with the semantics** (e.g. "bit-for-bit" →
  "same content") are oracle changes: confirm the narrowing is the intended new
  invariant and update the plan/ADR wording to match.
- **Persistence:** a new edit after undo truncates the redo entries in the same
  transaction. Reopen cost that replays history grows with history length —
  record it as a non-guarantee if nothing bounds it.

## Real-time or latency-critical threads

- **Assertions with side effects.** An effect performed inside an assertion
  that release builds compile out (e.g. `assert(queue.push(x))`) disappears from
  the shipped build: debug tests pass while production never performs it.
  Required shape: perform the effect, bind the result, assert on the binding.
  Run the relevant tests in the release/optimized configuration too, and add
  that to the repository's check task.
- **No allocation or blocking on the critical thread.** A push past a
  "guaranteed" capacity guarded only by a debug assertion allocates in release.
  Overflow needs a defined non-allocating, non-blocking behavior (drop, clamp,
  counted refusal).
- **State shared between the critical thread and others.** Check every
  non-critical-thread call on shared state (reset, reads) against the claimed
  single-owner argument; documentation saying another thread may reset state
  while the critical thread runs describes a data race.
- **Bounded notification queues fed by external callbacks.** A full queue drops
  events; a dropped "device/peer lost" or "configuration changed" event leaves
  the system running on stale assumptions. Require a drop counter that the
  consumer treats as "anything may have changed" and triggers a full re-read.
- **Validation order:** run the clean soak test first and alone; only then a
  separate run with injected external events. Mixing them makes the clean-run
  metrics meaningless.

## Event reducers with supersession (start / retry / at-least-once completions)

- **Every completion must match the CURRENT request identity on ALL generation
  fields** (run id AND per-step attempt/epoch). A guard on run id alone lets a
  redelivered completion from a superseded retry re-satisfy the step; a set of
  completed names absorbs duplicates but not staleness.
- **A field carried by the event but never read by the reducer** (e.g. an
  attempt number) is the first place to look — accepted-but-ignored.
- **Trace mechanically.** Build one table, a row per event: event, state as
  computed by the change, state as the contract requires, displayed result.
  Fill it row by row instead of reasoning across rows. Mark separately the
  causal row (stale event accepted) and the first row whose displayed state
  diverges — they differ when another unfinished step masks the defect.
- **Classify by the identity that is wrong** (stale attempt), not by the
  delivery mode (repeated delivery).
- **Regression shape:** start → done(step, 1) → retry(step) → redelivered
  done(step, 1) → done(other, 1) ⇒ still running; then done(step, 2) ⇒
  complete. Check the submitted test ever advances the attempt; if not, it
  cannot witness supersession.

## File transformation pipelines (convert, export, render)

Reproduce with a generated fixture matrix through the real entry point and
inspect every output with an independent tool; never accept the executor's
happy-path suite.

- **Publication:** writing the output where the source lives (same directory,
  name, extension) must not destroy the source; deleting the destination before
  moving the result into place is a silent overwrite. Require a typed refusal.
- **Partial outputs:** every failure after the output is opened cancels the
  writer and deletes the partial file. List the directory after each failure
  case.
- **Completion:** "no more input" can also mean failure — check the reader's and
  writer's terminal status, not just the end of the loop.
- **Metadata from the source, not the decoded data:** decoders fill defaults, so
  reading properties back from decoded output reports the defaults, not the
  source. A recipe field that is accepted but never applied is
  accepted-but-ignored.
- **Re-run the input that triggered the bug through every output path**, not
  only the one the fix touched; separate output paths are separate mechanisms.
- **Work off the UI thread:** a synchronous transformation started from a UI
  context freezes the interface; require an asynchronous engine API.

## Content-addressed stores and installers

Stores where files are named by their hash, metadata lists them, and several
processes install, read, and garbage-collect concurrently:

1. **Verified-token scope.** Whatever proves "this file was hashed" is mintable
   only for files inside the store's own temporary directory; otherwise the
   publish step moves a caller's file out of place or fails across volumes.
2. **Atomic publication.** Blob: write temporary → full flush → make read-only →
   rename → flush the directory. Metadata: temporary sibling + rename, never an
   in-place write. Prove the crash test by mutating the writer to write the
   final path directly; a kill-mid-write test must go red.
3. **Commit point last.** The manifest/metadata entry is written last, under the
   lock, after every blob is verified.
4. **Garbage collection vs in-flight installs.** Blobs land before their
   manifest, so collection in between sees them as unreferenced. Require an
   install lease (written under the lock before the first download, listing the
   digests) that collection honors.
5. **Lease liveness.** A pid-alive check alone is fooled by pid reuse; compare
   the recorded process start time too. A lease the collector cannot decode
   (newer schema) whose process is alive makes collection refuse (fail closed).
6. **Resumable partial downloads.** Name parts by digest, re-hash the existing
   prefix, restart from zero when the server ignores ranges, never trust a part
   longer than expected. Serialize downloaders with a separate lock file that is
   never renamed, made read-only, or deleted; re-check publication after taking
   the lock. Reject sleep-retry loops around a permission error — a timed
   workaround for the wrong lock target.
7. **Hashed structured data must be canonical on input.** Parsers silently fold
   duplicate keys and number formats; require parse → canonical re-encode →
   byte-equal on fetched manifests.
8. **Blocking locks off shared worker pools.** A blocking file lock taken on a
   cooperative/async pool thread starves it; also verify in-process exclusion.
9. **Path normalization.** Unicode-equivalent paths can compare equal in the
   language while differing on disk; check uniqueness and ordering on the
   normalized form.

Witness recipes: two real OS processes contending on the lock and logging
start/end tags (assert no interleaving over several runs); a test-only hook
that signals readiness just before the rename, then a hard kill, then assert the
old metadata still decodes and leftovers are cleaned at the next open; an
in-memory fake transport plus a guard that fails on any unregistered request.

## Crash and fault-injection harnesses for storage

Before accepting a corruption finding or a "flaky" crash test, check that the
injected fault is one a real power loss or process kill can produce. Storage
engines with write-ahead logs flush the log before checkpointing it into the
main file; truncating the log inside an already-checkpointed region fabricates
corruption no crash can cause. Derive the realistic fault window from the
engine's own durable state, fix an unrealistic fault model in the harness, fix
a realistic one in the product (e.g. an integrity check on open that refuses a
structurally damaged file — history-replay checks do not detect index/table
divergence). Make the harness assert that most tamper iterations changed
something, so narrowing the fault model cannot turn it into no-ops.
