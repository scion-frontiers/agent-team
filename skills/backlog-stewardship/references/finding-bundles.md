# Finding bundle candidates

Use with "Shared implementation bundles" in the skill; the bundle rules there
decide validity. This reference covers finding candidates across a backlog too
large to compare by hand. It names signals, not required tools.

## Why one signal is not enough

Issues written in neutral, behavior-level language often name no file, so file
matching alone misses many valid pairs. Text similarity finds them but also pairs
unvetted flakes, phased epic children, duplicates and already-fixed issues.
Combine cheap recall signals, then vet a small candidate set against code.

## Stages

1. **Filter.** Start from issues the steward may propose: open, unowned, not on
   hold, not epics, within the size the project bundles. Read owner claims in
   comments and issue bodies, and exclude issues whose root cause is not
   established.
2. **Generate candidates (recall).** Take the union of:
   - shared files, symbols or directories named in issue text. Weight rare files
     above files that most changes touch, and ignore docs and generated files;
   - files that change together in recent history (for example
     `git log --name-only` over the last few hundred commits). This catches
     coupling across languages or layers that paths do not show;
   - direct links between candidate issues;
   - text similarity of title and body, by whatever means the project provides.
     Use it to recover pairs without paths, never as evidence of a shared surface.
3. **Triage (cheap).** Sort each pair into: same change surface, duplicate or
   subset, phased or blocked, or unrelated. Where the project enables
   `scion system-one evaluate`, it can make this first sort; if it is
   unavailable or refuses, sort by hand. Treat its verdict as triage, never as
   evidence of a shared surface. Keep same-surface pairs. Send
   duplicates to dedupe handling, not to a bundle. Form clusters of two to a few
   issues and split larger components. Do not mix review or release tiers.
4. **Vet against code (required).** For each surviving cluster, read the code at a
   named revision and every comment, then record:
   - each issue still reproduces or is still unfixed at that revision (cite location);
   - the overlap is in real logic or tests, not a one-line registration;
   - no hold, lane claim, pending decision or re-scope sits in the comments;
   - no issue is a strict subset of another;
   - one worker can deliver it as one coherent PR;
   - implementation order and the shared validation command.
   When code cannot be located or the cause is unclear, reject.
5. **Propose.** Record the bundle as the skill requires, with the revision it was
   vetted at. Before dispatch, re-check if its target files changed since then.

## By-products

Vetting also produces already-fixed and duplicate candidates. Route them for
closure under the project's authority rules, and vetted standalone issues for
normal refill. Record whether each dispatched bundle landed as one PR, split or
ejected an item, and tighten candidate thresholds when clean landings drop.
