---
name: artifact-durability
description: >-
  Where a produced deliverable has to end up so that it survives the agent that produced it,
  and what to do when no durable destination is available. Owns the property definition
  (reachable after your container is deleted), the list of durable destinations, and the
  fallback ladder. Use when you are about to write a deliverable to a path, when you are
  deciding whether your work is safe, or before you signal completion.
---

# Artifact Durability

## The property

A **deliverable** is a general work product; use **file** or **document** for a
concrete file, including one in a scratchpad. Publication and durability are
separate: a verified shared-volume document or pushed ref can be durable without
publication through an artifact system. A file is not durable merely because it
exists, and not every deliverable needs artifact-system publication.

> **A deliverable is durable when it is reachable after your container has been deleted.**

Not written. Not saved. Not "in the scratchpad." Reachable by someone else, later, once you
are gone.

You will not be consulted before your container is deleted, so every check you run on your
own work has to test that property and nothing weaker.

## Why this rule is stated as a property and not a place

This defect has been fixed at least six times in this repo, and each fix reintroduced it
one layer down, because each one tested something *easy to observe* instead of the thing
that *determines survival*:

| The check that was written | What it actually tests | What survives |
|---|---|---|
| "don't delete an agent with uncommitted work" | a commit exists locally | the commit is **pushed** |
| "committing prevents losing work" | a commit exists locally | the commit is **pushed** |
| "or written to the scratchpad" | a **path** was used | the path is **outside the container** |

**A location satisfies a check. Only a property satisfies the purpose.** A path is evidence
of durability only when you know why that path outlives you — and one of the two paths this
repo has historically called "the scratchpad" does not.

## Durable destinations

Exactly three things survive your deletion:

1. **A pushed git ref on a remote.** Push, then confirm the remote has it. A commit that
   never left the container dies with it, and it passes an uncommitted-work check on the
   way out.
2. **Storage mounted from outside the container** — e.g. the shared scratchpad volume at
   `/scion-volumes/scratchpad/`, or a hosting bucket you have published to and verified.
   Durable because the deletion cannot reach it, not because of how the path is spelled.
   A single broker's host bind mount (such as local `ext4`) survives container deletion on
   that broker but does not prove cross-broker reachability; when a recipient runs on
   another broker, verify shared visibility across brokers (for example via a remote
   checksum) before relying on the path.
3. **The body of a message you have already sent.** Content inline in the message, not a
   filepath pointing at storage only you can see.

**Do not store or deliver agent briefs as published artifacts.** Write new agent briefs to a verified shared scratchpad volume; if no shared scratchpad volume is available, use the fallback ladder below or report a blocker rather than publishing briefs through an artifact system. This applies to new briefs going forward — existing historical artifacts do not need retroactive cleanup or migration.

Everything else dies with you: the working tree, an unpushed commit, `/tmp`, a gitignored
file, and `/workspace/.scratch/`. Note that `/tmp` is wiped across ordinary idle
suspend/resume cycles as well as container deletion; keep multi-turn probe scripts,
mutation diffs, and evidence logs on the shared scratchpad (or committed on a work
branch).

## When only container-local storage is available

`/workspace/.scratch/` is a real fallback for scratch, and an environment with no shared
volume is real. It is **not** a delivery destination, for two reasons — and the second is
the one that gets missed:

- it does not survive your container, and
- it is **not shared with any other agent**, so it cannot carry a handoff either.

If the shared volume is unavailable, do not write your deliverable there and signal
completion. Do the first of these that is available to you:

1. **Commit it to your own work branch and push it.** This requires a tracked path inside
   the repo — not `.scratch/`, which is gitignored. Push your own work branch, never the
   integration branch.
2. **Send the content in a message** to the agent that dispatched you, inline in the body.
   Say in the message that this is the delivery, because no durable file exists.
3. **Declare a blocker** and withhold the completion signal until it is resolved.

Never settle this silently by picking whichever location is easiest to write to. Choosing a
non-durable path without saying so looks identical, from outside, to having delivered.

## A gitignored deliverable is invisible to "commit and push"

Measured: with `.scratch/` in `.gitignore`, a file written under it leaves `git status`
reporting a **clean tree** and `git add -A` staging **nothing**.

So a completion rule of the form *"commit and push anything still sitting in the working
tree"* cannot see such a deliverable, and does not fail — it reports success. If your
deliverable is a file rather than a commit, name that file and confirm its destination
directly. Do not infer that it is safe from a clean working tree.

## Hardening against one hazard is not durability

When you protect a deliverable, **name the hazard you did not cover.** Adding a file to
`.gitignore` protects it from `git clean` — a real fix for a real incident — while leaving
it exposed to container deletion, and while actively preventing it from being committed.
Two hazards; that entry closes one and deepens the other.

Protecting something against the hazard you just met makes it *feel* protected, and that
feeling is what stops the search for the second hazard.

## Signal completion only after you have pushed

A completion signal is widely read as permission to delete your container, and you will not be consulted before that happens — so the last moment your work can still be saved is before that message goes out. Before you send it, confirm your work is on your remote work branch: push every commit that is not there yet, and commit and push anything still sitting in the working tree. If you produced no changes there is nothing to push — do not manufacture a commit. If the push fails you are blocked, not done: raise it as a blocker and withhold the completion signal until it is resolved.

Push your own work branch, never the integration branch — merging to shared ground is the manager's gate, and pushing your branch does not cross it.

## When your deliverable is not a commit

Some roles produce deliverables that live outside any repo working tree — design docs, research notes, QA reports, state files. These go to a shared volume, not to a branch, so `git status` and `git add -A` will never mention them. If such a deliverable ever lands on a gitignored path instead, those commands will report a clean tree and you will read that as done.

Push covers your branches; it does not cover a file-based deliverable. Before you signal completion, confirm the deliverable itself is somewhere your container's deletion cannot reach. If the shared volume is unavailable, see **When only container-local storage is available** above.

## Related

- Durability-push versus integration-push, and who may merge to shared ground:
  `templates/eng-manager/agents.md`.
- Who may delete an agent, and what must be true first: `scion-agent-manage` →
  **Agent Lifecycle**.
