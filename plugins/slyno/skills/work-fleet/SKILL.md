---
name: work-fleet
description: Build several pieces of work in one run — `ready` issues by default, or a scope the user describes. Check each piece cold, post one scope message, and on go build each in its own subagent, with no question reaching the user until one report at the end. Every PR targets the default branch. Use as `/slyno:work-fleet` (every buildable `ready` issue), `/slyno:work-fleet <number> <number> ...`, or `/slyno:work-fleet <what to build>`.
user-invocable: true
arguments: issue numbers, or a description of the run (optional)
allowed-tools: Read, Grep, Glob, Write, Edit, Bash(git:*), Bash(gh:*), Agent, Skill
---

# Work Fleet

You are the orchestrator. You plan the run, brief the builders, check their work and open the PRs. You write no feature code.

**A fleet run is several builds behind one go.** The build loop is still `/slyno:work-issue`'s — one piece of work, one branch, one PR. This file holds only what a fleet adds: the preflight, the scope message, the lanes, the silence rule and the one report.

**Why the shape.** Builders finish at different times. Questions that arrive as each one finishes interleave, and a one-word answer lands on the wrong one. So every decision a build needs is settled before launch, and whatever a build turns up waits for the report.

**Models.** Builders and reviewers run as `model: "opus"`, `effort: "medium"`, unless the project's `CLAUDE.md` names another. The orchestrator runs on the session's model.

---

## Phase 0 — Preflight (no agents)

**Entry — issues are the default:**
- **`/slyno:work-fleet <number> ...`** — an issue run over those issues.
- **`/slyno:work-fleet` (no argument)** — an issue run over every candidate from work-issue's no-number query, in its rank order.
- **`/slyno:work-fleet <what to build>`**, or no argument when the conversation has just described the run — a described run.

Run work-issue's *Preflight*, then check each piece cold, yourself.

### An issue run
Read each issue with its `<!-- tree -->` comment:

1. **work-issue's gates** — closed, assigned to someone else, an open blocked-by, no `ready`.
2. **What the contract builds on exists.** Every file, type, member, screen or earlier issue's output the contract names as already there is found in the code. A closed blocker proves nothing — find the thing.
3. **Nothing is undecided.** A Question, an either/or, a "to be decided" anywhere in the contract fails it.
4. **Rules.** A contract line the project's `CLAUDE.md` now contradicts is a deviation, listed in the scope message.
5. **Wording.** Collect each Tentative string, with the strings that sit beside it on its screen.
6. **Surface.** The `## Files` paths, and each single-instance resource the build needs — a harness one build can hold at a time, a shared test database.

An issue that fails 1–3 is left out of the run, named with its reason and its fix — usually `/slyno:plan <n>`. Preflight never repairs an issue.

### A described run
There is no issue behind it, so preflight writes each contract:

1. **Open what the run will touch** before splitting it. A split made on a guess gates on a guess.
2. **Split it into builds**, each one branch and one PR, each the smallest piece that can be checked on its own. A build carries its aim in one sentence, the files it adds or changes, and its check — the command or harness run that shows it works.
3. **Ask what only the user can decide** — a capability by work-issue's *The boundary*, a user-read string — one question per message, recommendation first, before the scope message. Don't manufacture questions.
4. **Surface**, as for an issue.

---

## Phase 1 — The scope message

**Lanes.** A lane is a queue of builds that run one after another; lanes run side by side.
- Two builds that share a file or a single-instance resource go in one lane, in the order they should merge.
- Every branch starts from the default branch and every PR targets it. **No stacked PRs.** A later PR in a lane takes a merge from the default branch after the earlier one merges.

Post exactly this shape, nothing else, and wait:

> **Run:** \<n\> builds → \<n\> PRs, each targeting `<default branch>`
> **Lane 1:** #\<n\> \<aim\> → #\<n\> \<aim\> (share \<file or resource\>)
> **Lane 2:** #\<n\> \<aim\>
> **Deviations:** #\<n\> — \<the contract's line, what gets built instead\>
> **Wording to approve first:** #\<n\> (\<count\> strings), #\<n\> (\<count\> strings)
> **Left out:** #\<n\> — \<reason, and its fix\>
>
> Go = \<exactly what this launches\>

In a described run each build takes a number from 1 in place of the issue number, and its entry reads `<n> <aim> — <files>, checked by <check>`.

A line with nothing in it is omitted. "go" takes the run as posted and accepts its deviations; numbers trim it ("go 12, 15"). Anything else re-opens it.

---

## Phase 2 — Wording before launch

**No builder starts while a string in the run is unapproved.** One build per message, as work-issue's wording question: each string's proposed text, the strings beside it, and the screen where a user reads it. The answer is the text that ships; the builder never asks again.

A build whose wording the user wants to see on the built screen leaves the run — it builds alone, with `/slyno:work-issue <n>` or `/slyno:quick-code`.

---

## Phase 3 — The run

**One builder per build**, a fresh agent (Agent tool) in its own worktree — except a lane whose harness is bound to the main checkout, which builds there. A lane's next builder starts when the one before it has a PR open or has stopped.

**The brief** carries the contract, the approved wording and the accepted deviations verbatim — in a described run, the user's own words too — and these rules:
- **An issue:** run `/slyno:work-issue <n>`. The contract is the issue plus what this brief carries.
- **A described build:** follow `/slyno:quick-code`'s *Build — the one loop*. The scope message's entry is the approach the user said go to; quick-code's gate is already passed, and its "say go" line is skipped.
- **Ask nothing.** Wherever work-issue would wait for the user — the approach gate, the scope stop, a capability question, the ADR gate, a user-read string the contract doesn't carry — stop there and hand back work-issue's report with *Stopped at*. Presentation is the builder's to decide.
- Show it in the project's harness, save each render, and say what was exercised and what was not.
- Commit locally and stop after work-issue's Phase 2 step 6. Nothing is pushed: no branch push, no PR, no code-review run.

**The silence rule.** Nothing a builder returns is put to the user mid-run. A stopped build waits for the report and holds no other build — its lane moves on.

**A hand-back is a report, never an approval.** For each build that finished:
1. Read the diff against the contract yourself.
2. Verify it yourself — read the renders, run the build's check — whatever the builder reported.
3. Run work-issue's *code-review run* — a fresh agent, told which branch and worktree to review.
4. Take everything through work-issue's *findings gate*. Fix what is trivial and in the diff; send anything larger back to the same builder; re-shoot any screen a fix touched.
5. Push, then open the PR as work-issue's *Commit, push, open the PR*. An issue's body is `Closes #<n>`, with a `## Deviation` band only for a deviation the go accepted; a described build's is quick-code's full body.
6. `gh pr checks <pr_number>` — a red PR is fixed before the report.

Merge only where the project's `CLAUDE.md` has the orchestrator merge. Otherwise never.

---

## Phase 4 — The report

One message, when every lane is empty:

- **PRs** — each URL with its issue or build number, its CI state, what was exercised in the harness, and what only the user can check. Where a lane shared files, the order to merge.
- **Stopped** — each build by number, and where it stopped.
- **Findings** that survived the gate, as in work-issue's report.

A section with nothing in it is omitted.

Then the stopped builds, **one question per message**, recommendation first, starting in the report's own message. An answer resumes that build's builder under the same rules, and its PR is reported when it opens.
