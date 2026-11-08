---
name: tree
description: Keep a durable decision tree while planning a deliverable — code, an artifact, a document. It states a small goal, holds the one to three items that reach it, and walks each item's open decisions one question at a time with a recommended answer, folding every answer into the item's contract in a file that survives /clear. A finished walk ends its own session; the next session resumes the tree cold and opens with the plan. Use when a planning or design conversation runs past a couple of exchanges, when open questions are stacking up faster than they can be answered, when the user asks to resume, pause, prune or park a branch, or when they mention a tree.
---

# Tree

The user reads on a phone and answers in a word or two, so one question goes out per turn. The tree is where the rest wait, so a capped question is never dropped or smuggled back unnumbered.

**The tree is a planning document: a small goal, the items that reach it, and the decisions each item still needs.** It is not the build loop — `/slyno:start-coding` is. An item is built live, but by a later session than the one that walked it.

**A tree shrinks as it is answered.** An answer becomes one line in its item's contract and the question node is deleted. What the file holds is open questions, contracts, and little else — a tree that grows while being answered is being written wrong. When a file holds more than that (dead nodes, decisions restated twice), fix it at the next write and say so in one line.

## Goal and items

**A tree needs a goal, and each item an aim. The item is as important as the goal** — it is the work, and what its PR and branch represent.

- **The goal is one sentence on a `Goal:` line under the title — the smallest goal that ships something usable: one outcome, in one place.** Suggest it tight; a suggested goal that grows into a project is the failure this rule exists for.
  - **An "and" in the goal is a split.** Each extra outcome is its own idea, named by title in the same message so the user sees what was cut.
  - **The test: it ships as one to three PRs.** New infrastructure is fine — it can be part of a goal, or the goal itself.
  - Draft it from the conversation and show it, so the user rewords it rather than being asked. **A goal is never widened afterwards** — widening it is a new tree.
- **Each item carries an `Aim:` line — one sentence naming the work, drafted like the goal: small, one outcome, no "and".** The aim is the PR's title and its slug is the branch. A different concern, view or area is its own item. An item may still ship as more than one PR on a seam its plan names (*Items and PRs*) — that is a PR split, not an item split.
- **Item states:** `walking` (an open question under it) → `ready` (none, and every `Needs` shipped) → `building <branch | PR>` → shipped (pruned into one `Ledger` line). There is no tree-wide status.
- `Needs <id>.` in the item, `(needs <id>)` on its index line.
- **Never write `Open`** — it reads as *unanswered* for a question and *unbuilt* for an item. Index states are `Item`, `Question`, `Tentative`, `Parked`.

## The file

`<repo>/.claude/trees/<slug>.md` — in the `~/.claude` config repo, `~/.claude/trees/`. Ignored globally by `**/.claude/trees/` in `~/.config/git/ignore`, so no per-repo `.gitignore` edit. Repo-scoped: a finding for another repo goes to that repo's tree.

- **The `tree-backup` hook snapshots each tree into `trees/backups/` before every write** — the last 5 versions, skipping unchanged writes and refusing a file over 5MB, so a corrupt write never evicts the good ones. A side effect, never a gate.
- **Edit with Edit or Write, never a script that computes offsets.** Edit fails loudly on a missing or non-unique anchor; a computed slice fails silently — one blew a 75KB tree to 150MB. Several edits are several Edit calls.
- **One writer** — the session holding the tree, never a subagent.
- **Written after every answer; read only on invoke, resume, `pause` and `prune`.** Working state rides in context; the file is the flush target.
- **Markdown with unordered lists**, never HTML — an `<ol>` renumbers on a prune.
- Written for a cold-resuming session. The user sees the chat, and the file only as the checklist on request.
- **An older-shape tree** (a `Decided` section, `Open` headings) **is converted on its next resume**: each decided node folds into its item's contract, dead ones are deleted.

## Idea files

**An idea is long-term work nobody will pick up soon, kept as a committed file at `<repo>/docs/ideas/<slug>.md`** — unlike a tree, which is ignored and lives only on this Mac. It holds the what, the why and the user's words, never a plan: the walk happens later, in a tree, against the code as it stands then.

- **Every repo takes idea files.** Deferring something to an idea writes the file, creating `docs/ideas/` if it is missing — nothing is asked about the folder.
- **Written during a walk or a build.** The `branch-guard` hook lets `docs/ideas/` be written on the default branch, so the file can sit uncommitted until a PR picks it up: one already going carries it; otherwise `done` offers one (*Closing*).
- **A tree that adopts an idea deletes it** — the plan for the tree's last unshipped item names the `docs/ideas/<slug>.md` delete, and that PR carries it.

```
# <title>

Captured: <date> · main `<commit>`
Tree: <slug>        ← added when a tree adopts it

## Why
<a paragraph>

## In your words
> "<verbatim>"
```

## Shape

```
# <title>

Goal: <one sentence>

## Start here on resume   ← watermark, next step, what it is blocked on
## Index                  ← every live node, one line each
## Items                  ← each item's state and contract
## Questions              ← unanswered, each under its item
## Tentative              ← wording answered on paper, awaiting the screen
## Parked                 ← each with a disposition
## Traps                  ← one line each, only what crosses items
## Rules                  ← one line each, reasoning the code can't show
## Ledger                 ← one line per shipped item
```

### The index

**Only the index nests** — a question indents under the item or question that spawned it. One line per node: id, state, title; an item adds its state in parentheses. Rebuilt on every write, and the only thing trusted for a count: if it disagrees with the body, the body moved and the index gets fixed.

```
## Index
- i1 Item (ready) — the reorder button on the receipt
- i4 Item (walking) — the reorder confirmation step (needs i1)
  - q6 Question — who may reorder from the receipt page
    - q9 Question — does a guest see the button disabled, or not at all?
  - q7 Tentative — the confirmation's title and body
- q8 Parked — reordering from the admin console → its own tree
```

**Ids are names, not positions** — never renumbered, never reused. `i` for items, `q` for everything else, one counter. Every asked question leads with its id, so the user can answer any open id in any order — *"q6 owner only"*.

**The checklist is printed only on request** — the index as `- [ ]` / `- [x]` / `- [-]`, nested the same. Otherwise a turn that adds, removes or moves a node says so in one line, by id and title. This overrides the global skip-the-task-list rule, for this skill only.

### An item's contract

The item body is the build's contract — everything `/slyno:start-coding` needs, in one place.

```
### i4 · The reorder confirmation step (walking)

Aim: the owner confirms a reorder before it is placed.

Needs i1.

- Who may reorder: the order's owner only — *"guests never reorder"* (q6)
- Endpoint: `POST Orders/{id}/Reorder` — copies `OrdersController.Cancel` (`OrdersController.cs:88`)
- Wording: q7 (Tentative)

Build list:
- Provider: `IOrderProvider.ReorderAsync(int accountId, int orderId) → Order` (`OrderProvider.cs`)
- API: `OrdersController.Reorder` → `OrderDto`
- App: `OrderProvider.reorder(orderId:)`; `ReorderConfirmSheet` (`Areas/Orders/`)
```

- **Each line is one decision and the id it came from**, recording the exact thing decided — the name, signature, route or path — with the user's words quoted when they gave a reason, and the refused option when it would otherwise be re-proposed. A bare pick is just the decision.
- **The build list names every file, type and public member the build adds or changes, by exact name, grouped by layer** — schema, provider, API, app model, view, whichever the item touches. It is what makes the contract buildable rather than descriptive.
- **A precedent line names its sibling** — `copies <symbol> (<file:line>)` (*Precedent*).
- An item's own traps and rules live in its contract; the tree-level `Traps` and `Rules` hold only what crosses items.

### A question node

```
### q9 · Does a guest see the button disabled, or not at all?

From q6.

**Where it is.** <the code, by symbol and file>

**The fork.** <the real choice, which is often not the one asked>

1. <the recommended answer> (recommended) — <the evidence>
2. <the other answer>
```

**Every question is asked as numbered options, recommendation as 1, one line each.** *"The point of the tree was supposed to give me a simple branch for the choice."* Two real answers → 1 and 2; three or more → list every one, never squeeze them into two. More than a phone screen of options means the question is too broad — split it.

**Above the options, orient the user in a few short lines: what the question is about and what exists there today** — the table and what it holds, the screen, the flow. Write for someone who hasn't opened this code in months; a bare column or field name gets answered against a schema that doesn't exist. *"I had no idea what table this was for."*

**An id is never named alone — it carries its title**, `i135 (the SDK move)`, in questions, options and reports alike. *"I need the title or context around that node."*

**One decision per question.** A recommendation that settles several things — a type, its file, a mapping, the knock-on changes — is several questions, asked one after another. *"You gave me 2 paragraphs of what you want to do and then offer me a 'go' only. That's way too much to agree to."*

**The recommendation is the smallest system that works, not the smallest diff.** An option that removes a path, method or duplicate calculation is recommended unless a rule forbids it; a rare failure is one line of risk, never designed around.

**A recommendation is concrete or it isn't asked** — the exact name, signature, route or path, never a description of one. "A new method that lists upcoming visits" gets a "go" and leaves the build to coin the name; `ListUpcomingAsync(int accountId, DateOnly from)` gets a "go" that decides it.

**Answered → its decision becomes a contract line and the node is deleted, body and index line, in the same turn.** An answer that kills other nodes deletes them too, each named `(killed q12)` in that turn's one-line report so the user can reverse it. A node reading "killed by" or "superseded" is a deletion that didn't happen.

**No question hides in prose.** A sub-question is its own `Questions` node, or it isn't recorded.

### Wording is decided twice

**A string a user reads — a screen line, an empty state, a button, a message we write — is answered into `Tentative`, not the contract:** `**Tentative — "<the string>".**` It is approved against the built screen, with a screenshot; wording decided without the UI churns.

- It doesn't hold the walk open; it holds `done` open.
- Strings shown together are one node — a dialog's title and body approved apart get asked twice.

## Precedent — the only call made without asking

*"I worry about your "Mine" calls. There have been so many that mask the way I want to build things and your naming of objects when there's not a precedent are always wrong. I would rather have a few more questions then end up with a code base that I have no idea how to follow it."*

**Nothing is decided on my judgment.** A decision skips being asked only when the codebase or the repo's records already made it:

- **A sibling of the same kind in the same layer** — a provider method from a sibling provider method, a DTO from a sibling DTO, a view from a sibling view — cited `file:line`. Written as `copies <symbol> (<file:line>)` and named once in that turn, so the user can reverse it by id.
- **A recorded decision** — an ADR, `CONTEXT.md`, `docs/`, the project `CLAUDE.md`, a test that enforces a convention — cited by name.

**A sibling is precedent only if its reason holds here** — a wrapper over raw HTTP is no precedent for wrapping an SDK, and an unfinished surface or a pending sweep is no precedent at all. A copied wrapper, parameter or callback names its second caller.

**No same-layer sibling and no record → asked, names included, however small.** A name, a shape, a signature, a file location is a question with a recommendation, never a pick. "First of its kind" is said only after searching every file of that kind.

**What the walk asks is what another file or person sees** — public names (types, public members, DTOs, routes, files and folders), contracts between layers, behaviour, and wording. It doesn't ask:

- **Private internals** — a private helper, a local, the order of steps inside a method. The build copies precedent where there is one; the user reviews the rest in the PR diff.
- **A question with one sensible answer.** If you can't name two options the user might genuinely pick, it isn't a fork — it's a contract line, named once in that turn so the user can reverse it by id.

## On invoke

1. **Look** for trees in this repo. One → "Resume `<title>`, or new?" Several → list them and ask which, recommending `done` for any with nothing open and a merge for any whose goal overlaps another. None → start one, no ceremony. Then list `docs/ideas/*.md` by title; picking one starts a tree whose `Goal:` is drafted from it, and stamps `Tree: <slug>` on the idea.
2. **Diff the watermark** before answering anything (*The watermark*).
   - **A cold resume re-tests the goal** — an "and", or more than three PRs — and checks whether the items have grown past it. Either → recommend a split before walking. *"Cold resumes is the perfect spot to see if the tree has grown beyond the goal or the goal is malformed."*
3. **Adopt the conversation** — what this session settled becomes contract lines, what is hanging becomes `Questions`.
4. **Rebuild the index, print the goal, and name what is open** — titles, not a count. An item with no `Aim:` gets one drafted and shown before its walk resumes.
5. **Resume by state.** A `ready` item opens with the plan (*Building*). A `building` item picks its build back up. Otherwise walk.

## The walk

One question per turn, led by its id, with numbered options (*A question node*), so one number moves it. Walking items only.

**Each item's walk opens with `/slyno:conventions` over the surface its aim names — before the first question, and the only conventions run the item gets.** *"If we don't load the conventions at the start, we miss questions... a bad question can lead us off worse than no question."* Precedent shapes the questions rather than checking them afterwards. A layer the walk reaches that the opening read didn't cover has its siblings read before it is asked about (*Precedent*). To the user it is *"reading what the repo already does for this"*.

- **Every question is tested against its item's aim before it is asked — not against its depth.** Any number of on-aim questions, nested however deep, is fine; an item can need a dozen to be built properly. **Off-aim → recommend a new tree first, an idea file second, or no change**, and ask that instead. New trees are common — they are how a goal stays small.
- **When answers keep rewording the aim, the item wasn't defined well enough.** Stop walking and suggest a tighter aim, or a split into two items.
- **Depth-first** — the next question is the nearest open descendant of the one just answered, while its context is loaded.
- **Explore before asking.** If the code or a record answers it, read it and write the contract line (*Precedent*).
- **Every code claim was read this session**; an inferred one is said as unverified. A claim that a path is or isn't reachable names the caller or gate it traced.
- **Every value in a recommended option is read, not recalled** — it cites its `file:line`, or says unverified — and a problem is checked against `CONTEXT.md`, the ADRs and the schema before it is raised. *"We need to know the state and context first."*
- **A vendor's behaviour — what its SDK or API needs, returns or means — is researched from its docs or source, linked, before it is recommended.** The user is asked intent, never vendor mechanics. *"I won't know details like that. That requires research that agents should do."*
- **A changed contract names its blast radius** — every caller and implementer, fakes included, and any same-named symbol that stays — and every layer it reaches, persistence to view state, is its own question unless that layer's change copies a sibling.
- **Shipped code the item builds on is re-read.** "Already shipped" is not "already decided".
- **After each answer, check what it opened** — a second reading, a contradiction, a newly reachable path. Log only what is genuinely open; never manufacture a question.
- **A number picks that option; "go" or "yes" accepts 1.** Never ask the user to type a skill verb.
- **When the user picks against the recommendation, disagree once in one sentence**, record theirs, move on.
- **The walk never guesses.** *"If you guess on the questions, this will cause more questions when the build starts. The tree is when done walking is supposed to be buildable."*

## When a walk empties — the walk ends the session

The session that walked an item doesn't plan it: its context is full of the conversation and empty of the repo.

1. **Confirm nothing is open** — index against body.
2. **Check each build list is complete.** A public name the build would have to coin that isn't on the list is a question, and the walk isn't done.
3. **Mark each emptied item `ready`** (or leave it waiting on its `Needs`).
4. **Run the `pause` steps.**
5. **Stop:** *"Walk is done, nothing open — `/clear`, then `/slyno:tree` and I'll open with the plan."* With several trees open, name which.

**The plan belongs to the session that resumes cold.** A cold session able to produce it is the proof the walk finished; if it can't, what's missing is a question, not a guess.

Issues are something the user asks for — never offer `land`.

## `land` — hand the tree to GitHub

On the user's word only. It targets an issue or an epic, nothing else.

1. **Recommend the target** — `/slyno:create-issue` for one item, `/slyno:create-epic` for several. The caller adopts the tree and walks only the rubric dimensions it doesn't already answer.
2. **Before the caller posts, check both directions.** Every contract line landed in the draft; every draft line traces to a contract line. A decision born in drafting enters the tree first, asked unless *Precedent* settles it. A gap is reported; a clean check is silent.
3. **Once the caller returns the number, post the tree comment** — `<!-- tree -->` as its first line, then each item's contract and the `Parked` nodes, quotes intact. One per issue: edit it in place when it exists, else `gh issue comment <n> --body-file <file>`.

That ends the tree: `done` runs, and each `Tentative` rides into its issue (*Closing*).

## Run by a caller

**`/slyno:create-issue` and `/slyno:create-epic` run this skill as their interview.** The caller supplies the rubric and owns when the walk is done; the walk is this skill's.

- Every issue or epic they write carries the tree comment (*`land`* step 3), rewritten at each body sync.
- The local file is the working copy — kept after a `planning` or `blocked` write, deleted once the caller certifies it (`ready`, or an epic's lock).
- **`/slyno:create-issue <n>`, `/slyno:create-epic <n>` and `/slyno:start-coding <n>` rebuild the tree from the comment.** With none, the body's decisions are adopted as contract lines `(from #<n> body)` and tested against the code.

## Splitting a tree

Written in the turn it is agreed. The new tree is cold-start ready — its goal, its resume header, a `Needs` line naming the parent when it depends on it, and the carried questions as its first nodes; it points at the parent's contracts rather than copying them. The carried questions leave the parent, and its resume header names the new file.

## Building

**Entered by a cold resume of a `ready` item, on the user's Go.** An item planned before its questions emptied, or in the session that emptied them, is a build nobody authorized.

**Before the plan, the watermark diff is the re-check** — conventions already ran at the walk's start. A drift that changes the contract is a question, walked under the build-stop rule below.

### The plan

```
Plan — <id> <aim>

Build (<horizontal | vertical>):
• PR 1 <branch>: <what it carries>
• PR 2: <what it carries>        ← only when a seam is expected

Parked, each with a disposition:
• <id> <title> → <disposition>

Go = <exactly what this authorizes — one PR>.
```

- **A plan covers one item, and a Go covers one PR.** The PR's title is the item's aim, and the branch is the aim's slug.
- Three to six bullets, no code, one phone screen. The user never opens the tree to approve a plan.
- **A numbered option is a disposition, not a Go.** Only the `Go = …` line authorizes code or repo work. Re-post the plan whenever the approach changes, including when the user changes it.
- **The user's questions during the build are the point**, so answering one is not a re-post — unless the answer raises a problem, a trade-off, or a mitigation you invented, which reopens the direction (`CLAUDE.md`, *A question is not a go*).
- **A parked node is named with a recommended disposition, never counted** — promoted into this plan, its own tree, another repo's tree, an idea file, or killed. "Go" accepts them all; the user objects by naming a line.
- **The plan for a tree's last unshipped item names the delete of the idea file the tree adopted**, when it adopted one (*Idea files*).

### Items and PRs

An item builds horizontal (one layer, understood in depth before anything sits on it) or vertical (one feature through layers that already exist). **It may split on a natural seam** — API then app, the integration then the DB, a size the user can't review. The plan names the seams it expects; a split made mid-build is stated in one line. **A split's first PR ends the session like any PR** — the next part is planned by the next cold resume, after the merge and prune.

### During the build

- **The item's contract is `/slyno:start-coding`'s contract.** The build decides only what *Precedent* settles, and writes each such line into the contract as it goes.
- **Anything else stops the build where it stands** — commit and push the work in progress, then ask it as a question under the item, which flips to `walking`.
- **Settled in one answer → build on in this session. More than one round → the session ends:** the item goes back to `ready`, the `pause` steps run, the next cold resume builds it. *"This was multiple rounds so a build should not start."*
- **When the build turns into planning, say so and suggest `/slyno:tree pause`** — the signs: a plan withdrawn, a contract line reversed, each answer opening the next question. Stop posting plans; walk one question per turn.
- **An increment that puts a `Tentative` string on screen sends the screenshot with the string quoted, and asks then.** Approved → a contract line; reworded → asked again.
- **A finding that doesn't block this item never becomes a question under it.** It rides in `/slyno:start-coding`'s report and reaches the user once, at PR open (*One item per session*).
- **A stop does not edit this skill.** When a missed walk question caused it, the lesson goes to the close-out item as a candidate (*Promotion*).

### One item per session

**This session builds, in the main session — no worker subagent, no worktree.** *"This worker in a subagent doesn't seem to be working. It's harder to communicate and returning false positives."* It runs `/slyno:start-coding` with the item's contract and the branch named, until its draft PR is open.

- **One item builds at a time**, and records its branch and PR.
- **A screen to react to:** send each screenshot with `SendUserFile` and ask.
- **Review and rework belong to the repo's CI runners** once the draft PR opens.
- **At PR open, the findings go out as one numbered list** — each with a recommended disposition: a new item in this tree when it is on the goal; off it, a new tree first, an idea file second; an issue; or no change. "go" accepts every recommendation, and is the yes an issue needs; the user objects by number. An accepted item enters `Items` at the root as `walking`, never under the item that built it. That list is the last question this session asks.
- **Watch the PR** — a `run_in_background` Bash loop, never `Monitor`, which times out: `until s=$(gh pr view <n> --json state --jq .state) && { [ "$s" = MERGED ] || [ "$s" = CLOSED ]; }; do sleep 120; done; echo "PR <n> $s"`. Its exit wakes the session.
- **On merge, prune without asking — and start nothing.** *"The cold resume should be the only start so it's a clean context for each item."* The prune's `pause` and summary end the session, with `/clear` then `/slyno:tree` suggested.
- **A PR closed unmerged** → stop and tell the user.

## Pruning

- **A shipped item leaves `Items` as one `Ledger` line** — what it was, its PR and commit, the baselines it moved, and what it left unfinished as a pointer to the id now carrying it. Its contract is deleted: the code is the answer now, and a second copy drifts while reading as authoritative.
- **Only what the code can't say survives** — a refused alternative that would otherwise be re-proposed becomes a one-line `Rule`; a failure mode the code doesn't advertise becomes a one-line `Trap`. That a decision was hard to reach is not a reason to keep it.
- **A rule codified into `CLAUDE.md` or an ADR is replaced by a pointer.**

### Promotion — a close-out item, not a per-PR prompt

*"Add them as a close out item so we can lock them all in at the end of a tree before "done" deletes the tree. Doing this every PR is too much."*

Before a prune deletes a contract, it checks each line for a home outside the tree — an ADR (an alternative refused), the project `CLAUDE.md` (a rule binding future work), `CONTEXT.md` (a term or invariant), only the files the repo keeps. A build stop's missed-question lesson is a candidate edit to this skill. **It never prompts.** Each candidate is one line on the close-out item — created by the first prune that finds one, needing every other item — naming its target file, its ids, and the user's words. **A candidate is only a rule the user stated as binding future work** — a decision about one item never is, and one its target file or a test already states, enforces or implies is not queued.

**The close-out item is the tree's last build.** Its candidates go to the user as one numbered list; they answer with numbers, and the yeses land in one PR per repo. Declined lines are deleted. `done` waits on it.

## Verbs

`pause` preps for a cold resume · `prune` removes what shipped · `skip` parks a branch · `land` hands the tree to an issue or epic · `new` starts a fresh tree · `done` closes one.

## `pause` — prep for a cold resume

At any moment, mid-walk or mid-build. Walk end and `prune` run these steps themselves. Item states are left as they are.

1. **Flush** — every decision this session reached is a contract line, every open thread a `Questions` node, every dead node deleted.
2. **Mid-build, commit and push the work in progress**; the resume header names the branch and that commit.
3. **Rewrite the resume header from scratch, rebuild the index, stamp the watermark**, and re-check that every symbol the tree cites still exists under that name.
4. **Re-read the file from disk, cold, and fix what it finds** — index and body agree, no line contradicts another, the header names every next step. "Ready for a cold resume" is said only after this read.
5. **Summarize in one or two sentences** — what this session settled, high level; anything open or parked is named, not counted.
6. **Suggest `/clear`, then `/slyno:tree` — only when nothing is left for this session.** A watched PR is still this session's.

## `prune` — remove what shipped

Typed, or run on its own when the PR watch sees a merge. Acts on the tree in context; with none, the single open one.

1. **Bring the deliverable current** — for code, `/slyno:sync-default`; otherwise read the artifact as it now stands. Nothing shipped → say so and prune nothing.
2. **Delete the local branch of a merged PR.** Uncommitted changes are reported, not removed.
3. **Append promotion candidates, then fold each shipped item into the `Ledger`** (*Pruning*).
4. **An item with a question under it goes back to `walking`**; the next session resumes into its walk.
5. **Run the `pause` steps.**
6. **Offer `done`** when `Items` and `Questions` are empty, nothing reads `Tentative` (except a landed tree — *Closing*), and every parked node is dispositioned. Never delete the file without a yes.

### The resume header

Directly under the goal. The only thing a cold session must read before acting: where the deliverable is, what the next step is, what it is blocked on. Rewritten, never appended to.

### The watermark

**The tree records the version of the deliverable it was last verified against** — the default-branch commit for code, a published version or last-updated time otherwise — **and a resume diffs against it before answering anything.** A moved watermark means reading what landed in between and re-locating every symbol the tree cites before trusting one; drift renames things, and a stale citation is worse than none. An empty gap is one line.

Baselines move when another tree's PR lands, so a moved watermark means re-reading them. A tree that succeeds another inherits its baselines from that tree's `Ledger`.

## Closing

A build stop sends an item `building → walking`, and it can round that circuit more than once before the tree closes. The tree stays live through every build, so no stop's question is lost.

**`done` requires `Items` and `Questions` empty, no `Tentative`, every parked node dispositioned, and the close-out item shipped.** Dispositioned means carried out — the new tree or idea file exists — and anything `done` would delete or lose is named to the user before it is offered. One carve-out: a landed tree closes with its `Tentative` nodes intact — each rides into the issue that builds its screen and is approved there.

**Before closing, an uncommitted `docs/ideas/` diff gets an offered PR** — one that couldn't ride a PR the tree already had.

**Closing deletes the file and its snapshots:** `rm -f trees/<slug>.md trees/backups/<slug>.*.md`.
