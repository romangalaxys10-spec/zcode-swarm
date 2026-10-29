---
name: swarm
description: Partition a refactor into non-overlapping slices and run one isolated agent per slice in its own git worktree, merging only verified branches. Use for large mechanical refactors where slices are independent.
---

# Swarm

## Procedure

1. PARTITION: split the refactor into N slices (one file or module each).
   Build the slice table: slice id, files touched, instruction. If any two
   slices touch the same file, REFUSE and tell the user which files collide.
   Max N = 4 concurrent.
2. WORKTREE per slice: `python3 skills/swarm/scripts/worktree_tool.py create
   --repo . --branch swarm/<slice-id>` (creates and checks out the worktree).
3. AGENT per slice: one fresh subagent, self-contained brief: the slice
   instruction, the exact files it may touch, the worktree path, the test
   command, and "touch nothing else".
4. VERIFY per slice: `worktree_tool.py test --path <worktree> -- <test cmd>`
   (runs with a timeout). A slice that fails tests is quarantined: its branch
   stays as refs/heads/swarm/<slice-id>, never deleted silently.
5. MERGE sequentially into main: merge one verified branch, re-run the full
   test suite, only then merge the next. A failing merge aborts the rest and
   reports state.
6. CLEANUP: list worktrees with `worktree_tool.py list --repo .`; remove only
   merged ones.

## Hard rules

- Never merge two branches without a test run in between.
- Quarantined branches are reported, not deleted.
- The user's current branch is never checked out inside a worktree.
