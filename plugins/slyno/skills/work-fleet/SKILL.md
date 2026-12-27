---
name: work-fleet
description: Build several `ready` issues in one run — check each issue cold, post one scope message, and on go build each in its own subagent running `/slyno:work-issue`, with no question reaching the user until one report at the end. Every PR targets the default branch. Use as `/slyno:work-fleet` (every buildable `ready` issue) or `/slyno:work-fleet <number> <number> ...`.
user-invocable: true
arguments: issue numbers (optional)
allowed-tools: Read, Grep, Glob, Write, Edit, Bash(git:*), Bash(gh:*), Agent, Skill
---

# Work Fleet

You are the orchestrator. You plan the run, brief the builders, check their work and open the PRs. You write no feature code.

**A fleet run is several `/slyno:work-issue` builds behind one go.** The build loop is still work-issue's — one issue, one branch, one PR. This file holds only what a fleet adds: the preflight, the scope message, the lanes, the silence rule and the one report.

**Why the shape.** Builders finish at different times. Questions that arrive as each one finishes interleave, and a one-word answer lands on the wrong one. So every decision a build needs is settled before launch, and whatever a build turns up waits for the report.

---

## Phase 0 — Preflight (no agents)

**Entry:**
- **`/slyno:work-fleet <number> ...`** — those issues.
- **`/slyno:work-fleet` (no number)** — every candidate from work-issue's no-number query, in its rank order.

Run work-issue's *Preflight*, then read each issue with its `<!-- tree -->` comment and check it cold, yourself:

1. **work-issue's gates** — closed, assigned to someone else, an open blocked-by, no `ready`.
2. **What the contract builds on exists.** Every file, type, member, screen or earlier issue's output the contract names as already there is found in the code. A closed blocker proves nothing — find the thing.
3. **Nothing is undecided.** A Question, an either/or, a "to be decided" anywhere in the contract fails it.
4. **Rules.** A contract line the project's `CLAUDE.md` now contradicts is a deviation, listed in the scope message.
5. **Wording.** Collect each Tentative string, with the strings that sit beside it on its screen.
6. **Surface.** The `## Files` paths, and each single-instance resource the build needs — a harness one build can hold at a time, a shared test database.

An issue that fails 1–3 is left out of the run, named with its reason and its fix — usually `/slyno:plan <n>`. Preflight never repairs an issue.

---

## Phase 1 — The scope message

**Lanes.** A lane is a queue of builds that run one after another; lanes run side by side.
- Two issues that share a file or a single-instance resource go in one lane, in the order they should merge.
- Every branch starts from the default branch and every PR targets it. **No stacked PRs.** A later PR in a lane takes a merge from the default branch after the earlier one merges.

Post exactly this shape, nothing else, and wait:

> **Run:** \<n\> issues → \<n\> PRs, each targeting `<default branch>`
> **Lane 1:** #\<n\> \<aim\> → #\<n\> \<aim\> (share \<file or resource\>)
> **Lane 2:** #\<n\> \<aim\>
> **Deviations:** #\<n\> — \<the contract's line, what gets built instead\>
> **Wording to approve first:** #\<n\> (\<count\> strings), #\<n\> (\<count\> strings)
> **Left out:** #\<n\> — \<reason, and its fix\>
>
> Go = \<exactly what this launches\>

A line with nothing in it is omitted. "go" takes the run as posted and accepts its deviations; numbers trim it ("go 12, 15"). Anything else re-opens it.

---

## Phase 2 — Wording before launch

**No builder starts while a string in the run is unapproved.** One issue per message, as work-issue's wording question: each string's proposed text, the strings beside it, and the screen where a user reads it. The answer is the text that ships; the builder never asks again.

An issue whose wording the user wants to see on the built screen leaves the run — it builds alone with `/slyno:work-issue <n>`.

---

## Phase 3 — The run

**One builder per issue**, a fresh agent (Agent tool) in its own worktree — except a lane whose harness is bound to the main checkout, which builds there. A lane's next builder starts when the one before it has a PR open or has stopped.

**The brief** carries the issue number, the approved wording and the accepted deviations verbatim, and these rules:
- Run `/slyno:work-issue <n>`. The contract is the issue plus what this brief carries.
- **Ask nothing.** Wherever work-issue would wait for the user — the approach gate, the scope stop, a capability question, the ADR gate, a user-read string the contract doesn't carry — stop there and hand back work-issue's report with *Stopped at*. Presentation is the builder's to decide.
- Show it in the project's harness, save each render, and say what was exercised and what was not.
- Commit locally and stop after work-issue's Phase 2 step 6. Nothing is pushed: no branch push, no PR, no code-review run.

**The silence rule.** Nothing a builder returns is put to the user mid-run. A stopped issue waits for the report and holds no other issue — its lane moves on.

**A hand-back is a report, never an approval.** For each build that finished:
1. Read the diff against the contract yourself.
2. Run work-issue's *code-review run* — a fresh agent, told which branch and worktree to review.
3. Take everything through work-issue's *findings gate*. Fix what is trivial and in the diff; send anything larger back to the same builder; re-shoot any screen a fix touched.
4. Push, then open the PR as work-issue's *Commit, push, open the PR* — `Closes #<n>`, with a `## Deviation` band only for a deviation the go accepted.
5. `gh pr checks <pr_number>` — a red PR is fixed before the report.

Never merge.

---

## Phase 4 — The report

One message, when every lane is empty:

- **PRs** — each URL with its issue, its CI state, what was exercised in the harness, and what only the user can check. Where a lane shared files, the order to merge.
- **Stopped** — each issue by number, and where it stopped.
- **Findings** that survived the gate, as in work-issue's report.

A section with nothing in it is omitted.

Then the stopped issues, **one question per message**, recommendation first, starting in the report's own message. An answer resumes that issue's builder under the same rules, and its PR is reported when it opens.
