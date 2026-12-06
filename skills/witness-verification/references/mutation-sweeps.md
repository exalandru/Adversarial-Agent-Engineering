# Scripted mutation sweeps

A harness that patches real source, rebuilds, runs a witness, and restores can
run for tens of minutes and produce dozens of verdicts. Every verdict is only as
good as the restore and the rebuild before it.

## The sweep owns the files it mutates

Do not edit its target files while it runs — it restores *its* snapshot over
your edits. Do not kill it mid-run: the restore in its cleanup handler never
executes, and the tree keeps the live mutation plus a backup file beside it.
The build still succeeds, so the next witness fails for a reason unrelated to
the code under review.

After any interrupted run, before anything else: look for leftover backup files,
restore from them, and grep the targets for the mutants' markers. Document the
mutated file set in the harness itself.

## Restore by rewriting the text, not by moving the backup

(Code blocks below are pseudocode.)

For compiled languages, restoring the source is half the revert: the mutation
also lives in the object file. A timestamp-preserving restore (a move, a copy that
preserves times, a version-control checkout) gives the restored file the backup's older mtime,
the build system judges it up to date, and the mutation stays live in the binary
for every later verdict.

```text
target.write_text(original)        # fresh mtime, so the rebuild below runs
backup.unlink()
assert target.read_text() == original
assert build_recompiling(target).returncode == 0   # per restore, not once at the end
```

## A zero exit code is not proof of recompilation

An incremental build that judges the source up to date exits zero and keeps the
previous binary. Require evidence that the target was compiled, and refuse to
proceed otherwise:

```text
def build_recompiling(target):
    for _ in range(3):
        r = build()
        if r.returncode != 0:
            return r
        if target.name in r.stdout:   # the build log names the recompiled unit
            return r
        target.touch()                # force the source past the binary
        time.sleep(1.1)               # coarse filesystem mtime resolution
    r.returncode = 1                  # never proceed on an unverified binary
    return r
```

Apply it at every build site: baseline, mutation, restore, final re-run.

**Diagnostic signature:** a "missed" mutation whose measured observable exactly
equals the baseline did not exercise a blind witness, it exercised a stale
binary. Apply that one mutation by hand, prove the recompile, re-run.

## One symptom, several causes

After repairing any harness fault, watch the new guard fire on a real run,
re-run the FULL sweep (every verdict after the fault's first opportunity is
suspect, including those printed as caught), and verify one suspect entry by
hand.

## A sweep needs a fast witness, and it must be the same witness

Build the fast witness by shrinking **scale only**: same production entry point,
same oracle, same assertion set, smaller inputs. A reimplemented predictor, a
relaxed tolerance, or a subset of assertions prices mutations against an oracle
nobody accepted. Run it clean before the first mutation and after the last
restore; refuse to start on a red pre-baseline.

## Classify verdicts; do not threshold exit codes

`exit != 0` counts the harness's own breakage as evidence. Record `caught` only
when the witness **named at least one failing case**, and record those names;
classify timeouts, missing artifacts, build failures, and missing fixtures as
`infra`, and re-run them.

## Evidence has a shelf life

- **A claimed red needs a durable artifact written when observed** (red and
  green logs side by side).
- **Hash-bound manifests must be regenerated after the LAST build.** Mutation
  work rebuilds the binary repeatedly; sequence all mutation work first, then
  the final build, then the acceptance run that writes the manifest.
- **Replay any witness whose artifact predates the binary under acceptance.**
  Cheap peripheral suites run once early are the usual offenders.
