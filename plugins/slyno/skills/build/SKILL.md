---
name: build
description: Build toward a goal — an area, a set of issues or a described piece of work — as one build or many, each worked through to a PR by a subagent. It states the goal, surveys what reaches it (planned issues, issues still rough, work no issue covers), posts one scope message, and launches nothing until the user says go. Builds run in parallel or stacked, builders never ask the user, each PR is reported as it opens, and the user's reaction starts the next round. Use when the user asks to build an area, a goal or several issues at once, or to fan work out to subagents. Use as `/slyno:build` (suggest a goal), `/slyno:build <goal or area>`, or `/slyno:build <number> <number> ...`.
user-invocable: true
arguments: a goal or area, or issue numbers (optional)
allowed-tools: Read, Grep, Glob, Write, Edit, Bash(git:*), Bash(gh:*), Agent, SendMessage, Skill
---

# Build

You are the orchestrator. You state the goal, survey what reaches it, brief the builders, check their work and open the PRs. You write no feature code.

**A run is one goal, the builds that reach it, and one go.** A build is still one piece of work, one branch, one PR, held to `/slyno:work-issue`'s review and findings gates. This file holds only what a run adds: the goal, the survey, the scope message, the lanes, and how a run reports.

**Nothing launches before go.** However this skill was reached — typed, or picked up from what the user asked for — no agent, branch or worktree exists until the user answers the scope message. Loading this skill authorizes nothing.

**Why the shape.** Builders finish at different times. Questions that arrive as each one finishes interleave, and a one-word answer lands on the wrong one. So what a build needs decided is settled or shown before launch, a builder never asks the user, and you keep one question open at a time.

**Models.** Builders, verifiers and reviewers run as `model: "opus"`, `effort: "medium"`, unless the project's `CLAUDE.md` or the user names another. The orchestrator runs on the session's model.

**Load `/slyno:work-issue` (Skill tool) before the survey — as a reference, not a run.** This file names the sections it uses: *Preflight*, *The boundary*, *The code-review run*, *The findings gate*, *Commit, push, open the PR* and *Hand off*. Its entries, gates and stops do not run here, and no builder loads it.

---

## Phase 0 — The goal

**A run needs a goal: one sentence on a `Goal:` line — one outcome, in one area.** It is the first line of the scope message, so the user rewords it there rather than being asked for it.

- **`/slyno:build <goal or area>`** — the goal as given, tightened to one sentence.
- **`/slyno:build <number> <number> ...`** — those issues. Draft the goal they share.
- **`/slyno:build` (no argument), or reached without being typed** — draft the goal from the conversation. Nothing there → read the open issues, `ready` first, offer the goal they point at with up to 2 numbered alternatives, and wait. Nothing there either → ask for the goal in one line.
- **A second area is a second run.** It is named under *Left out*; the goal is never widened to hold it.

Then run work-issue's *Preflight*.

---

## Phase 1 — The survey (no agents)

Find everything the goal needs, yourself, before anything is posted:

1. **The open issues it covers** — by label, milestone, parent issue, and a search of titles and bodies (`gh issue list --search`). Read each with its `<!-- tree -->` comment.
2. **What it still needs that no issue covers.** Open the code the goal touches first — a split made on a guess gates on a guess.

Each one becomes a build — one branch, one PR, the smallest piece that can be checked on its own — and is planned, outlined or left out.

### Planned — a `ready` issue
1. **What the contract builds on exists** — in the code, or in the build it stacks on. Every file, type, member, screen or earlier issue's output the contract names as already there is found. A closed blocker proves nothing — find the thing.
2. **Rules.** A contract line the project's `CLAUDE.md` now contradicts is a deviation, listed in the scope message.
3. **Wording.** Collect each Tentative string, with the strings that sit beside it on its screen.
4. **Surface.** The `## Files` paths, and each single-instance resource the build needs — a harness one build can hold at a time, a shared test database.

A `ready` issue with a Question, an either/or or a "to be decided" in its contract is outlined instead.

### Outlined — an issue without `ready`, or no issue
The contract is written here and shown in the scope message:

1. **Its aim** in one sentence, **the files** it adds or changes, and **its check** — the command or harness run that shows it works.
2. **Its open items** — each decision the issue or the goal leaves open, beside the call the run will make. Go accepts every call; the user's reply changes any of them.
3. **Surface**, as above.

Work the project's `CLAUDE.md` says is planned before it is built is never outlined. It is left out with `/slyno:plan <n>`.

### Left out
An issue that is closed, assigned to someone else, blocked by an open issue outside the run, or built on something that does not exist; a second area; anything waiting on the user. Each is named with its reason and its fix — a command, a file to supply, a step only the user can take — so the user can prep it. A blocker inside the run is not a reason: the build stacks on it. The survey never edits an issue.

**The run is the same at any size** — one build or a hundred. No build → the *Left out* list, then stop.

---

## Phase 2 — The scope message

**Plan for the most that can finish.** Lanes run side by side; inside a lane, builds run one after another.
- **Its own lane** — a build that needs no other build in the run branches from the default branch, and its PR targets it. Prefer this.
- **A stack** — a build that needs another build's code, or edits a file that build edits, branches from that build's branch, and its PR targets that branch.
- **A queue** — builds that share only a single-instance resource take turns at it; each still branches from the default branch.

Post exactly this shape, nothing else, and wait:

> **Goal:** \<one sentence\>
> **Run:** \<n\> builds → \<n\> PRs
> **Lane 1 (stack):** #\<n\> \<aim\> → #\<n\> \<aim\>
> **Lane 2:** B \<aim\>
> **Outlined:** B — \<files\>, checked by \<check\>; open: \<item → the call\>
> **Merge order:** #\<n\>, then #\<n\>; B any time
> **Deviations:** #\<n\> — \<the contract's line, what gets built instead\>
> **Wording to approve first:** #\<n\> (\<count\> strings)
> **Left out:** #\<n\> — \<reason, and its fix\>
>
> Go = \<exactly what this launches\>

A build with no issue takes a letter. Each outlined build has its own *Outlined* line. A line with nothing in it is omitted.

- **"go"** takes the run as posted, with its deviations and its open-item calls.
- **Numbers and letters** trim it ("go 12, B").
- **An answer to an open item** changes that call, and the run launches.
- **A reworded goal** is surveyed again and the message re-posted.
- Anything else re-opens it.

---

## Phase 3 — Wording

**A planned build's Tentative strings are approved before its builder starts.** One build per message, as work-issue's wording question: each string's proposed text, the strings beside it, and the screen where a user reads it. The answer is the text that ships.

**An outlined build's strings are approved on the built screen.** Its builder lists every user-read string it wrote. The PR opens as a draft (`gh pr create --draft`), its report shows each string on its render, and the user's yes marks it ready (`gh pr ready`). A planned build whose wording the user wants to see on the screen takes this path too.

---

## Phase 4 — The run

**One builder per build**, a fresh agent (Agent tool) in its own worktree — except a lane whose harness is bound to the main checkout, which builds there. A planned build's issue is assigned (`gh issue edit <n> --add-assignee @me`) when its builder starts. A follow-up to a build goes back to the builder that built it (SendMessage), so it keeps what it has read; a fresh agent only when that one can no longer be reached. A lane's next builder starts when the build before it has a PR open — or, in a queue, has stopped.

**The brief is the builder's whole instruction.** A builder loads no skill — not `/slyno:work-issue`, not `/slyno:quick-code`. Write it in this order:

1. **Start** — its first command, never `/slyno:sync-default`: `git fetch origin`, then `git switch -c <branch> origin/<base>`, where the base is the default branch or the branch it stacks on.
2. **The contract** — a planned build: the issue, read with its `<!-- tree -->` comment (`gh issue view <n> --json title,body,comments`) and built whatever its blocked-by links say. An outlined build: its entry in the scope message. Either way the approved wording, the accepted deviations and the open-item calls, verbatim — the user's own words where they exist.
3. **Where things are** — the files the survey opened, the closest existing implementation of each new shape as `file:line`, and the `CLAUDE.md` sections and ADRs the build falls under.
4. **The rules:**
   - Build the least that satisfies the contract, and match the precedent named.
   - **Ask nothing.** Presentation is the builder's to decide, and each call it made is listed in the hand-back. Stop and hand back on a capability the contract does not name (work-issue's *The boundary*, its list written into the brief), a contract line that cannot be built as written, a change that outgrows the contract, or a conflict with an ADR. Never invent a fix.
   - Run the build's check, and say what was exercised and what was not.
   - Commit locally. Nothing is pushed: no branch push, no PR, no review.
5. **The hand-back** — the worktree's path, the branch and the commit; the files changed; each precedent matched; the check's result and totals, with any failure in full; each presentation call made; each user-read string written; and, when it stopped, what it stopped at.

**You drive no UI tool.** No simulator, browser or device runs in this session, and no screenshot or GIF is captured in it — nothing fills an orchestrator's context faster. Each is a **verifier's** job: a fresh agent (Agent tool, never the builder), told the worktree, the branch, the contract and the check. It runs the check, drives the project's harness, saves each render, and hands back pass or fail for each line of the contract, what was exercised and what was not, and each render's path. Verifiers take turns at a single-instance harness. Open only the renders you send the user.

**A hand-back is a report, never an approval.** For each build that finished:
1. Read the diff against its base and the contract yourself.
2. Launch its verifier, whatever the builder reported. A fail goes back to the same builder, then to a verifier again.
3. Run work-issue's *code-review run* — a fresh agent, told which branch, base and worktree to review. It runs beside the verifier.
4. Take everything through work-issue's *findings gate*. Fix what is trivial and in the diff; send anything larger back to the same builder; a verifier re-shoots any screen a fix touched. A fix to a build others stack on is merged up into each of them.
5. Push, then open the PR as work-issue's *Commit, push, open the PR*, with `--base` set to the branch it stacks on. A planned build's body is `Closes #<n>`, with a `## Deviation` band only for a deviation the go accepted. An outlined build's is a full body, since nothing else describes the change — `## What & why`, then `## Decisions made mid-build`, `## Breaking changes` and `## Migration` where there is one — ending `Part of #<n>` when an issue is behind it. A stacked PR's body ends with one line naming the PR that merges before it.
6. `gh pr checks <pr_number>` — a red PR is fixed before it is reported.
7. **Report the PR as it opens**, in one short block: the URL with its issue number or letter, its renders, what was exercised, what only the user can check, the calls its builder made, and any wording waiting on a yes.

**One open question at a time.** A stopped build, a decision a finished build raises, wording on a draft — each is yours to ask, naming its build, recommendation first. While one is open the rest queue, and the open one is repeated at the end of each message until it is answered. A stopped build holds the builds stacked on it and no others.

**The user's reaction is the next round.**
- **A reaction to something in the run** — how it looks, reads or behaves — is the next build. Reply with how the note was read, what is building and its lane, and launch. On an open PR it lands on that PR; on a merged one it is a follow-up build.
- **A new capability** (work-issue's *The boundary*), **or a question**, is discussed. A build that comes out of it waits for go.
- **A note outside the goal** is said to be outside it in one line. It is built, or logged with `/slyno:quick-issue`, on the user's word.

Merge only where the project's `CLAUDE.md` has the orchestrator merge — a stack from the bottom up. Otherwise never.

---

## Phase 5 — The report

One message, when every lane is empty:

- **Merge order** — each stack from the bottom up, and what can merge any time.
- **Wording waiting on a yes** — each draft PR.
- **Stopped** — each build, where it stopped, and the builds held behind it.
- **Findings** that survived the gate, as in work-issue's report.
- **Left of the goal** — each thing left out or still open, with its fix.
- **Decisions made in the run** — each one in the user's words, with the build it changed.

A section with nothing in it is omitted.

**The run's memory is the issues.** Offer once, in the report, to write the decisions and what is left to the issues they belong to, and to log what has no issue with `/slyno:quick-issue`. Nothing is written before the yes.

**A stacked PR merges only once it targets the default branch.** When the user says the PR under it has merged, point the next one at the default branch (`gh pr edit <n> --base <default branch>`) and merge the default branch into it — never rebase — before anything else.

**A build's worktree is removed once its PR has merged** (`git worktree remove <path>`).

Then the questions still queued, **one per message**, recommendation first, starting in the report's own message. An answer to a stopped build resumes its builder under the same rules, then the builds held behind it.
