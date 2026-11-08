---
name: sync-default
description: Switch to the default branch and pull latest after a PR has been merged.
user-invocable: true
allowed-tools: Bash(git:*)
---

# Sync Default

The user's PR has been merged. Switch to the default branch and pull the latest changes.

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
   Then `git branch -D <name> <name> ...` with every `[gone]` branch written literally — never piped through `xargs` or `$(...)`. None gone → skip.
3. Report the current branch, latest commit, and any branches deleted.
