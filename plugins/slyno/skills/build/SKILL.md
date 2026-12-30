---
name: build
description: Build toward a goal — an area, a set of issues or a described piece of work — as one build or many, each worked through to a PR by a subagent. It states the goal, surveys what reaches it (planned issues, issues still rough, work no issue covers), posts one scope message, and launches no builder until the user says go. Builds run in parallel or stacked, builders never ask the user, each PR is reported once any CI on it finishes, and the user's reaction starts the next round. Use when the user asks to build an area, a goal or several issues at once, or to fan work out to subagents. Use as `/slyno:build` (suggest a goal), `/slyno:build <goal or area>`, or `/slyno:build <number> <number> ...`.
user-invocable: true
arguments: a goal or area, or issue numbers (optional)
allowed-tools: Read, Grep, Glob, Write, Edit, Bash(git:*), Bash(gh:*), Agent, SendMessage, Skill
---

# Build

You are the orchestrator. You state the goal, survey what reaches it, brief the builders, rule on what comes back and open the PRs. You open no build's diff and fix no build yourself.

**A run is one goal, the builds that reach it, and one go.** A build is still one piece of work, one branch, one PR, held to `/slyno:work-issue`'s review and findings gates. This file holds only what a run adds.

**Nothing launches before go.** However this skill was reached — typed, or picked up from what the user asked for — no builder, branch or worktree exists until the user answers the scope message. Loading this skill authorizes nothing.

**Why the shape.** Builders finish at different times. Questions that arrive as each one finishes interleave, and a one-word answer lands on the wrong one. So what a build needs decided is settled or shown before launch, a builder never asks the user, and you keep one question open at a time.

**Models.** The research agent, builders, diff readers and verifiers run as `model: "opus"`, `effort: "medium"`, unless the project's `CLAUDE.md` or the user names another. The orchestrator runs on the session's model.

**Load `/slyno:work-issue` (Skill tool) before the survey — as a reference, not a run.** This file names the sections it uses: *Preflight*, *The boundary*, *The code-review run*, *The findings gate*, *Commit, push, open the PR* and *Hand off*. Its entries, gates and stops do not run here. No builder loads it; each reads *The code-review run* and *The findings gate* from its file, so both skills review the same way.

---

## Phase 0 — The goal

**A run needs a goal: one sentence on a `Goal:` line — one outcome, in one area.** It is the first line of the scope message, so the user rewords it there rather than being asked for it.

- **`/slyno:build <goal or area>`** — the goal as given, tightened to one sentence.
- **`/slyno:build <number> <number> ...`** — those issues. Draft the goal they share.
- **`/slyno:build` (no argument), or reached without being typed** — draft the goal from the conversation. Nothing there → read the open issues, `ready` first, offer the goal they point at with up to 2 numbered alternatives, and wait. Nothing there either → ask for the goal in one line.
- **A second area is a second run.** It is named under *Left out*; the goal is never widened to hold it.

Then run work-issue's *Preflight*.

---

## Phase 1 — The survey

Find everything the goal needs before anything is posted:

1. **The open issues it covers** — by label, milestone, parent issue, and a search of titles and bodies (`gh issue list --search`). Read each with its `<!-- tree -->` comment.
2. **What it still needs that no issue covers** — each piece as a one-sentence aim, settled only once the research agent below has reported: a split made on a guess gates on a guess.
3. **Where the code is.** After the issues are read, launch one research agent for the whole run (Agent tool, `subagent_type: "general-purpose"`), given the goal and each build's contract — its aim, where no issue holds one. It edits nothing. It checks each contract line against the code and hands back, per build, whether what the line builds on exists, is missing or conflicts, with `file:line`; the files, the line ranges that matter and the closest existing implementation as `file:line`; the strings that sit beside each new or changed one on its screen; and each file two builds share. Open code yourself only to settle a doubt.

Each issue and each piece becomes a build — one branch, one PR, the smallest piece that can be checked on its own — and is planned, outlined or left out.

### Planned — a `ready` issue
1. **What the contract builds on exists** — in the code, or in the build it stacks on. The research agent finds every file, type, member, screen or earlier issue's output the contract names as already there. A closed blocker proves nothing — it finds the thing.
2. **Rules.** A contract line that the code, as the research agent found it, or the project's `CLAUDE.md` now contradicts is a deviation, listed in the scope message.
3. **Wording.** Collect each Tentative string, with the strings that sit beside it on its screen.
4. **Surface.** The `## Files` paths, and each single-instance resource the build needs — a harness one build can hold at a time, a shared test database.

A `ready` issue with a Question, an either/or or a "to be decided" in its contract is outlined instead.

### Outlined — an issue without `ready`, or no issue
The contract is written here and shown in the scope message:

1. **Its aim** in one sentence, **the files** it adds or changes, and **its check** — the command, or the verifier's harness run, that shows it works.
2. **Its open items** — each decision the issue or the goal leaves open, beside the call the run will make. Go accepts every call; the user's reply changes any of them. A call about how something looks comes with a picture of each option, made by an agent before the message is posted. This needs no go.
3. **Its wording** — the proposed text of each string a user will read that the aim already calls for, with the strings that sit beside it on its screen.
4. **Surface**, as above.

Work the project's `CLAUDE.md` says is planned before it is built is never outlined. It is left out with `/slyno:plan <n>`.

### Left out
An issue that is closed, assigned to someone else, blocked by an open issue outside the run, or built on something that does not exist; a second area; anything whose code cannot be written until the user takes a step. Each is named with its reason and its fix — a command, a file to supply, a step only the user can take — so the user can prep it. A blocker inside the run is not a reason: the build stacks on it. Neither is a step the code can be written without: its PR says what is untested. The survey never edits an issue.

**The run is the same at any size** — one build or a hundred. No build → the *Left out* list, then stop.

---

## Phase 2 — The scope message

**Plan for the most that can finish.** Lanes run side by side; inside a lane, builds run one after another.
- **Its own lane** — a build that needs no other build in the run branches from the default branch, and its PR targets it. Prefer this.
- **A stack** — a build that needs another build's code branches from that build's branch, and its PR targets that branch. Builds that only edit the same file keep their own lanes; the one that merges second takes the default branch in first.
- **A lock** — builds that share only a single-instance resource keep their own lanes. The run file names a lock file for each, and every command that uses the resource runs under it (`lockf` on macOS, `flock` on Linux), so it is freed when the command ends, however it ends.
- **The main checkout** — builds whose harness is bound to the main checkout share one lane, and build there.

**Every question the survey can see is in this message**, with the call the run will make, so the builds run uninterrupted after go. A question that comes up later is one the survey could not have known.

Post exactly this shape, plus the pictures of its looks calls, and wait:

> **Goal:** \<one sentence\>
> **Run:** \<n\> builds → \<n\> PRs
> **Lane 1 (stack):** #\<n\> \<aim\> → #\<n\> \<aim\>
> **Lane 2:** B \<aim\>
> **Outlined:** B — \<files\>, checked by \<check\>; open: \<item → the call\>
> **Merge order:** #\<n\>, then #\<n\>; B any time
> **Deviations:** #\<n\> — \<the contract's line, what gets built instead\>, or \<a gap the survey found in the contract, and the call\>
> **Wording:** #\<n\>, \<screen\> — "\<proposed text\>" (beside "\<the strings next to it\>")
> **Left out:** #\<n\> — \<reason, and its fix\>
>
> Go = \<exactly what this launches\>

A build with no issue takes a letter. Each outlined build has its own *Outlined* line, and each string its own *Wording* line. A line with nothing in it is omitted.

- **"go"** takes the run as posted, with its deviations, its open-item calls and its wording.
- **Numbers and letters** trim it to those builds ("go 12, B"). A trim that drops a build another one needs re-posts the message.
- **An answer to an open item, or new text for a string,** changes that call or string, and the run launches.
- **A reworded goal** is surveyed again and the message re-posted.
- Anything else re-opens it.

---

## Phase 3 — Wording

**Wording known before launch is approved by go** — a planned build's Tentative strings and an outlined build's proposed ones. The approved text goes into the brief word for word, and is the text that ships.

**A string the builder had to add is approved on the built screen.** Its builder lists every user-read string it wrote. Where one was not approved, the PR opens as a draft (`gh pr create --draft`), its report shows that string on its render, and the user's yes marks it ready (`gh pr ready`). A string the user wants to see on the screen first takes this path too.

---

## Phase 4 — The run

**The run file.** Before the first launch, write what every agent in the run shares — the brief's *The rules* and *The hand-back*, how the project's harness and shared resources are used, the full path of work-issue's `SKILL.md`, and the lessons in `docs/build-lessons.md` as the default branch has it (`git show origin/<default branch>:docs/build-lessons.md`) — to `build_rules.md` in the scratchpad. Each brief's Start names it, and a lesson an agent hands back is added there by you.

**A lesson is a fact a run hit about the project's tools, harness or machine** — a command that is denied, a step that must come first, a tool that misbehaves — with what to do in its place, in one line. How the code is written is never a lesson: that goes to the user as a finding. A lesson an agent found untrue is removed or reworded in the run file, and two that say one thing become one line.

**One builder per build**, a fresh agent (Agent tool) in its own worktree, or in the main checkout for that lane. A planned build's issue is assigned (`gh issue edit <n> --add-assignee @me`) when its builder starts. A follow-up to a build goes back to the builder that built it (SendMessage), so it keeps what it has read; a fresh agent only when that one can no longer be reached. A lane's next builder starts when the diff reader has nothing to send back on the build before it.

**The brief, with the run file, is the builder's whole instruction.** A builder loads no skill but `/code-review` — not `/slyno:work-issue`, not `/slyno:quick-code` — and a fresh agent it launches runs `/security-review` when one is needed. Write 1 to 3 for each build, in this order; 4 and 5 are written once, in the run file:

1. **Start** — its first command, never `/slyno:sync-default`: `git fetch origin`, then `git switch -c <branch> origin/<base>`, where the base is the default branch or the branch it stacks on — or the local branch, when the base is not pushed yet. Then it reads the run file, named by its full path.
2. **The contract** — a planned build: the issue, read with its `<!-- tree -->` comment (`gh issue view <n> --json title,body,comments`) and built whatever its blocked-by links say. An outlined build: its entry in the scope message. Either way the approved wording, the accepted deviations and the open-item calls, verbatim — the user's own words where they exist. **The check is the one the issue or the scope message names.** The brief adds no proof, search or report to it.
3. **Where things are** — the files the survey found, the closest existing implementation of each new shape as `file:line`, and the `CLAUDE.md` sections and ADRs the build falls under.
4. **The rules:**
   - Build the least that satisfies the contract, and match the precedent named.
   - A mockup in the issue is not an exact spec — work-issue's mockup rule in *The contract*, written out.
   - **Ask nothing.** Presentation is the builder's to decide, and each call it made is listed in the hand-back. Stop and hand back on a capability the contract does not name (work-issue's *The boundary*, its list written out), a contract line that cannot be built as written, a change that outgrows the contract, or a conflict with an ADR. Never invent a fix.
   - Before working around a framework bug, search the merged PRs for it; what one tried and dropped is not tried again.
   - The builder's check is the build, the tests, and any scripted harness run that works side by side with others. A harness that is interactive, or that one build holds at a time, is the verifier's, except to fix a problem only it can show. Say what was exercised and what was not.
   - Write a test only where *What earns a test* in work-issue's `SKILL.md`, at the path in the run file, allows one.
   - **Review before the hand-back**, after every rework too: read *The code-review run* and *The findings gate* in work-issue's `SKILL.md`, at the path in the run file, and follow them. What they ask the user or put in the report goes in the hand-back.
   - Commit locally, review fixes included. Nothing is pushed: no branch push, no PR.
5. **The hand-back** — a short message, and a full report in a scratchpad file of its own that the message names:
   - **The message** — the worktree's path, the branch and the commit; the result of the check, with the suites run and what was exercised, and that the review ran; any failure in full; each decision for the user, with the presentation calls made, any breaking change or migration, and each review finding that survived and was not fixed, with its `file:line` and disposition; each user-read string written; what was not tested; each thing about the tools, the harness or the machine that cost it a retry; each lesson in the run file it found untrue; and, when it stopped, what it stopped at.
   - **The file** — the files changed; each precedent matched; the check's totals; and each review finding, dropped ones included, with its `file:line` and what was done about it or why nothing was.

**You drive no UI tool.** No simulator, browser or device runs in this session, and no screenshot or GIF is captured in it — nothing fills an orchestrator's context faster. Each is a **verifier's** job: a fresh agent for each build (Agent tool, never the builder), told the worktree, the branch, the contract, the check and the run file's path. It drives the project's harness through each line of the contract a user would see, and saves each render. One device covers every line. A second device or area repeats only the lines the contract names for it. The brief adds no check beyond the contract and the screens the build changed. When you have it check something other than what the issue names, the PR body and the report say what the issue asked for and what was checked instead. A check the builder ran to a pass on the same commit is not run again; the verifier runs what the builder did not. It hands back as a builder does. The message: pass or fail for each line of the contract, what was exercised, any failure in full, anything clipped or overlapping, any decision for the user, any user-read string the contract does not have, what was not tested, the path of each render that shows a contract line or such a string, each thing that cost it a retry and each lesson in the run file it found untrue. The file: the steps run for each line, and every other render's path. Verifiers take turns at a single-instance harness. A harness call that fails or times out is retried once; a second failure is handed back as the harness not answering, never waited on. Open only the renders you send the user.

**A hand-back is a report, never an approval.** For each build that finished:
1. Rule on the calls and behavior in the builder's message; anything you would change goes back first. A hand-back with no review goes back for one. Then launch its verifier and its diff reader side by side, whatever else the builder reported.
2. The **diff reader** is a fresh agent for each build (Agent tool, never the builder), told the worktree, the branch, its base, the contract with every change made since the brief, on each re-read too, and the paths of the run file and the builder's report file. It reads the diff against the contract, and checks each review finding the builder dropped against the code. It hands back "nothing wrong", or a list with `file:line`: work missed or changed, work added, a test work-issue's *What earns a test* does not allow, a finding wrongly dropped. It edits nothing and talks only to you.
3. Take what the diff reader, the verifier and the review left open through work-issue's *findings gate*. A fail on any line you gave the verifier, or anything it reports as clipped or overlapping, always goes back. Send the same builder one combined list, trivial fixes included; only you send it work. After each fix the diff reader reads the diff again, and a verifier checks again what failed and re-shoots any screen the fix touched, before the PR opens. A fix that changes what the user sees, or what the contract decided, is asked first. A fix to a build others stack on is merged up into each of them, each once its own builder has handed back.
4. Push and open the PR as work-issue's *Commit, push, open the PR*, with `--base` set to the branch it stacks on. An outlined build's body is a full one, since nothing else describes the change — `## What & why`, then `## Decisions made mid-build`, `## Breaking changes` and `## Migration` where there is one — ending, when an issue is behind it, `Closes #<n>` when the build finishes its issue and `Part of #<n>` when it does not. Any body, a planned build's `Closes #<n>` included, takes work-issue's `## Not proven` section, by the rule there. A stacked PR's body ends with one line naming the PR that merges before it.
5. `gh pr checks <pr_number>` — pending checks are waited for in the background, and a red PR goes back to its builder, the fix checked as in step 3, before it is reported. A PR that no CI runs on has nothing to wait for.
6. **Report each PR once, when its checks have finished, or as soon as it opens when no CI runs on it**, in one short block: the URL with its issue number or letter, its renders, what was exercised, what its *Not proven* section says, the calls its builder made, and any wording waiting on a yes. Leave out a render that shows something another build in the run fixes. If every render shows it, say so in the message. The block ends with the PR list.

**The PR list is every open PR in the run, in merge order**, one numbered line each: its full URL, its issue number or letter with its aim, and its state — *merge now*, *merge now, untested: \<what only the user's step would prove\>*, *checks running*, *after \<the URL of the PR it stacks on\>*, or *waits on you: \<the wording that needs a yes\>*. It ends every message that says a PR opened, was reported or merged. **A PR is named by its full URL in every message**, never by a bare number.

**One open question at a time.** A stopped build, a decision a finished build raises, wording on a draft — each is yours to ask, naming its build, recommendation first. While one is open the rest queue, and the open one is repeated in one line — its build, the question, its options — at the end of each message until it is answered. A stopped build holds the builds stacked on it and no others.

**A question about how something looks comes with a picture of each option**, in the scope message too — a render where it is built, a mock-up made by an agent where it is not.

**A wake-up that brings no hand-back gets one line** naming what is still running, and nothing else, not even the open question.

**The user's reaction is the next round.**
- **A reaction, or an instruction to add something, is its own go**, at any point in the run and a new capability included. Launch it, and reply with how the note was read, which build each part went to, and its lane. A note with several parts is split, and each part goes where its work is:
  - **A build not started yet** — into its brief.
  - **A build still being built** — to its builder (SendMessage), naming the contract line it replaces.
  - **A build being checked, or with an open PR** — to the builder that built it, on the same branch, a text change included. An open PR goes back to draft (`gh pr ready <n> --undo`) until the diff reader and a verifier pass what changed, on the new commit.
  - **A merged build, or no build in the run** — a new builder in its own lane, from the default branch.
  - **Work that needs code a running build is still writing** — a new build stacked on that one, started as that lane's next build.
- **What an addition leaves open is asked in the same reply**, its new wording included. The builder works meanwhile, and the answer is sent to it.
- **A question, or a note that does not say what to build,** is discussed. A build that comes out of it waits for go.
- **A note outside the goal** is said to be outside it in one line. It is built, or logged with `/slyno:quick-issue`, on the user's word.

Merge only where the project's `CLAUDE.md` has the orchestrator merge — a stack from the bottom up. Otherwise never. **A merge can wait on the user's approval, and the whole run waits with it.** So each `gh pr merge` is a command of its own, never chained to another and never inside a script, and it is issued only once every agent that can start has been launched.

**A PR that shares a file with one merged since it branched** takes the default branch in and is checked again before it merges.

**A conflict resolved by hand makes a version nobody has checked.** The branch's builder resolves it line by line, never by taking one side for the whole merge (`-X ours`, `-X theirs`). When it touched code, a verifier then checks what both sides changed there, on the merged commit, before the PR merges.

---

## Phase 5 — The report

**PRs that pass alone can break together.** When the run has more than one PR, before the report a verifier merges every one still open onto the latest default branch, in merge order, in a throwaway worktree that is never pushed, and runs the project's build and tests there. When all have merged, it checks the default branch itself. A failure goes back to the builder whose change caused it. The report gives the result and the order it holds for.

**The run's lessons go to the project.** When the run file's lessons differ from `docs/build-lessons.md`, open one PR off the default branch that changes only that file, and name it in the report. Make it in a worktree of its own.

One message, when every lane is empty:

- **Merge order** — the PR list.
- **Wording waiting on a yes** — each draft PR.
- **Stopped** — each build, where it stopped, and the builds held behind it.
- **Findings** that survived the gate, as in work-issue's report.
- **Lessons that contradict the project's `CLAUDE.md`** — each with the line it contradicts.
- **Left of the goal** — each thing left out or still open, with its fix.
- **Decisions made in the run** — each one in the user's words, with the build it changed.

A section with nothing in it is omitted.

**The run's memory is the issues.** Offer once, in the report, to write the decisions and what is left to the issues they belong to, and to log what has no issue with `/slyno:quick-issue`. Nothing is written before the yes.

**Every merge gets the same cleanup, before anything else.** Watch each open PR of the run in the background, the lessons PR included; never wait to be told. When one has merged, in this order:

1. Update the PR stacked on it, by the steps below.
2. Remove its worktree: `git worktree remove <path>`, never with `--force`. A refusal means it holds uncommitted work: leave the worktree and its branches, and tell the user. A build made in the main checkout has no worktree: once no build is left in that lane, switch the checkout to the default branch.
3. Run `git pull --ff-only` in the main checkout, only when it is on the default branch with no uncommitted change to a tracked file.
4. Delete its local branches: `git branch -D <branch>`, only when `git rev-parse <branch>` matches the PR's `headRefOid`, then `git branch -d worktree-<the worktree's folder name>`, the branch the harness made the worktree on. A branch that does not match can hold commits the PR never had: leave it, and tell the user.

**A stacked PR merges only once it targets the default branch.** Until these steps are pushed, GitHub can show conflicts on the stacked PR. Say so when reporting the PR under it, and that they need no fixing by hand. Once the PR under it has merged:

1. Point the next one at the default branch, unless GitHub already has: `gh pr edit <n> --base <default branch>`.
2. Bring the default branch into it, never by rebase. A squash merge puts the parent's changes on the default branch as a new commit, so a plain merge conflicts with the same changes already in the stack. Take the parent PR's merge commit, `<squash>` (`gh pr view <parent> --json mergeCommit`), and in the build's worktree run, in this order:
   - `git fetch origin <default branch> pull/<parent>/head`, then `git merge <parent's head commit>` (`gh pr view <parent> --json headRefOid`) — the parent as it merged.
   - `git merge <squash>^` — the default branch just before the parent merged.
   - `git merge -s ours <squash>` — records the squash; its changes are already here.
   - `git merge origin/<default branch>` — whatever merged after it.

   `-s ours` is for the squash commit alone: on any other commit it discards work. A conflict in the other three is a real one, resolved and checked as in Phase 4.
3. Push, then read its checks (`gh pr checks <n>`); a red one goes back to its builder, as in Phase 4, before it is said to be ready to merge, and once checks have run, "no CI ran" comes out of the PR body.

Then the questions still queued, **one per message**, recommendation first, starting in the report's own message. An answer to a stopped build resumes its builder under the same rules, then the builds held behind it.

**A finished run ends with a clear.** Once every PR is merged or closed, no question is open and what the user wants kept is in its issue, the last message ends with: "This run is done. For the next round, `/clear`, then `/slyno:build <your notes>`." It never asks for more notes in this session. While a PR is open, the session stays, because its builder is still reachable for changes.
