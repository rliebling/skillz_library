---
name: implement-ready-beads
description: >-
  Drain the Beads ready queue: claim, implement, close, then commit one leaf
  bead at a time (code + beads metadata, subject ends with (id)). Repeat until
  `br ready` is empty. Use when the user asks to work ready beads, AFK through
  the queue, or implement/close Beads issues with br.
---
# Implement ready beads
## Loop
```bash
br ready
# take the first issue; if none, stop
br update <id> --claim
br show <id>
# implement to acceptance criteria
br close <id> -r "<short reason>" --suggest-next
# THEN commit THIS leaf only: code + .beads/issues.jsonl; subject ends with (<id>)
# do not implement/close a second leaf in this commit
# if suggest-next prints issues, prefer those; else `br ready` again
```
Repeat until `br ready` prints no issues. Keep parent epics/Specs in mind
(below) so the queue doesn’t stall or thrash.

**Order matters:** close the bead *before* creating the commit so claim/close
updates to `.beads/issues.jsonl` land in the same revision as the
implementation. Never commit the code first and then `br close` into a follow-up
revision. Never `br close` unless the next step is that commit — if you cannot
commit yet (including when the user has not asked to commit), leave the bead
`in_progress`. **One leaf per commit:** do not bundle sibling beads (even related
ones) into a single revision.
## First-item triage (do this before coding)
Classify the first ready issue:
| Kind | Signals | Action |
|------|---------|--------|
| **Leaf task** | Has “What to build” / checklist AC; type `task`; may list
blockers already cleared | Claim and implement this id |
| **Spec / epic parent** | Title `Spec: …`, type `feature`/`epic`, long
published body, many parent-child dependents, little/no code AC | Claim it to
hold the umbrella (`in_progress` drops it from ready). Do **not** implement the
whole tree as one commit stream under the parent id. Drive **children** from `br
ready` / `--suggest-next`. Close the parent only when children that define the
feature are done (or close with an explicit “spec published; tracked in
children” reason if the human asked only to clear a published Spec) |
| **Blocked / needs-info** | Blockers, `needs-info` / `ready-for-human` | Do
not implement; stop or pick next ready leaf |
Never spend a turn `br show`-ing the entire child tree up front. Show the
claimed leaf; use `br dep list <id>` only when AC or “Blocked by” is unclear.
## Claim rules
- Always `br update <id> --claim` before file changes for that bead.
- One active leaf at a time. Parent may stay `in_progress` while leaves are
  claimed.
- If you accidentally claimed a Spec/epic you aren’t finishing now, leave it
  `in_progress` as umbrella **or** reopen/unassign only if the human wants it
  back in `br ready` — don’t close a Spec just to “make ready look nicer” unless
  AC says the Spec deliverable is done.
## Implement
- Satisfy **this** bead’s acceptance criteria only; don’t implement or close
  sibling beads in the same pass.
- Use repo domain docs (`CONTEXT.md`, ADRs) and the parent Spec body as context
  when the child is thin.
- If AC can’t be met (missing decision, infra), `br update <id>` with notes +
  appropriate triage label; don’t fake a close.
## Close then commit
```bash
br close <id> -r "Met AC: …" --suggest-next
# commit via source-control skill (jj if .jj/, else git):
# include implementation paths AND .beads/issues.jsonl when the repo tracks it
```
- Close only when AC are met (or explicitly waived in the reason).
- Prefer `--suggest-next` over a blind `br ready` after close so newly
  unblocked work is obvious.
- **One leaf bead → its own commit(s).** Do not combine two leaf beads in one
  commit. Subject ends with exactly one leaf id: `Scaffold skillz Rust workspace
  (z-r9l.1)`. Do not list a second bead in the subject or body (“Also
  delivers … (z-other)”).
- Finish, close, and commit bead A before claiming bead B — even when B is
  closely related or unblocked by A.
- When the last child of an in-progress Spec/epic is done, close that **child**
  and the **parent Spec** in the same working-copy session, then make **one**
  commit for the child’s work (subject uses the child id). Parent Spec close
  may ride in that commit’s `.beads/issues.jsonl` only — never a second leaf
  implementation in the same commit.
- Beads metadata (`.beads/issues.jsonl`) for claim/close **must** ship in the
  same commit as the work that caused it. A revision whose only change is
  closing a bead (subject like `Close …`) is wrong — fold it into the work
  commit (`jj squash` into the parent, or amend/`git commit --amend` only when
  your amend rules allow).

### If you already committed before closing
Do **not** leave a second “Close …” commit. Close the bead, then fold the
`.beads/issues.jsonl` change into the work revision (`jj squash` into that
change, or equivalent). Keep the work commit’s subject (with `(<id>)`); discard
a standalone Close subject.
## Anti-patterns
- Implementing “the Spec” as unbounded product work while numbered children
  exist.
- Closing the parent Spec early just because it’s first in `br ready` without a
  clear Spec-only deliverable.
- Mass-showing all children before the first leaf compiles/tests.
- Commits without `(<id>)` when the change is for a bead.
- Starting the next bead before `br close` + commit on the current leaf.
- **Two leaf beads in one commit** (subject or body mentions multiple leaf ids,
  or one commit closes/implements two leaves).
- **Commit then close:** committing implementation, then `br close`, then a
  separate commit that only updates `.beads/issues.jsonl`.
- **Close without committing:** calling `br close` and then stopping (or waiting
  for a later “please commit”) so the bead is closed while the close and/or
  implementation remain uncommitted. Close only as the immediate prelude to the
  work commit; otherwise leave the bead `in_progress`.
## Optional companion skill: `beads-ready-triage`
Shorter skill used when the queue is confusing:
1. `br ready` / `br blocked`
2. Apply first-item triage table above
3. If only a Spec is ready and children aren’t, claim Spec then re-check ready
   for leaves
4. If nothing ready and parent still open with open children, inspect blockers
   with `br dep list` — don’t invent work off `br list`
