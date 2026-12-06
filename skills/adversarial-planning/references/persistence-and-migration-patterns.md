# Persistence, migration, and cross-process patterns

Decisions that executors routinely improvise wrong. State the chosen mechanism
in the plan; check the brief against these rules before dispatch.

## Multi-file crash-safe writes: derive the order from the references

Never list the write order by habit. Write referents before referrers — e.g.
assets → the file that defines ids → files that name those ids → the manifest →
removals last — so a kill leaves at most a dangling reference to something
DELETED (reportable), never a reference to something not yet written.

Each individual file: write a temporary sibling, flush, rename into place,
flush the directory. Never write a published file in place.

## Format upgrades are lazy

Renamed files or bumped major versions: opening never writes. Read the old name
when the new one is absent; the next real write of that state writes the new
file and removes the old one LAST (both present after a kill = the new one
wins). This keeps "open never writes" and needs no separate upgrade
transaction.

## Multi-file migrations converge through an exact record

After a kill, a migration converges through an exact record of what was
absorbed, never through content similarity. Write "what was absorbed" (source
path + SHA-256 of its exact bytes) atomically IN the same file as the result. On
re-open, a source whose hash is recorded is already done (its leftovers are
removed lazily at the next write); a changed hash means not done.

A fuzzy equality rule ("contained text = identical") invented to make re-runs
idempotent changes merge semantics for every user and still re-asks decisions
the user already made. State the record in the plan so the executor does not
improvise one.

## Moving data to a new home

Split into two steps so every commit leaves a working system: first the new
home works for containers that already use it while the old path stays
untouched; then a separate step migrates the old data and removes the old
path.

## Per-item data becoming shared

When data owned by one document/item moves to a shared container (workspace or
project settings):

- give the shared container ONE live owner per resolved root (its own undo
  history, its own crash-safe writes, its own change observation), never
  written by any item's save — two items saving one file is a last-writer race
  with two undo histories;
- any scan that derives membership from a folder must exclude the
  application's own copies (versions, backups, nested containers, symlinks):
  they look exactly like members.

## Cross-process stores (shared caches, content-addressed blobs)

- Lock a dedicated lock file that is never chmod-ed, renamed, or deleted. A lock
  on the data file itself breaks the moment its owner makes it read-only or
  renames it into place (the next waiter gets a permission error or a stale
  inode, and executors "fix" that with a sleep-retry loop).
- Liveness records (leases, pid files) are pid + process start time; a pid-alive
  check alone is fooled by pid reuse. An UNREADABLE record (e.g. written by a
  newer schema) of a still-running pid makes destructive maintenance (garbage
  collection, relocation) refuse — fail closed, since what it protects is
  unknown.
- Content hashed for identity (manifests, catalogues) is accepted only if the
  fetched bytes are already canonical (parse → re-encode → byte-equal). This
  rejects duplicate keys and number-format variants a parser silently folds.
- Anything that deletes or moves data an application may open lazily waits for
  every live use, not only in-flight writes.
- An API that renames a caller-supplied path into the store accepts only paths
  inside the store's own temporary directory.

Review-side checklist for the same domain: the `adversarial-change-review`
skill, `references/domain-checklists.md`, section "Content-addressed stores".
