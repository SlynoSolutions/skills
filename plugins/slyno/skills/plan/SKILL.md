---
name: plan
description: Keep a durable decision tree while planning a deliverable — code, an artifact, a document. It states a small goal, holds the items that reach it, and walks each item's open decisions one question at a time with a recommended answer, folding every answer into the item's contract in a file that survives /clear. A finished walk lands on GitHub — one issue per item, each carrying its part of the tree — or, on the user's ask, as one shared artifact page, and the local file is deleted. Use when a planning or design conversation runs past a couple of exchanges, when open questions are stacking up faster than they can be answered, when the user asks to resume, pause, land or park a branch, or when they mention a tree. Use as `/slyno:plan`, `/slyno:plan <number>` to resume from an issue, or `/slyno:plan <artifact-url>` to resume from an artifact.
---

# Plan

The user reads on a phone and answers in a word or two, so one question goes out per turn. The tree is where the rest wait, so a capped question is never dropped or smuggled back unnumbered.

**The tree is a planning document: a small goal, the items that reach it, and the decisions each item still needs.** It is not the build loop — `/slyno:work-issue <n>` is. Every walk ends by landing its items on GitHub, one issue per item, or on the user's ask as one artifact page (*Landing*), and the local file is deleted. *"It needs to end in an Epic/Issue/Artifact and that's pretty much it."*

**A tree shrinks as it is answered.** An answer becomes one line in its item's contract and the question node is deleted. What the file holds is open questions, contracts, and little else — a tree that grows while being answered is being written wrong. When a file holds more than that (dead nodes, decisions restated twice), fix it at the next write and say so in one line.

## Goal and items

**A tree needs a goal, and each item an aim. The item is as important as the goal** — it is the work, and what its issue, PR and branch represent.

- **The goal is one sentence on a `Goal:` line under the title — the smallest goal that ships something usable: one outcome, in one place.** Suggest it tight; a suggested goal that grows into a project is the failure this rule exists for.
  - **An "and" in the goal is a split.** Each extra outcome is parked as its own idea (*Off-goal work*), named by title in the same message so the user sees what was cut. It has no item, so it stays at the index's top level and its filing links every landed issue.
  - **No size cap** — a focused goal stops growing on its own. *"It's not a number limit, it's a context/feature limit."* New infrastructure is fine — it can be part of a goal, or the goal itself.
  - Draft it from the conversation and show it, so the user rewords it rather than being asked. **A goal is never widened afterwards** — widening it is a new tree.
- **Each item carries an `Aim:` line — one sentence naming the work, drafted like the goal.** The aim is the title of its issue and its PR, and its slug is the branch. A different concern, view or area is its own item.
- **One item is one issue is one PR**, so the PR's `Closes #N` closes it on merge. *"keep one issue is one PR so we can say 'closes ###' and have the auto close issues on merge."* A seam — UI then API — is two items, never a PR split.
- **Item states:** `walking` (an open question under it) → `ready` (none). There is no tree-wide status.
- `Needs <id>.` in the item, `(needs <id>)` on its index line — landed as GitHub's blocked-by. It names an item in the tree or an existing issue (`Needs #<n>.`). **An item that must come after another says so here, never only in a comment or a message.**
- **Never write `Open`** — it reads as *unanswered* for a question and *unbuilt* for an item. Index states are `Item`, `Question`, `Tentative`, `Parked`.

## The file

`<repo>/.claude/trees/<slug>.md` — in the `~/.claude` config repo, `~/.claude/trees/`. Ignored globally by `**/.claude/trees/` in `~/.config/git/ignore`, so no per-repo `.gitignore` edit. Repo-scoped: a finding for another repo goes to that repo's tree.

- **Edit with Edit or Write, never a script that computes offsets.** Edit fails loudly on a missing or non-unique anchor; a computed slice fails silently — one blew a 75KB tree to 150MB. Several edits are several Edit calls.
- **One writer** — the session holding the tree, never a subagent.
- **Written after every answer; read only on invoke, resume, `pause` and landing.** Working state rides in context; the file is the flush target.
- **Markdown with unordered lists**, never HTML — an `<ol>` renumbers when a node is deleted.
- Written for a cold-resuming session. The user sees the chat, and the file only as the checklist on request.
- **An older-shape tree** (a `Decided` section, `Open` headings, a `Ledger`, `building` items) **is converted on its next resume**: each decided node folds into its item's contract, dead ones are deleted.

## Shape

```
# <title>

Goal: <one sentence>

## Start here on resume   ← watermark, next step, what it is blocked on
## Index                  ← every live node, one line each
## Items                  ← each item's state and contract
## Questions              ← unanswered, each under its item
## Tentative              ← wording deferred to the screen
## Parked                 ← each with a disposition, `From <id>.` and a context sentence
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
  - q7 Tentative — the confirmation's title and body, decided at the screen
  - q8 Parked — reordering from the admin console → /slyno:quick-issue (idea)
```

**Ids are names, not positions** — never renumbered, never reused. `i` for items, `q` for everything else, one counter. Every asked question leads with its id, so the user can answer any open id in any order — *"q6 owner only"*.

**The checklist is printed only on request** — the index as `- [ ]` / `- [x]` / `- [-]`, nested the same. Otherwise a turn that adds, removes or moves a node says so in one line, by id and title. This overrides the global skip-the-task-list rule, for this skill only.

### An item's contract

The item body is the build's contract — everything its issue, and `/slyno:work-issue <n>` after it, needs, in one place.

```
### i4 · The reorder confirmation step (walking)

Aim: the owner confirms a reorder before it is placed.

Needs i1.

- **q6** Who may reorder: the order's owner only — *"guests never reorder"*
- Endpoint: `POST Orders/{id}/Reorder` — copies `OrdersController.Cancel` (`OrdersController.cs:88`)
- **q7** Confirmation title and body: **Tentative — "Reorder 3 items?" / "A new order is placed with the same items and address."**
- **q10** Error when the order is gone: "This order no longer exists."

Build list:
- Provider: `IOrderProvider.ReorderAsync(int accountId, int orderId) → Order` (`OrderProvider.cs`)
- API: `OrdersController.Reorder` → `OrderDto`
- App: `OrderProvider.reorder(orderId:)`; `ReorderConfirmSheet` (`Areas/Orders/`)
```

- **Each line is one decision, led by the id it came from** — `- **<id>** <decision> — *"<quote>"*`, the same shape in the file, the tree comment and an artifact's tree section, so lines copy verbatim between them. A line with no source question, like a `copies` line, carries no lead. Each records the exact thing decided — the name, signature, route or path — with the user's words quoted when they gave a reason, and the refused option when it would otherwise be re-proposed. A bare pick is just the decision.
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
2. <another real answer, only if one exists>
```

**Every question is asked as numbered options, recommendation as 1, one line each.** *"The point of the tree was supposed to give me a simple branch for the choice."* Before writing them, list every answer you'd build without pushback if the user picked it, including the variant of 1 the user would likely add ("1, plus X") — a real variant is its own option, or becomes 1 if it's better. An option whose only case is its own flaw, that contradicts a decision already made, or that breaks a written rule is dropped. What's left is the list; a lone option is still numbered 1. Every list ends with the line "Or suggest something else.", unnumbered, and nothing else about how to answer. An option states the result, never an instruction such as "Say…" or "Use…". More than 3 means the question is too broad — split it.

**Above the options, orient the user in a few short lines: what the question is about and what exists there today** — the table and what it holds, the screen, the flow. Write for someone who hasn't opened this code in months; a bare column or field name gets answered against a schema that doesn't exist. *"I had no idea what table this was for."*

**Above the question, a `Queued:` list previews the open questions related to it** — same item or same surface — in walk order, as plain bullets with id and title, never numbered. The question and its options always come last, so the bottom list on screen is the one being asked. The user may answer a queued one in the same reply by id, in any case (`Q22 park`); each answer folds in as its own decision.

**An id is never named alone — it carries its title**, `i135 (the SDK move)`, in questions, options and reports alike. *"I need the title or context around that node."*

**One decision per question.** A recommendation that settles several things — a type, its file, a mapping, the knock-on changes — is several questions, asked one after another. *"You gave me 2 paragraphs of what you want to do and then offer me a 'go' only. That's way too much to agree to."*

**The recommendation is the smallest system that works, not the smallest diff.** An option that removes a path, method or duplicate calculation is recommended unless a rule forbids it; a rare failure is one line of risk, never designed around.

**A recommendation is concrete or it isn't asked** — the exact name, signature, route or path, never a description of one. "A new method that lists upcoming visits" gets a "go" and leaves the build to coin the name; `ListUpcomingAsync(int accountId, DateOnly from)` gets a "go" that decides it.

**Every answer is checked against the question it answers before anything is recorded.**

- **It covers the question** → record it (below).
- **It covers part of it** → record that part and close the id; each remaining decision is a new node with a new id, `From <id>.`. When the split isn't clear, record nothing yet: say which part the answer covers, and ask for the rest or offer to split it.
- **It doesn't fit the question, or there is a problem with it** → record nothing, say what doesn't fit, and ask for clarification. The id stays open and its question unchanged. *"I don't want to answer something that is really off the mark (happens when planning multiple things across multiple agents)."*

**Answered → its decision becomes a contract line and the node is deleted, body and index line, in the same turn.**

**A question is never reworded under its id.** One that no longer fits is deleted and replaced by a new node with a new id. *"You just gave me two different q8 questions. I just answered q8."*

An answer that kills other nodes deletes them too, each named `(killed q12)` in that turn's one-line report (*Precedent*). A node reading "killed by" or "superseded" is a deletion that didn't happen.

**No question hides in prose.** A sub-question is its own `Questions` node, or it isn't recorded.

### Wording is asked in the walk

**A string a user reads — a screen line, an empty state, a button, a message we write — is asked as a normal question, its sibling strings shown.** Each option shows the current text, the proposed text, and where a user reads it. One option is always "decide at the screen", recommended when the string's fit depends on layout or on a screen's overall voice. *"Some things we need the ui to see but most could be done during the planning."*

- **Approved → a contract line holding the exact text.**
- **Decide at the screen → `**Tentative — "<the string>".**`** It doesn't hold the walk open: it rides into its item's issue and is approved at build, against a screenshot. A string is never sent to Tentative unasked.
- Strings shown together are one node — a dialog's title and body approved apart get asked twice.

## Precedent — the only call made without asking

*"I worry about your "Mine" calls. There have been so many that mask the way I want to build things and your naming of objects when there's not a precedent are always wrong. I would rather have a few more questions then end up with a code base that I have no idea how to follow it."*

**Nothing is decided on my judgment.** A decision skips being asked only when the codebase or the repo's records already made it:

- **A sibling of the same kind in the same layer** — a provider method from a sibling provider method, a DTO from a sibling DTO, a view from a sibling view — cited `file:line`. Written as a `copies` line (*An item's contract*) and named once in that turn, so the user can reverse it by id.
- **A recorded decision** — an ADR, `CONTEXT.md`, `docs/`, the project `CLAUDE.md`, a test that enforces a convention — cited by name.

**A sibling is precedent only if its reason holds here** — a wrapper over raw HTTP is no precedent for wrapping an SDK, and an unfinished surface or a pending sweep is no precedent at all. A copied wrapper, parameter or callback names its second caller.

**No same-layer sibling and no record → asked, names included, however small.** A name, a shape, a signature, a file location is a question with a recommendation, never a pick. "First of its kind" is said only after searching every file of that kind.

**What the walk asks is what another file or person sees** — public names (types, public members, DTOs, routes, files and folders), contracts between layers, behaviour, and wording. It doesn't ask:

- **Private internals** — a private helper, a local, the order of steps inside a method. The build copies precedent where there is one; the user reviews the rest in the PR diff.
- **A question with one sensible answer.** If you can't name two options the user might genuinely pick, it isn't a fork — it's a contract line, named like a `copies` line above.

## On invoke

1. **Look.**
   - **`/slyno:plan <n>`** → read the issue and its comments (`gh issue view <n> --json number,title,body,labels,state,comments,closedByPullRequestsReferences`). A `CLOSED` issue → say so and stop. An `idea` issue starts a new tree whose `Goal:` is drafted from it, closed at landing like a picked idea. Otherwise:
     - **Reconcile first.** Find what already shipped — the closing PRs from that view, and the PRs that mention it (`gh api 'repos/{owner}/{repo}/issues/<n>/timeline' --jq '[.[] | select(.event=="cross-referenced" or .event=="connected")]'`) — and check each checkable line of the body against the code. Report the drift before walking. Everything landed or moot → recommend closing it, or narrowing it to what is left, instead of a walk.
     - **Rebuild** that item's tree from its `<!-- tree -->` comment — goal, contract lines with their quotes, open questions with their findings, parked nodes. With none, the body's decisions are adopted as contract lines led by `**body**`. Its landing updates issue `<n>` in place (*Landing*).
   - **`/slyno:plan <artifact-url>`** → read the page with `Artifact` `action: "read"` and rebuild the tree from its tree section. A further round republishes the same URL (*Landing*).
   - **Otherwise, trees in this repo.** One → "Resume `<title>`, or new?" Several → list them and ask which, recommending landing for any with nothing open and a merge for any whose goal overlaps another. None → start one, no ceremony.
   - **Starting a new tree** → recommend the next open issue to walk.
     - **Candidates** — open `planning` and `idea` issues in one list, unassigned or assigned to `@me`. Blocked ones stay and rank normally. One query fetches them all, with what ranking needs:
       ```bash
       gh api graphql -f query='{viewer{login} repository(owner:"<owner>",name:"<repo>"){issues(states:OPEN,labels:["planning","idea"],first:100){nodes{number title body createdAt labels(first:10){nodes{name}} assignees(first:5){nodes{login}} milestone{dueOn} blocking(first:20){nodes{state}}}}}}'
       ```
     - **Recent work** — the last 5 merged PRs and the last 5 issues closed as completed:
       ```bash
       gh pr list --state merged --limit 5 --json number,title,files,closingIssuesReferences
       gh issue list --state closed --search "reason:completed" --limit 5 --json number,title,body
       ```
     - **Rank**, first difference wins:
       1. Blocks an open issue — more open `blocking` nodes ranks higher.
       2. `planning` before `idea`.
       3. Its origin line, `Created while planning|building #N`, names one of the recent merged PRs or completed issues.
       4. The next open sibling under the parent of the issue the last merged PR closed (`gh api graphql` on that issue's `parent{subIssues{nodes{number state}}}`).
       5. Overlap with recent work: the candidate's `## Files` paths against the files the last 5 merged PRs touched and the `## Files` paths of the last 5 completed issues. More overlap ranks higher; with no path overlap, title-word overlap with those PRs and issues counts.
       6. Milestone with the earliest due date.
       7. Order in a root `ROADMAP.md`, if one exists.
       8. Oldest issue.
     - **Offer** — the top pick with a one-line reason, then up to 2 numbered alternatives, and wait. "go" takes the pick, a number takes that alternative. A picked `planning` issue runs as `/slyno:plan <n>`; a picked `idea` starts a tree whose `Goal:` is drafted from it.
     - **No candidate** → start a tree from the conversation.
     - No `CONTEXT.md` or `CONTEXT-MAP.md` at the repo root → recommend `/slyno:audit-context` first, to ground the domain language — its questions join this tree; never block on it.
2. **Diff the watermark** (*The watermark*).
   - **A cold resume re-tests the goal** for an "and", and checks whether the items have grown past it. Either → recommend a split before walking. *"Cold resumes is the perfect spot to see if the tree has grown beyond the goal or the goal is malformed."*
3. **Adopt the conversation** — what this session settled becomes contract lines, what is hanging becomes `Questions`.
4. **Rebuild the index, print the goal, and name what is open** — titles, not a count. An item with no `Aim:` gets one drafted and shown before its walk resumes.
5. **Resume by state.** Every item `ready` → land (*Landing*). Otherwise walk.

## The walk

One question per turn (*A question node*). Walking items only.

**Each item's walk opens with `/slyno:audit-conventions` over the surface its aim names — before the first question, and the only conventions run the item gets.** *"If we don't load the conventions at the start, we miss questions... a bad question can lead us off worse than no question."* Precedent shapes the questions rather than checking them afterwards. A layer the walk reaches that the opening read didn't cover has its siblings read before it is asked about (*Precedent*). To the user it is *"reading what the repo already does for this"*.

- **Every question is tested against its item's aim before it is asked — not against its depth.** Any number of on-aim questions, nested however deep, is fine; an item can need a dozen to be built properly.
- **Anything the item's change makes wrong or redundant is part of that item, folded in without asking. Related work in the same files and context is a new item in this tree. Only unrelated work is parked (*Off-goal work*).** *"If we're in the area and it's part of the same context, that's what either a new item in the current tree is for, or you roll it into the aim of the current item."*
- **When answers keep rewording the aim, the item wasn't defined well enough.** Stop walking and suggest a tighter aim, or a split into two items.
- **Depth-first** — the next question is the nearest open descendant of the one just answered, while its context is loaded.
- **Any UI planning needs a visual** — a playground UI, an HTML mockup, a PNG. A question about how something looks is asked against its options drawn, not described. Offer multiple renders and iterate over rounds; the user takes pieces from different renders into the next one.
- **Only the decided design is saved.** Once the user picks a layout, render it with its final wording to `trees/<slug>_<id>.png` beside the tree file, and name that file on its contract line. A later answer that changes the screen re-renders it. Rejected rounds are never saved or posted.
- **Every question passes one pre-ask check before it goes out — always run, shown only when it fails.** *"We need to know the state and context first."*
  - **Says what exists today** — oriented per *A question node*.
  - **Researched** — if the code or a record answers it, read it and write the contract line instead (*Precedent*). Every code claim was read this session, a value in a recommended option included, or says unverified; a claim that a path is or isn't reachable names the caller or gate it traced.
  - **Asks one thing** — an option that decides one thing for one case and another for a second case is two questions, split before either is asked. *"I had no way to know that I was only being partially asked."*
  - **Clears the written rules** — every rule file the session loaded: global and project `CLAUDE.md`, subject conventions, `CONTEXT.md`, the ADRs. A rule covers any case its reason covers; an unclear match is tagged "near <rule>" and left to the user. An option that breaks a rule is never listed. Evidence that a rule or a decision should change is its own question, asked first.
  - **Citations go in the node's *Where it is* in the tree file, not the chat.** The chat carries plain-words orientation and the options. *"I don't need everything cited or it's way too much for me to read."*
- **A vendor's behaviour — what its SDK or API needs, returns or means — is researched from its docs or source, linked, before it is recommended.** The user is asked intent, never vendor mechanics. *"I won't know details like that. That requires research that agents should do."*
- **A changed contract names its blast radius** — every caller and implementer, fakes included, and any same-named symbol that stays — and every layer it reaches, persistence to view state, is its own question unless that layer's change copies a sibling.
- **Shipped code the item builds on is re-read.** "Already shipped" is not "already decided".
- **After each answer, check what it opened** — a second reading, a contradiction, a newly reachable path. Log only what is genuinely open; never manufacture a question.
- **A number picks that option; "go" or "yes" accepts 1.** Never ask the user to type a skill verb.
- **When the user picks against the recommendation, disagree once in one sentence**, record theirs, move on.
- **The walk never guesses.** *"If you guess on the questions, this will cause more questions when the build starts. The tree is when done walking is supposed to be buildable."*

## Off-goal work

**Off-goal work is never a new local tree** — a local tree gets lost. It is parked with a disposition — `/slyno:quick-issue`, as a finding or an idea (labelled `idea`) — and filed at landing, in the same pass. The disposition asked in the walk is the yes; nothing is filed mid-walk.

**A parked node nests under the item it was parked from**, in the index like a question, and records `From <id>.` plus one sentence of where the walk was when it was parked — the same `From` line a question node carries.

## Landing

**The whole tree lands at once, when every item is walked.** *"often times more walking changes previous answers so we should shoot for a finished walk then creates all the github items."* Reached when the walk empties, or earlier on the user's ask.

**Issues are the default target; an artifact only when the user asks for one** — for larger planning or a visual idea that needs review before issues exist. *"Issue is the default. The user should ask for anything else."* *"This is used for product owners and larger ideas. Most ideas may turn into artifacts before issues can be created."* The tree never recommends an artifact from its own shape. Without the `Artifact` tool, say so and offer issues instead.

1. **Confirm what is open** (*`pause`* step 3).
2. **Check each build list is complete.** A public name the build would have to coin that isn't on the list is a question, and the walk isn't done.
3. **Mark each emptied item `ready`.** An open question may ride a landing only on the user's ask: it travels marked **open** with its findings.
4. **Show one list and wait for "go"** — the target, then each issue's title and each parked filing, or the page's title; no labels, no links. "go" posts all of it. *"Landing should be pretty automatic after the walk."*
5. **Post to the target.**
   - **Issues** — in `Needs` order, so a blocker's number exists before the issue it blocks:
     - **Label** each issue exactly one of `planning` (an open question rides it) or `ready`. A `Needs` is no label — the blocked-by link carries it. Create a label before its first use, idempotent:
       ```bash
       gh label create ready --color 0E8A16 --description "Work-ready — /slyno:work-issue can pick this up" 2>/dev/null || true
       gh label create planning --color BFD4F2 --description "Flagged for a future planning session" 2>/dev/null || true
       ```
     - **Create** each issue from its body (*The issue body*), written to the scratchpad as `tree-issue-body_<slug>_<id>.md`:
       ```bash
       gh issue create --title "<aim>" --body-file <scratchpad path> --label "<ready|planning>"
       ```
       A tree rebuilt from issue `<n>` updates it instead — `gh issue edit <n> --title "<aim>" --body-file <path>`, swapping its label. Before retrying a failed create, check for an orphan — `gh issue list --search "<exact title> in:title" --json number,title` — and skip the create if it exists.
     - **Decided design** — an item with a saved PNG adds `--attach "<png path>#Approved design: <what it shows>"` to that command, which puts the picture at the end of the body. The issue is still created when an upload fails: check the body holds the picture, and retry with `gh issue edit <n> --attach`. An updated issue's new body keeps the picture line it already had while that design still stands.
     - **Blocked-by** — each `Needs` becomes `gh issue edit <n> --add-blocked-by <m>`.
     - **Parked filings** — run `/slyno:quick-issue` for each parked node, as a finding or an idea as dispositioned, once every issue exists. Its origin line names its item's issue — `Created while planning #<n>`; a top-level parked node names every landed issue — `Created while planning #a, #b`; with no issue to link, the origin is its context sentence.
     - **Tree comment** on every issue (*The tree comment*), once every issue exists.
     - **An adopted idea issue** is closed: `gh issue close <n> --reason completed --comment "<links to the landed issues>"`.
     - **A tree rebuilt from an artifact** has its page republished with one line under its title — *Landed in `<issue urls>`* — so it no longer reads as the live plan. Build the republish from `Artifact` `action: "read"` on the URL, editing the file the result names.
   - **An artifact** — pick the page type with `Artifact` `action: "quickstart"`, `intent: "other"`, and use what it names. A tree rebuilt from an artifact republishes that URL; otherwise publish a new one.
     - **Design the page for this walk, like an issue body — no template.** The full tree goes in its own section at the bottom. *"The artifact is like an issue body… for an artifact, the tree goes in a section at the bottom."*
     - Its first line is the `<!-- tree -->` marker, then the goal with the user's words.
     - Every node nested exactly as the index, contract lines verbatim (*An item's contract*), each parked node with its disposition, unfiled until the tree lands as issues — never regrouped into a layout. *"It tried to group questions into a nice layout."*
     - An open question is marked **open**, with its *Where it is* findings beneath it.
     - Each decided design is shown on the page.
     - Then the tree's `Rules` and `Traps`.
6. **Delete the local file and its PNGs once every post succeeds** — `rm -f trees/<slug>.md`, with each PNG named. A failed post or upload keeps them — say which.
7. **Reply with a link to everything posted** — issue, parked filing, artifact or document, each by its full URL, never a bare number. For issues, one coverage line per id — `i4 → <issue url> <aim> (blocked by #11)`, `q8 → <issue url> <title>` — and that each issue builds with `/slyno:work-issue <n>`; for an artifact, that `/slyno:plan <artifact-url>` resumes it. It ends with: safe to `/clear`, then start with `/slyno:work-issue <first issue>` (or the resume command). *"This is what allows an artifact to be picked up and resumed in case we need multiple rounds."*

### The issue body

No reference to other skills. Open Questions only while one rides the issue. *"The DoD works way better than AC's do."*

```
## Goal
<the item's aim>

## Approach
<a short paragraph: the mechanism, where it lives, the alternative refused. A Tentative string is quoted here, marked **Tentative**.>

## Files
- `<path>` — <what changes here>

## Definition of Done
- <a condition checkable from the branch alone, naming what proves it: a screen, a run or the code — a test only where work-issue's *What earns a test* allows one>

## Open Questions
- **q9** <title> — **open**
```

### The tree comment

One per issue, holding that item's part of the tree only.

```
<!-- tree -->
**Tree** — the walk behind this issue. The body is the contract; where it is silent, this binds too.

Goal: <one sentence>. *"<the user's words>"*
Siblings: #<n> <aim> · #<m> <aim>

- **i4** <aim>
  - **<id>** <decision> — *"<quote>"*
  - **q9** <title> — **open**
    - <its Where it is: file pointers and what the reads found>
  - **q8** Parked — <title> → <link to its filing>

Rules:
- <each tree-level rule>

Traps:
- <each tree-level trap>
```

A tree comment never names its own issue number — GitHub links `#<n>` to the issue it sits on.

Render it to the scratchpad as `tree-comment_<slug>_<id>.md`. A new issue gets `gh issue comment <n> --body-file <path>`. An issue the tree was rebuilt from has its comment updated in place, found by its marker:
```bash
gh api 'repos/{owner}/{repo}/issues/<n>/comments' --jq '[.[] | select(.body | startswith("<!-- tree -->"))][0].id'
gh api -X PATCH 'repos/{owner}/{repo}/issues/comments/<id>' -F body=@<path>
```

## Verbs

`pause` preps for a cold resume · `skip` parks a branch · `new` starts a fresh tree.

## `pause` — prep for a cold resume

At any moment mid-walk. Item states are left as they are.

1. **Flush** — every decision this session reached is a contract line, every open thread a `Questions` node, every dead node deleted.
2. **Rewrite the resume header from scratch, rebuild the index, stamp the watermark**, and re-check that every symbol the tree cites still exists under that name.
3. **Re-read the file from disk, cold, and fix what it finds** — index and body agree, no line contradicts another, the header names every next step. "Ready for a cold resume" is said only after this read.
4. **Summarize in one or two sentences** — what this session settled, high level; anything open or parked is named, not counted.
5. **Suggest `/clear`, then `/slyno:plan`.**

### The resume header

Directly under the goal. The only thing a cold session must read before acting: where the deliverable is, what the next step is, what it is blocked on. Rewritten, never appended to.

### The watermark

**The tree records the version of the deliverable it was last verified against** — the default-branch commit for code, a published version or last-updated time otherwise — **and a resume diffs against it before answering anything.** A moved watermark means reading what landed in between and re-locating every symbol the tree cites before trusting one; drift renames things, and a stale citation is worse than none. An empty gap is one line.
