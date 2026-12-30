---
name: sync-default
description: Switch to the default branch and pull latest after a PR has been merged.
user-invocable: true
allowed-tools: Bash(git:*)
---

# Sync Default

The user's PR has been merged.

1. Switch to the default branch and pull, in one shot:
   ```bash
   git switch main && git pull
   ```
   The default branch is `main` on these repos. If `git switch main` fails (different default, e.g. `master`), switch to that branch instead, then pull. Keep each command plain — no command substitution `$(...)` or `var=...` assignment prefixes, which defeat the prefix-based permission allowlist and force a prompt.
2. Delete local branches whose upstream is gone — squash-merges never read as merged, so a pruned remote is the merge signal:
   ```bash
   git fetch --prune
   git branch -vv
   ```
   A `+` marks a branch checked out in a worktree, which git will not delete. For each `[gone]` one, find its path with `git worktree list` and run `git worktree remove <path>` first, never with `--force`. A refusal means it holds uncommitted work: leave the worktree and its branch.

   Then `git branch -D <name> <name> ...` with every other `[gone]` branch written literally — no `xargs`, and plain commands (step 1). None gone → skip.
3. Delete the branches the harness made for agent worktrees, listed as `worktree-agent-...`: `git branch -d <name> <name> ...`, never `-D`. Git refuses one that is checked out or not merged, and it stays. None → skip.
4. Report the current branch, latest commit, any worktrees and branches deleted, and anything left with its reason.
