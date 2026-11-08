---
name: tree
description: Keep a durable decision tree while planning a deliverable — code, an artifact, a document. It states a small goal, holds the items that reach it, and walks each item's open decisions one question at a time with a recommended answer, folding every answer into the item's contract in a file that survives /clear. A finished walk lands on GitHub — one issue per item, each carrying its part of the tree — or, on the user's ask, as one shared artifact page, and the local file is deleted. Use when a planning or design conversation runs past a couple of exchanges, when open questions are stacking up faster than they can be answered, when the user asks to resume, pause, land or park a branch, or when they mention a tree. Use as `/slyno:tree`, `/slyno:tree <number>` to resume from an issue, or `/slyno:tree <artifact-url>` to resume from an artifact.
---

# Tree

The user reads on a phone and answers in a word or two, so one question goes out per turn. The tree is where the rest wait, so a capped question is never dropped or smuggled back unnumbered.

**The tree is a planning document: a small goal, the items that reach it, and the decisions each item still needs.** It is not the build loop — `/slyno:start-coding <n>` is. Every walk ends by landing its items on GitHub, one issue per item (*Landing*), or on the user's ask as one artifact page (*Landing on an artifact*), and the local file is deleted. *"It needs to end in an Epic/Issue/Artifact and that's pretty much it."*

**A tree shrinks as it is answered.** An answer becomes one line in its item's contract and the question node is deleted. What the file holds is open questions, contracts, and little else — a tree that grows while being answered is being written wrong. When a file holds more than that (dead nodes, decisions restated twice), fix it at the next write and say so in one line.

## Goal and items

**A tree needs a goal, and each item an aim. The item is as important as the goal** — it is the work, and what its issue, PR and branch represent.

- **The goal is one sentence on a `Goal:` line under the title — the smallest goal that ships something usable: one outcome, in one place.** Suggest it tight; a suggested goal that grows into a project is the failure this rule exists for.
  - **An "and" in the goal is a split.** Each extra outcome is parked as its own idea (*Off-goal work*), named by title in the same message so the user sees what was cut.
  - **No size cap** — a focused goal stops growing on its own. *"It's not a number limit, it's a context/feature limit."* New infrastructure is fine — it can be part of a goal, or the goal itself.
  - Draft it from the conversation and show it, so the user rewords it rather than being asked. **A goal is never widened afterwards** — widening it is a new tree.
- **Each item carries an `Aim:` line — one sentence naming the work, drafted like the goal: small, one outcome, no "and".** The aim is the title of its issue and its PR, and its slug is the branch. A different concern, view or area is its own item.
- **One item is one issue is one PR**, so the PR's `Closes #N` closes it on merge. *"keep one issue is one PR so we can say 'closes ###' and have the auto close issues on merge."* A seam — UI then API — is two items, never a PR split.
- **Item states:** `walking` (an open question under it) → `ready` (none). There is no tree-wide status.
- `Needs <id>.` in the item, `(needs <id>)` on its index line — landed as GitHub's blocked-by.
- **Never write `Open`** — it reads as *unanswered* for a question and *unbuilt* for an item. Index states are `Item`, `Question`, `Tentative`, `Parked`.

## The file

`<repo>/.claude/trees/<slug>.md` — in the `~/.claude` config repo, `~/.claude/trees/`. Ignored globally by `**/.claude/trees/` in `~/.config/git/ignore`, so no per-repo `.gitignore` edit. Repo-scoped: a finding for another repo goes to that repo's tree.

- **The `tree-backup` hook snapshots each tree into `trees/backups/` before every write** — the last 5 versions, skipping unchanged writes and refusing a file over 5MB, so a corrupt write never evicts the good ones. A side effect, never a gate.
- **Edit with Edit or Write, never a script that computes offsets.** Edit fails loudly on a missing or non-unique anchor; a computed slice fails silently — one blew a 75KB tree to 150MB. Several edits are several Edit calls.
- **One writer** — the session holding the tree, never a subagent.
- **Written after every answer; read only on invoke, resume, `pause` and landing.** Working state rides in context; the file is the flush target.
- **Markdown with unordered lists**, never HTML — an `<ol>` renumbers when a node is deleted.
- Written for a cold-resuming session. The user sees the chat, and the file only as the checklist on request.
- **An older-shape tree** (a `Decided` section, `Open` headings, a `Ledger`, `building` items) **is converted on its next resume**: each decided node folds into its item's contract, dead ones are deleted.

## Idea files

**A new idea is an `idea` issue, captured with `/slyno:quick-idea` — never a file.** Older ideas may still sit as committed files at `<repo>/docs/ideas/<slug>.md`; they are listed on invoke like idea issues, and a tree that adopts one deletes the file at landing — the delete rides the next PR in the repo.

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
- q8 Parked — reordering from the admin console → /slyno:quick-idea
```

**Ids are names, not positions** — never renumbered, never reused. `i` for items, `q` for everything else, one counter. Every asked question leads with its id, so the user can answer any open id in any order — *"q6 owner only"*.

**The checklist is printed only on request** — the index as `- [ ]` / `- [x]` / `- [-]`, nested the same. Otherwise a turn that adds, removes or moves a node says so in one line, by id and title. This overrides the global skip-the-task-list rule, for this skill only.

### An item's contract

The item body is the build's contract — everything its issue, and `/slyno:start-coding <n>` after it, needs, in one place.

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

- It doesn't hold the walk open. It rides into its item's issue, marked Tentative, and is approved at build.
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

1. **Look.**
   - **`/slyno:tree <n>`** → read the issue and its comments (`gh issue view <n> --json number,title,body,labels,state,comments`). An `idea` issue starts a new tree whose `Goal:` is drafted from it, closed at landing like a picked idea. Otherwise, rebuild that item's tree from its `<!-- tree -->` comment — goal, contract lines with their quotes, open questions with their findings, parked nodes. That tree's landing updates issue `<n>` in place rather than creating one (*Landing*).
   - **`/slyno:tree <artifact-url>`** → read the page with `Artifact` `action: "read"` and rebuild the tree from its tree section. A further round republishes the same URL (*Landing on an artifact*).
   - **Otherwise, trees in this repo.** One → "Resume `<title>`, or new?" Several → list them and ask which, recommending landing for any with nothing open and a merge for any whose goal overlaps another. None → start one, no ceremony.
   - **Starting a new tree** → list open ideas by title — `gh issue list --label idea --state open --json number,title` and `docs/ideas/*.md`. Picking one starts a tree whose `Goal:` is drafted from it.
2. **Diff the watermark** before answering anything (*The watermark*).
   - **A cold resume re-tests the goal** for an "and", and checks whether the items have grown past it. Either → recommend a split before walking. *"Cold resumes is the perfect spot to see if the tree has grown beyond the goal or the goal is malformed."*
3. **Adopt the conversation** — what this session settled becomes contract lines, what is hanging becomes `Questions`.
4. **Rebuild the index, print the goal, and name what is open** — titles, not a count. An item with no `Aim:` gets one drafted and shown before its walk resumes.
5. **Resume by state.** Every item `ready` → land (*Landing*). Otherwise walk.

## The walk

One question per turn, led by its id, with numbered options (*A question node*), so one number moves it. Walking items only.

**Each item's walk opens with `/slyno:conventions` over the surface its aim names — before the first question, and the only conventions run the item gets.** *"If we don't load the conventions at the start, we miss questions... a bad question can lead us off worse than no question."* Precedent shapes the questions rather than checking them afterwards. A layer the walk reaches that the opening read didn't cover has its siblings read before it is asked about (*Precedent*). To the user it is *"reading what the repo already does for this"*.

- **Every question is tested against its item's aim before it is asked — not against its depth.** Any number of on-aim questions, nested however deep, is fine; an item can need a dozen to be built properly. **Off-aim → recommend parking it (*Off-goal work*), or no change**, and ask that instead.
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

## Off-goal work

**Off-goal work is never a new local tree.** It is parked with a disposition — `/slyno:quick-issue` for a finding, `/slyno:quick-idea` for an idea — and filed at landing, in the same pass. The disposition asked in the walk is the yes; nothing is filed mid-walk.

## Landing

**The whole tree lands at once, when every item is walked.** *"often times more walking changes previous answers so we should shoot for a finished walk then creates all the github items."* Reached when the walk empties, or earlier on the user's ask.

**Issues are the default target; an artifact only when the user asks for one** (*Landing on an artifact*). *"Issue is the default. The user should ask for anything else."* The tree never recommends an artifact from its own shape.

1. **Confirm what is open** — re-read the file from disk, index against body.
2. **Check each build list is complete.** A public name the build would have to coin that isn't on the list is a question, and the walk isn't done.
3. **Mark each emptied item `ready`.** An open question may ride a landing only on the user's ask: it travels marked **open** with its findings, and its issue is labelled `planning`.
4. **Show one list and wait for "go"** — the target, then each issue's title, then each parked filing; no labels, no links. "go" posts all of it. *"Landing should be pretty automatic after the walk."*
5. **Post, in `Needs` order**, so a blocker's number exists before the issue it blocks:
   - **Label** each issue exactly one of `blocked` (it has a `Needs`), `planning` (an open question rides it), or `ready`. Create a label before its first use, idempotent:
     ```bash
     gh label create ready --color 0E8A16 --description "Work-ready — /slyno:start-coding can pick this up" 2>/dev/null || true
     gh label create planning --color BFD4F2 --description "Flagged for a future planning session" 2>/dev/null || true
     gh label create blocked --color D93F0B --description "Waiting on another issue or an external decision" 2>/dev/null || true
     ```
   - **Create** each issue from its body (*The issue body*), written to the scratchpad as `tree-issue-body_<slug>_<id>.md`:
     ```bash
     gh issue create --title "<aim>" --body-file <scratchpad path> --label "<ready|planning|blocked>"
     ```
     A tree rebuilt from issue `<n>` updates it instead — `gh issue edit <n> --title "<aim>" --body-file <path>`, swapping its label. Before retrying a failed create, check for an orphan — `gh issue list --search "<exact title> in:title" --json number,title` — and skip the create if it exists.
   - **Blocked-by** — each `Needs` becomes `gh issue edit <n> --add-blocked-by <m>`.
   - **Parked filings** — run `/slyno:quick-issue` or `/slyno:quick-idea` for each parked node, as dispositioned.
   - **Tree comment** on every issue (*The tree comment*), once every issue exists.
   - **An adopted idea issue** is closed: `gh issue close <n> --reason completed --comment "<links to the landed issues>"`. An adopted idea file is deleted (*Idea files*).
   - **A tree rebuilt from an artifact** has its page marked landed (*Landing on an artifact*).
6. **Delete the local file and its snapshots once every post succeeds** — `rm -f trees/<slug>.md trees/backups/<slug>.*.md`. A failed post keeps them — say which.
7. **Reply with one coverage line per id** — `i4 → #12 (blocked)`, `q8 → #14` — and that each issue builds with `/slyno:start-coding <n>`.

### The issue body

No reference to other skills. Open Questions only while one rides the issue. *"The DoD works way better than AC's do."*

```
Blocked by #<m>          ← only with a Needs

## Goal
<the item's aim>

Why: <one line — what breaks or is missing without it>

## Approach
<a short paragraph: the mechanism, where it lives, the alternative refused. A Tentative string is quoted here, marked **Tentative**.>

## Files
- `<path>` — <what changes here>

## Definition of Done
- <a condition checkable from the branch alone, naming what proves it>

## Open Questions
- **q9** <title> — **open**
```

### The tree comment

One per issue, holding that item's part of the tree only.

```
<!-- tree -->
**Tree** — the walk behind this issue. The body is the contract; this is the reasoning.

Goal: <one sentence>. *"<the user's words>"*
Siblings: #<n> <aim> · #<m> <aim>

- **i4** <aim>
  - <a contract line with its id and quote>
  - **q9** <title> — **open**
    - <its Where it is: file pointers and what the reads found>
- **q8** Parked — <title> → <link to its filing>

Rules:
- <each tree-level rule>

Traps:
- <each tree-level trap>
```

Render it to the scratchpad as `tree-comment_<slug>_<id>.md`. A new issue gets `gh issue comment <n> --body-file <path>`. An issue the tree was rebuilt from has its comment updated in place, found by its marker:
```bash
gh api 'repos/{owner}/{repo}/issues/<n>/comments' --jq '[.[] | select(.body | startswith("<!-- tree -->"))][0].id'
gh api -X PATCH 'repos/{owner}/{repo}/issues/comments/<id>' -F body=@<path>
```

## Landing on an artifact

For larger planning or a visual idea that needs review before issues exist. *"This is used for product owners and larger ideas. Most ideas may turn into artifacts before issues can be created."* Steps 1–3 of *Landing* run first; open questions may ride on the user's ask, as they do on an issue.

1. **Pick the page type** — `Artifact` `action: "quickstart"`, `intent: "other"`, and use what it names. Without the `Artifact` tool, say so and offer issues instead.
2. **Design the page for this walk, like an issue body — no template.** The full tree goes in its own section at the bottom. *"The artifact is like an issue body… for an artifact, the tree goes in a section at the bottom."*
   - Its first line is the `<!-- tree -->` marker, then the goal with the user's words.
   - Every node nested exactly as the index, each contract line with its id and quote, each parked node with its disposition — never regrouped into a layout. *"It tried to group questions into a nice layout."*
   - An open question is marked **open**, with its *Where it is* findings beneath it.
   - Then the tree's `Rules` and `Traps`.
3. **Show the target and the page's title, and wait for "go".** A tree rebuilt from an artifact republishes that URL; otherwise publish a new one.
4. **Delete the local file and its snapshots only once the publish succeeds**, as *Landing* step 6. A failed publish keeps them — say so.
5. **Reply with the URL**, and that `/slyno:tree <artifact-url>` resumes it. *"This is what allows an artifact to be picked up and resumed in case we need multiple rounds."*

**When a tree rebuilt from an artifact later lands as issues**, republish the page with one line under its title — *Landed in `<issue urls>`* — so it no longer reads as the live plan. Build the republish from `Artifact` `action: "read"` on the URL, editing the file the result names.

## Run by a caller

**`/slyno:create-issue` and `/slyno:create-epic` run this skill as their interview.** The caller supplies the rubric and owns when the walk is done; the walk is this skill's.

- **Before the caller posts, check both directions.** Every contract line landed in the draft; every draft line traces to a contract line. A decision born in drafting enters the tree first, asked unless *Precedent* settles it. A gap is reported; a clean check is silent.
- Every issue or epic they write carries the tree comment (*The tree comment*), rewritten at each body sync.
- The local file is the working copy — kept after a `planning` or `blocked` write, deleted once the caller certifies it (`ready`, or an epic's lock).
- **`/slyno:create-issue <n>`, `/slyno:create-epic <n>` and `/slyno:start-coding <n>` rebuild the tree from the comment.** With none, the body's decisions are adopted as contract lines `(from #<n> body)` and tested against the code.

## Verbs

`pause` preps for a cold resume · `skip` parks a branch · `new` starts a fresh tree.

## `pause` — prep for a cold resume

At any moment mid-walk. Item states are left as they are.

1. **Flush** — every decision this session reached is a contract line, every open thread a `Questions` node, every dead node deleted.
2. **Rewrite the resume header from scratch, rebuild the index, stamp the watermark**, and re-check that every symbol the tree cites still exists under that name.
3. **Re-read the file from disk, cold, and fix what it finds** — index and body agree, no line contradicts another, the header names every next step. "Ready for a cold resume" is said only after this read.
4. **Summarize in one or two sentences** — what this session settled, high level; anything open or parked is named, not counted.
5. **Suggest `/clear`, then `/slyno:tree`.**

### The resume header

Directly under the goal. The only thing a cold session must read before acting: where the deliverable is, what the next step is, what it is blocked on. Rewritten, never appended to.

### The watermark

**The tree records the version of the deliverable it was last verified against** — the default-branch commit for code, a published version or last-updated time otherwise — **and a resume diffs against it before answering anything.** A moved watermark means reading what landed in between and re-locating every symbol the tree cites before trusting one; drift renames things, and a stale citation is worse than none. An empty gap is one line.
