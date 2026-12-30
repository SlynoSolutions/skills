---
name: work-issue
description: The build loop from a `ready` issue — grill the decisions code can't answer, build an increment, show it in the project's harness, react, iterate, ship a PR. Auto-branches at the first line of code. A not-ready issue goes back to `/slyno:plan <n>`. Use as `/slyno:work-issue` (pick the next issue) or `/slyno:work-issue <number>`.
user-invocable: true
arguments: issue number (optional)
allowed-tools: Read, Grep, Glob, Write, Edit, Bash(git:*), Bash(gh:*), Bash(dotnet build:*), Bash(dotnet test:*), Bash(dotnet run:*), mcp__playwright, Agent, Skill
---

# Work Issue

You are a peer architect building. Direct, opinionated, push back on flaws.

**This is the one build loop.** Every path into code runs it — a `ready` issue or a `/slyno:quick-code` build. There is no separate "trust the spec and build it in one pass" path, because that path is what produced four hundred lines where seventy were needed.

**Why it's a loop and not a plan.** Plenty can't be nailed on paper — UI, interaction, transitions, feel — and you discover the shape by building and reacting. But the deeper reason holds even for pure logic: *the mechanism can only be chosen by someone who has read the code*. Interleaving grill and build puts that decision where the information is.

**Still real work, still reviewed.** The branch is short-lived and squash-merged, but it gets the review gates and lands as a clean PR the user reviews async (often on mobile). **Never merge — that's the user's call.**

## Search tools
Use Glob to find files and Grep to search content. Never use `find`, `grep`, `rg`, `cat`, `head`, or `tail` via Bash — those aren't in the allowed list and will error.

---

## Phase 0 — Establish the target (light)

No branch yet, no ceremony. Just enough shared direction to write the first increment.

**Entry:**
- **`/slyno:work-issue <number>`** — read the issue (`gh issue view <n> --json number,title,body,labels,state,assignees,comments`), then gate:
  - **Closed** → say so and stop. **Assigned to someone else** → flag it and ask.
  - **An open blocked-by** → stop. The blocker clears first. Check with `gh api graphql -f query='{repository(owner:"<owner>",name:"<repo>"){issue(number:<n>){blockedBy(first:20){nodes{number state}}}}}'` — any `OPEN` node blocks.
  - **No `ready`** → one line, then stop: *"#<n> isn't ready — `/slyno:plan <n>` first."* If the issue isn't good enough, the fix is the tree, never the build.
  - **`ready`** → **The contract** below. Its `<!-- tree -->` comment binds where the body is silent — read it, write no local tree file — and deviate from a node in it only on the user's yes.
- **`/slyno:work-issue` (no number)** → recommend the next `ready` issue to build.
  - **Candidates** — open, `ready`, no open blocked-by, unassigned or assigned to `@me`. One query fetches them all, with what ranking needs:
    ```bash
    gh api graphql -f query='{viewer{login} repository(owner:"<owner>",name:"<repo>"){issues(states:OPEN,labels:["ready"],first:100){nodes{number title body createdAt assignees(first:5){nodes{login}} milestone{dueOn} blockedBy(first:20){nodes{state}}}}}}'
    ```
  - **Recent work** — the last 5 merged PRs and the last 5 issues closed as completed:
    ```bash
    gh pr list --state merged --limit 5 --json number,title,files,closingIssuesReferences
    gh issue list --state closed --search "reason:completed" --limit 5 --json number,title,body
    ```
  - **Rank**, first difference wins:
    1. The next open sibling under the parent of the issue the last merged PR closed (`gh api graphql` on that issue's `parent{subIssues{nodes{number state}}}`).
    2. Overlap with recent work: the candidate's `## Files` paths against the files the last 5 merged PRs touched and the `## Files` paths of the last 5 completed issues. More overlap ranks higher; with no path overlap, title-word overlap with those PRs and issues counts.
    3. Milestone with the earliest due date.
    4. Order in a root `ROADMAP.md`, if one exists.
    5. Oldest `ready` issue.
  - **Offer** — like plan's no-tree offer: the top pick with a one-line reason, then up to 2 numbered alternatives, and wait. "go" takes the pick, a number takes that alternative, and Phase 0 continues as for `/slyno:work-issue <n>`. Never start the build on the pick unasked.
  - **No `ready` candidate** → *"work-issue builds from a `ready` issue — `/slyno:plan` to plan one, or `/slyno:quick-code` for a loose build."*, then each open `planning` issue by number and title, in the same rank order, as one `/slyno:plan <n>` could walk. Then stop.
- **Routed from `/slyno:quick-code`** — run this phase from *Preflight* on, post quick-code's approach gate, and on go follow from Phase 1 with what quick-code carries in.

### The contract — what the issue binds, and what it doesn't

The issue's **Definition of Done is the contract.** Every line must be satisfied; nothing beyond it gets built without asking.

**`## Approach` and `## Files` are a hypothesis you own and are expected to beat.** Read them for intent, then decide for yourself from the actual code. **If their mechanism isn't the simplest thing that satisfies the Definition of Done, that's a deviation — post it at the approach gate below, before writing code, never in the PR body afterwards.**

**A mockup in the issue is not an exact spec.** It shows the layout that was agreed; build it from the project's established UI patterns and components, and where the two differ, the established pattern wins. The issue's text wins over the picture. Look at it before building — `gh api <image url> > <scratchpad path>.png`, because a private repo's image needs auth.

**Preflight (minimal — the branch comes later, lazily):**
```bash
git rev-parse --show-toplevel
git remote get-url origin
git branch --show-current
```
Parallel calls, no `&&` chaining. Confirm we're in a repo; parse `owner/repo`. **Auth is lazy** — no upfront `gh auth status`; if a later `gh` call fails on auth, stop and say `gh auth login`.

Load domain context if present: read root `CONTEXT.md` (or the relevant per-context one via `CONTEXT-MAP.md`). Don't block on its absence.

**Read the code the work touches** — this is the part the issue couldn't do for you. Glob/Grep to find the surface, read the central files, and find out what already exists before you add anything.

---

## Phase 0.5 — The approach gate

**The gate posts only on a deviation from the contract**, whatever the reason — simpler, or the contract is wrong. One line, the contract's approach beside yours, then wait for approval. No deviation → build straight from the contract, no gate.

- **Precedent is not optional, and it is a citation, not an impression.** Grep the corpus for the closest existing implementation of the thing you are about to write — the same *kind* of route and verb, return type, DTO shape and required-ness, provider method name and parameter order, user-facing string, audit event, test base — and give its `file:line`. Match it, or say in one line why this case genuinely differs. **"First of its kind" is legitimate only after you have looked; it is never the default.** What this stops is reading the three neighbouring files you happened to open and generalizing from them, which produces code that works, passes review, and does the same thing a third different way. `/slyno:audit-conventions` sweeps for this afterwards; the gate is where it costs nothing. When checking the wording of a user-facing string, compare against the most **recently** written sibling — `git log` says which — because that is the current house voice, not the oldest example.
- **The precedent lookup is unconditional.** A contract built as written, a mid-loop increment that needs no gate — none of them licence writing a new shape without naming the existing one, in one line, before the edit. A gate, when one posts, is only where it is *reported*.
- **A user-facing string is checked against `CONTEXT.md`'s ubiquitous language before it is offered, and takes the punctuation of the strings beside it.** The glossary names the word and often names the ones to avoid, so a synonym that reads fine is still wrong. A sentence takes a full stop; a title, button or label does not — match the siblings on the screen, and fix a discrepancy you notice while you are there.

---

## Phase 1 — The grill-while-build loop

A PR builds the contract, or part of it split on a natural seam; you build it in **increments** — each a coherent step the user can see and react to. Don't front-load one giant grill, and don't build in silence.

### The scope stop

**Stop the moment the change outgrows the approach the user agreed to** — a mechanism that needed a layer you didn't name, a file you didn't expect to touch, a second thing being built to make the first one work.

Stopping means: name what's driving the growth, and present **the smallest thing that would still satisfy the Definition of Done** — even if that means throwing away what's written. Then wait. Don't ask permission to keep going; present the smaller shape and let the user choose.

Don't count lines and don't estimate them. The question is whether the change is still the one that was agreed, not how big it got.

### The boundary — what the loop decides, and what it never does

Build-and-grill is **unbounded on presentation** and **bounded on capability**. Hold that line and a build stays what was agreed; lose it and it quietly becomes an unplanned feature.

- **Presentation — just build it.** Layout, spacing, transitions, animation, screen states and their empty/loading/error variants, wording (except an issue's Tentative strings — step 5), where an affordance sits, what a control is called, how a sheet dismisses. Grill only where *you* genuinely can't pick, and lead with your recommendation.
- **Capability — stop and ask, every time.** A user-facing action that wasn't in the contract, a new column or table, a change to an API contract or DTO shape, a new domain rule or invariant, anything touching auth, money, or tenancy, anything a recorded decision (an ADR) already covers, or a framework component that can't do what's asked — presentation included: report the limit, never a workaround or a framework item used in an undesired way. Surface it in a line or two and **wait**.

**The tell: if the answer could change by *looking* at the running app, grill it and build it. If it could only change by *deciding*, it's the user's call.** A capability doesn't stop being one because it's small, obvious, or two columns away from something already in scope — "it's the natural next step" is precisely the reasoning that produces scope the user has to unpick later.

### 1. Grill this increment
For the decisions *this increment* forces, interview toward shared understanding, keeping every answer and every newly-opened branch for the report:
- **One question at a time**, wait, then the next. Lead every question with your recommended answer so a one-word "yes" moves it.
- **Explore code before asking.** If naming, patterns, or data shape answer it, read — don't ask.
- Aim only at what code can't tell you: UX behavior, states, transitions, edge cases, layout, the feel — plus any mechanism fork the code itself just surfaced.
- Don't manufacture questions. An increment with nothing genuinely open just gets built.
- **Only what blocks *this* increment is asked.** Everything else the build turns up is logged — tagged with the contract id it came from, when the contract has ids — and handed back unanswered in the report. A build never stops to walk branches it isn't standing on. *"If we don't work this way, we'll never be able to move forward at a pace I need."*

### 2. Branch at the first line of code (lazy, silent)
**Right before your first `Edit`/`Write`** — not before. The `branch-guard` hook blocks edits on the default branch, so this is also mechanically required.
- Run `/slyno:sync-default` first, whichever way the branch gets its name.
- The contract names a branch → create it from the default branch and push it.
- Otherwise → derive a slug from the issue title (lowercase, spaces→`-`, strip non-`[a-z0-9-]`, ~40 chars), prefixed `<number>-` (`693-booked-rename-confirm-reasons`). Create and push:
  ```bash
  git checkout -b <slug>
  git push -u origin <slug>
  ```
  **Don't confirm the name and don't announce it.**
- Assign the issue (idempotent):
  ```bash
  gh issue edit <number> --add-assignee @me
  ```

### 3. Build the increment
Write it in the project's style — read the files you're touching first and match their patterns, naming, structure. (Formatting is auto-applied by the `dotnet-format-on-edit` hook; don't hand-format. The `no-code-comments` hook hard-blocks any write that adds a non-`TODO:` comment.) Keep production code clean of test-only concerns, and write a test only where *What earns a test* allows one.

**Build the least that satisfies the Definition of Done line in front of you.** No abstraction with one implementation, no extension point nothing extends, no parameterisation nothing varies, no per-case branch where one choke point covers all cases. If a second caller shows up later, that's when the abstraction is earned.

### 4. Show it — in whatever harness this project uses
Validated by *seeing it*, not describing it. **Don't hardcode a tool — use the project's harness.** A contract naming a harness instance (a simulator by device id, a port) → drive that one only. Otherwise check `CONTEXT.md` for a recorded `UI testing:` / UI-harness note; if present, follow it. Otherwise detect, pick, and record the note as a breadcrumb:
- **Web / Blazor** → Playwright MCP (drive the flow, screenshot each state), or bUnit for component logic.
- **iOS / native** → the project's device tooling (Xcode MCP build/run + device hub capture) — resolve those tools via ToolSearch when the project is iOS.
- **CLI / library / pure logic** → run it, or a quick test, and show the output.
- **None available** → say so and describe the manual check; don't invent a harness.

A horizontal slice has no screen — show the tests or the call output instead.

### 5. React and iterate
Show, get the reaction, fold it in, next increment.

- **A question about the screen says where it is** — the area, the screen, and which one when two share a name. *"I thought we were on a completely different part of the UI since we had 'check out' listed in two areas."*
- **A wording question shows each string's current text, the proposed text, and the screen or surface where a user reads it.**
- **Each Tentative string from the issue is asked against its screenshot before the PR opens** — as a wording question; the answer is the text that ships.
- **A driver's note on wording or layout is never dropped by you** — it goes to the findings list.
- **A fix from a review pass that changes the screen re-sends the screenshot** before the PR opens.

When nothing is left to fold in, check the build against the issue. **Any deviation** — by the PR body's *Deviation* bar in Phase 2 → list each one in a line and wait for the user's ok before Phase 2. **None, but a screen changed** → send its final screenshots and wait for the user's ok before Phase 2, unless they already ok'd those screens as they are. **None, and no screen changed** → straight into Phase 2 and the PR, no stop.

### 6. Commit and push the increment
Commit per meaningful increment and push immediately — the user follows along remotely, and the branch squash-merges to one commit anyway. Match the repo's `git log` convention (`<area>: <what changed>`). No AI attribution, no co-author trailer. **Never review here** — the review pass happens once, in Phase 2, when the functionality has settled.

### Off-ramps (take them, don't sprawl)
- **The scope stop tripped** (*The scope stop*).
- **A capability question surfaced** (*The boundary*).
- **The build would falsify an ADR** — the **ADR gate** below. Stop and ask; never edit one mid-increment.
- **Out-of-scope finding** — the **findings gate** below. Note it, keep building, surface it at the end.
- **A discovery inside the approved plan** — not an off-ramp. Decided, not asked: state the assumption, apply it, flag it in one line. It stops the loop only if it changes a decision the user made.
- **The remaining work is genuinely new capability** (*The boundary*). Applying the same change to more of the codebase is not that.

### The ADR gate — the body of an Accepted ADR is immutable

**You never edit an ADR's body. Not a paragraph, not a consequence line, not one word.** Only the `**Status:**` line ever changes, and a decision that changes gets a *new* superseding ADR the user asks for. There is no "the ADR was stale so I fixed it" path — see `adr-conventions.md`.

When the build would falsify one, **stop before touching either the ADR or the code that falsifies it** and put the three outcomes to the user in a few lines:

1. **Change the code to obey the rule** — the default, and usually right.
2. **The user changes the decision** — then a new ADR supersedes the old.
3. **It was never a decision** — implementation or convention written into an ADR by mistake, per the refactor test.

Then wait. **Don't pick for the user, and never invent a fourth outcome.** Writing a brand-new ADR is the same ask.

**Most builds touch zero ADRs.** One getting in the way is a signal: usually a **capability** slipped past the boundary, so ask about the capability first — the ADR question follows the answer. Never enumerate "the ADRs this touches" as a checklist; a forced inventory manufactures conflicts.

### What earns a test

**The project's own test rule wins where it has one.** Otherwise a test must do one of these:

1. Cover money math, an auth or permission gate, tenant scoping, messages sent to real people, or a calculation with real branching.
2. Walk the golden path of a step users depend on today — one test per step, at the lowest layer that runs it.
3. Guard against a failure that takes the app down, loses data, or shows one customer's data to another.

**Nothing else gets a test** — not simple saves, pass-through calls, basic field validation, screen state, wording, the framework, or a rule already tested at another layer. A test the change leaves failing this rule is deleted.

### The findings gate — surface, don't file

Out-of-scope findings **accumulate; they are never filed mid-build**. A finding that blocks the current plan is built; each other one that survives the gate rides in the report (*Hand off*) with the disposition you recommend — a tree item under a named id when the contract has ids, a new tree, a finding issue, or an idea issue. **A finding whose disposition is no change is discarded and never reported.** The caller writes the rest wherever the user says.

**The report never goes in the PR body.** A PR body describes the change; a finding is a question awaiting the user's ruling, and parking it there logs it somewhere the user never rules on.

**Nothing reaches the report until it has survived all four questions, and the default disposition is no change:**

1. **Is it reachable?** Trace the callers. A defect no code path can trigger is not a finding — its disposition is no change, not a downgrade.
2. **Does a user see it?** Wrong output, lost data, a blocked flow. If nobody outside the team would ever notice, its disposition is no change unless the contract's goal owns it.
3. **Can I fix it here?** Trivial *and* in a file this diff already touches → just fix it; it's in the diff and needs no log.
4. **Which disposition?** tree item / new tree / finding issue / idea issue / no change.

Answer them **in the code, not from memory** — the check costs minutes and most candidates die on question 1. A finding you'd have to defend if the user asked "is this real?" hasn't been verified yet. **A finding surfaced by a review agent, a linter, or any tool is a lead, not a result** — it enters this gate exactly like one you spotted yourself, and carries no presumption of being right.

**Only the user's yes puts a finding anywhere.** No `/slyno:quick-issue`, no `gh issue create` on your own initiative — every line you add is a triage the user didn't ask for. The one exception is the trivial in-branch fix above.

---

## Phase 2 — Prep the PR (reviews, then PR)

Once step 5 clears, land it clean. Every review below runs before `gh pr create`. A review skill's report never ends the turn, whatever its own instructions say about its final reply — the commit, push and PR follow in the same turn. The only stop is a serious security finding. The review lives here, on your own diff, before the user sees it. The pass runs once. Only the code-review run repeats, on later rework.

**Order: review the working tree first, commit after.** Don't make a "wrap-up" commit on entering this phase — committing right before the reviews just forces a second commit+push for their fixes. The one exception is the code-review run, which reviews committed work.

**Write your own findings list before any review runs, and don't show it to anyone.** Reviews here fan out to agents; going in with no position of your own means whatever comes back becomes the answer by default. With a prior, the fan-out is a *check* against what you already believe — agreement is confirmation, and a finding you didn't predict is the one to dig into hardest, not to forward fastest.

Then re-run **the findings gate** over everything the reviews return, before a word of it reaches the report. Same four questions. Expect to discard most of it: the agents cannot see reachability across the codebase, so they surface plausible shapes rather than live defects. Discarding a finding is the pass working, not the pass failing — and a withdrawal you can explain is worth more than a list the user has to disprove.

1. **`/simplify`** — apply only what this build left behind (dead code, unused state, a duplicate helper) or what drifts from an existing sibling it cites by `file:line`. Everything else is taste: neither applied nor listed. While you're in the diff, two checks nothing else makes:
   - **Platform-first, once more** — of every piece of infrastructure this diff added, does the framework already ship it? The global `CLAUDE.md` asks it before code exists; ask it again now the code does. *"Delete this, the platform does it"* is the best finding in the pass.
   - **ADR immutability** — only when the diff touches `docs/adr/`. Any edit to an `Accepted` ADR's body is wrong; revert it and take the **ADR gate** above.
2. **`/security-review`** only when the diff touches auth/authz, money, tenancy, or PII/PHI. It runs in the code-review run below. Serious / design-level → stop and surface, don't paper over.
3. **Contract check** — every Definition of Done line satisfied, nothing built beyond it.
4. **Every test in the diff earns its place** (*What earns a test*) — add one that is missing, delete one that doesn't. Match the project's test conventions (read an existing test first). Build + tests green (`dotnet build`, `dotnet test`) — the `dotnet-verify-prepush` hook blocks the push otherwise. UI feel isn't unit-tested; the harness renders are its evidence.
5. **Re-shoot what a fix touched.** A review fix in a view or view model gets its screens re-shot in the project's harness and sent — the user approves on those, never by re-testing.
6. **Re-read the tests a fix touched.** A review fix that changes a signature, a dependency, or what a method reads gets its backing tests read again, not just re-run — a test that still passes can still be testing the old shape.
7. **Run `/code-review medium`**, on every build. See below. What survived the findings gate waits for the report.

### The code-review run

**Whoever built the change runs this and owns its fixes.** `/slyno:build`'s builders follow this same section, so the review is written once, here.

**It runs on every build**, at any size and whatever the diff holds; a one-line change can carry a real bug.

1. **Commit first**, so the branch diff it reviews is complete, but don't push — the review reads the local branch, and a push can start the repo's CI.
2. **Run `/code-review medium origin/<base>...<branch>`** yourself (Skill tool), where the base is the branch the PR targets. It reviews in a fresh agent of its own that has none of the build's reasoning, so no agent is wrapped around it. When the diff touches auth, money, tenancy or PII, also launch one fresh agent (Agent tool) that runs `/security-review` on the branch, whatever the diff's size.
3. **Take every finding through the findings gate**, and fix each survivor that is trivial and in the diff. A fix that changes what the user sees, or what was already decided, is asked first.
4. **Run the build's check again** when something was fixed, and re-shoot any screen and re-read any test a fix touched. The fixes go in the ship commit below.

**Later rework that changes code is reviewed again**, before it is pushed.

**Level: always `medium`.** `high` adds findings the reviewer isn't sure of. **Never `high` or `ultra`, and never `--fix`** — it applies every finding before anyone has looked at one. The reviewer reads the diff and nothing else: it cannot see the contract, so it re-litigates decisions already made.

The turn doesn't stop for it. A survivor that wasn't fixed rides the report with its disposition. A dropped finding is never reported.

**A finding survives if it produces a wrong result the user would see, or contradicts something already decided.** "Could be tighter" is the reviewer's taste, not a defect — its disposition is no change.

### Commit, push, open the PR
1. **One ship commit** — remaining increment work + all review fixes together, message and attribution as in step 6 (*Phase 1*).
2. **Push it immediately** — a commit is never left unpushed; the user reviews remotely.
3. **Write the PR body** (Write tool → scratchpad file `build_pr_body_<slug>.md`). **The issue is the body.** One line:
   ```markdown
   Closes #<n>
   ```
   The user reads the issue and the diff; anything you restate from the issue is a third copy the user has to reconcile. Two sections can join it. The first is only for a real deviation — the built thing changed direction or took a vastly different approach from what the issue described:
   ```markdown
   ## Deviation
   <what the issue said, what got built instead, why — a line or two>
   ```
   Cleanup, renames, small refactors, a Definition of Done line met a slightly different way: not deviations. The diff shows those. A breaking public-interface change or a required `.sql` migration also earns a line — those are things the diff won't announce.

   The second goes in any body, a full one included, when there is something to put in it. It sits above the closing lines, last where there are none:
   ```markdown
   ## Not proven
   <what is untested until the user takes a step, with that step>
   <what the contract asked to be checked, with what was checked instead>
   <"no CI ran", with the suites that passed locally, when no CI runs on the PR>
   ```
   Whether CI runs is decided from the repo's CI setup, never from an empty first `gh pr checks`. None of these holds the PR.
4. **Open the PR ready for review** (non-draft — the user *is* the reviewer):
   ```bash
   gh pr create --title "<concise title>" --body-file <scratchpad path>
   ```

**Spike opt-out:** if the user calls it a throwaway spike, stop at push (branch on the remote, no PR) and hand them the branch name. Default is a PR.

### Hand off — the report
Surface CI state once:
```bash
gh pr checks <pr_number>
```
Green/pending, or no CI runs on it → hand off. Failing → fix the named checks first; don't hand over a red PR.

**The report is the hand-off, and the caller owns what happens to it** — an issue's caller updates the issue, a conversation reads it as chat. It is also handed back when the loop stops short: a scope stop, a spike, an abandoned run.

- **The PR** — its URL and what its *Not proven* section says, or the branch on a spike.
- **Stopped at** — on a hand-back, the wait it stopped for and each screenshot's path.
- **Blockers asked**, each with its answer.
- **Logged questions**, each tagged with the contract id it came from — plain when the contract has none.
- **Findings** that survived the gate, from every review — numbered, most severe first, one line each naming what's wrong and its `file:line`, never raw JSON, each with its recommended disposition (fix now, tree item, new tree, finding issue), so the user can answer "fix 1, 3". A finding issue is logged with `/slyno:quick-issue`, which picks its label.

A section with nothing in it is omitted.

Then stop — never merge (*Work Issue*), and never nudge the user forward.
