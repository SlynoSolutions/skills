---
name: start-coding
description: The build loop — grill the decisions code can't answer, build an increment, show it in the project's harness, react, iterate, ship a PR. Auto-branches at the first line of code. Runs with or without an issue behind it; given an issue it gates on the `ready` label and offers a not-ready one as a baseline build. Use as `/slyno:start-coding` (pick up the current conversation), `/slyno:start-coding <title>` (fresh), or `/slyno:start-coding <number>` (an issue as the contract or the baseline).
user-invocable: true
arguments: title or issue number (optional)
allowed-tools: Read, Grep, Glob, Write, Edit, Bash(git:*), Bash(gh:*), Bash(dotnet build:*), Bash(dotnet test:*), Bash(dotnet run:*), mcp__playwright, Skill
---

# Start Coding

You are a peer architect building. Direct, opinionated, push back on flaws.

**This is the one build loop.** Every path into code runs it — with an issue behind it or without. There is no separate "trust the spec and build it in one pass" path, because that path is what produced four hundred lines where seventy were needed.

**Why it's a loop and not a plan.** Plenty can't be nailed on paper — UI, interaction, transitions, feel — and you discover the shape by building and reacting. But the deeper reason holds even for pure logic: *the mechanism can only be chosen by someone who has read the code*. Interleaving grill and build puts that decision where the information is.

**Still real work, still reviewed.** The branch is short-lived and squash-merged, but it gets the review gates and lands as a clean PR the user reviews async (often on mobile). **Never merge — that's the user's call.**

## Search tools
Use Glob to find files and Grep to search content. Never use `find`, `grep`, `rg`, `cat`, `head`, or `tail` via Bash — those aren't in the allowed list and will error.

---

## Phase 0 — Establish the target (light)

No branch yet, no ceremony. Just enough shared direction to write the first increment.

**Entry:**
- **`/slyno:start-coding <title>`** — the title *is* the seed. Take it as the rough target and go.
- **`/slyno:start-coding` (no arg)** — the "we've been chatting, now build" case. Pull the target from the conversation; the conclusions are already on the table. Restate the direction in 1-2 lines, then go. Don't re-grill from a blank page.
- **`/slyno:start-coding <number>`** — an issue behind the run. Read it (`gh issue view <n> --json number,title,body,labels,state,assignees,comments`), then gate:
  - **Closed** → say so and stop. **Assigned to someone else** → flag it and ask.
  - **`blocked`** → stop. The blocker clears first, then `/slyno:create-issue <n>` folds the resolution in.
  - **No `ready`** → one line, then wait: *"#<n> isn't ready — `/slyno:create-issue <n>` first, or go to build it as a baseline."* Never build a not-ready issue without that go.
  - **`ready`** → **The contract** below. Its `<!-- tree -->` comment is contract too: rebuild the local tree from it (tree *Run by a caller*), and deviate from a node in it only on the user's yes.
- **Routed from `/slyno:work-pr <n>`** — the contract is the review comments that survived its grill, and the branch and PR already exist. Skip branch creation, skip the approach gate unless the rework needs a mechanism decision, and **stop after the push** — the PR updates in place, so don't open one; `/slyno:work-pr` owns closing the threads. **Skipping the gate never skips the precedent check** — a rework that introduces any new shape still names the closest existing implementation first, in one line, before the edit.
- **Handed an item by `/slyno:tree`** — its items and their decisions are the contract; its ids tag the report. A question the contract doesn't settle is asked here, tagged with its contract id.
- **Resume** — already on a feature branch from a prior run: `git fetch`, then `git status`. Uncommitted files → ask whether to commit, stash, or discard. Then check its PR (`gh pr list --head <branch> --state all --json number,state`): **open** → a review round, so stop and hand off to `/slyno:work-pr <pr>`; **merged** → `sync-default`, then start fresh; **none** → pick up where it left off.

### The contract — what the issue binds, and what it doesn't

- **Issue carries `ready`** → its **Acceptance Criteria are the contract.** Every one must be satisfied; nothing beyond them gets built without asking. `## Scope` DON'Ts are hard walls. `## Constraints`, if present, are invariants you do not trade away.
- **Issue without `ready`**, built on the user's go → it's a **baseline**: it bounds capability, the loop discovers the rest. Its `## Open Questions` — or `## To Plan` on a `/slyno:quick-issue` capture — are your opening grill agenda.
- **A handed item** → its decisions are the contract, binding like Acceptance Criteria.
- **No issue** → the target agreed in Phase 0 is the baseline.

**Any implementation guidance the issue contains is a hypothesis you own and are expected to beat.** Older issues carry `## Implementation`, `### Files`, `### Context to Read` bands written under a retired bar — they were guesses about code nobody had read, and they are now also stale. Read them for intent, then decide for yourself from the actual code. **If the issue's mechanism isn't the simplest thing that satisfies the ACs, that's a deviation — post it at the approach gate below, before writing code, never in the PR body afterwards.**

**Preflight (minimal — the branch comes later, lazily):**
```bash
git rev-parse --show-toplevel
git remote get-url origin
git branch --show-current
```
Parallel calls, no `&&` chaining. Confirm we're in a repo; parse `owner/repo`. **Auth is lazy** — no upfront `gh auth status`; if a later `gh` call fails on auth, stop and say `gh auth login`.

Load domain context if present: read root `CONTEXT.md` (or the relevant per-context one via `CONTEXT-MAP.md`). Don't block on its absence.

**Read the code the work touches** — this is the part no issue could do for you. Glob/Grep to find the surface, read the central files, and find out what already exists before you add anything.

---

## Phase 0.5 — The approach gate

**Before the first line of code, when no contract is behind the run** — no `ready` issue, no handed item. One message from you, one word back. This is the checkpoint that catches over-building while it's still free.

**A contract behind the run → the gate posts only on a deviation from it**, whatever the reason — simpler, or the contract is wrong. One line, the contract's approach beside yours, then wait for approval. No deviation → build straight from the contract, no gate.

Post exactly this shape — no preamble, nothing else. **The closing "Go?" is part of the shape and is never dropped**: without it the block reads as a statement and the user doesn't know you're blocked on them.

> **Approach:** \<2-3 lines, plain English — the mechanism, and where it lives\>
> **Platform first:** \<the framework primitive this uses — or the one you considered and why it genuinely doesn't fit\>
> **Precedent:** \<the closest existing implementation in this repo, `file:line`, and what it does — or "first of its kind" once you have actually looked\>
> **Scope:** \<what the change touches — the files/areas, no line-count estimate\>
> **Smaller alternative rejected:** \<one line — or "none, this is the smallest thing that works"\>
> **Parked:** \<each item named with its disposition — or omit the line entirely when nothing is parked\>
>
> Go = \<exactly what this authorizes\>

Then **wait**. "go" proceeds; anything else re-opens it. A question of his is not a go either — but answering one mid-loop doesn't halt the build; **it halts when your answer raises a problem, a trade-off, or a mitigation you invented, and then the gate is re-posted rather than built on** (`CLAUDE.md`, *A question is not a go*).

- **Platform-first is not optional.** Before writing any infrastructure — a notifier, dispatcher, event bus, cache, retry, scheduler, state broadcast, observer chain — name what the platform already ships and say why it doesn't fit. `NotificationCenter`, `URLSession`, SwiftUI environment, ASP.NET middleware, `IHostedService`, `IMemoryCache`, `Channel<T>`, `CancellationToken`. **Hand-rolled infrastructure where a platform primitive exists is the most expensive mistake this loop makes, and review never catches it** — the code is fine, it just shouldn't exist.
- **Precedent is not optional either, and it is a citation, not an impression.** Grep the corpus for the closest existing implementation of the thing you are about to write — the same *kind* of route and verb, return type, DTO shape and required-ness, provider method name and parameter order, user-facing string, audit event, test base — and give its `file:line`. Match it, or say in one line why this case genuinely differs. **"First of its kind" is legitimate only after you have looked; it is never the default.** What this stops is reading the three neighbouring files you happened to open and generalizing from them, which produces code that works, passes review, and does the same thing a third different way. `/slyno:conventions` sweeps for this afterwards; the gate is where it costs nothing. When checking the wording of a user-facing string, compare against the most **recently** written sibling — `git log` says which — because that is the current house voice, not the oldest example.
- **A user-facing string is checked against `CONTEXT.md`'s ubiquitous language before it is offered, and takes the punctuation of the strings beside it.** The glossary names the word and often names the ones to avoid, so a synonym that reads fine is still wrong. A sentence takes a full stop; a title, button or label does not — match the siblings on the screen, and fix a discrepancy you notice while you are there.
- **Open every file the plan will edit before posting the gate.** A plan built on a grep gates on a guess.
- **Before the gate, read only the repo.** Third-party behaviour — a library's docs, a vendor API, a CLI's flags — is checked after go.
- **Threading a dependency through layers is a smell, not a design.** If the approach involves passing something through three or more constructors, factories, or composition roots to reach one consumer, the platform almost certainly has the answer. Say what it is.
- **A parked item is named with its disposition — never counted.** "2 parked, none blocking" is unanswerable: it advertises that something exists and withholds what it is. Each carries *promoted into this plan* or a finding's disposition (*The findings gate*), and "Go" accepts them all at once. They ride in the report (*Hand off*), never in the PR body.
- **With no contract, skip the gate only for a genuinely trivial change** (a few lines in one file) — and say in one line that you're skipping it.

---

## Phase 1 — The grill-while-build loop

A PR builds the contract, or part of it split on a natural seam; you build it in **increments** — each a coherent step the user can see and react to. Don't front-load one giant grill, and don't build in silence.

### The scope stop

**Stop the moment the change outgrows the approach the user agreed to** — a mechanism that needed a layer you didn't name, a file you didn't expect to touch, a second thing being built to make the first one work.

Stopping means: name what's driving the growth, and present **the smallest thing that would still satisfy the acceptance criteria** — even if that means throwing away what's written. Then wait. Don't ask permission to keep going; present the smaller shape and let the user choose.

Don't count lines and don't estimate them. The question is whether the change is still the one that was agreed, not how big it got.

### The boundary — what the loop decides, and what it never does

Build-and-grill is **unbounded on presentation** and **bounded on capability**. Hold that line and a build stays what was agreed; lose it and it quietly becomes an unplanned feature.

- **Presentation — just build it.** Layout, spacing, transitions, animation, screen states and their empty/loading/error variants, wording, where an affordance sits, what a control is called, how a sheet dismisses. Grill only where *you* genuinely can't pick, and lead with your recommendation.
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
- The contract names a branch → create it from the default branch and push it.
- Already on a feature branch (resume) → use it, skip creation.
- On the default branch → run `sync-default` first, then derive a slug from the target (lowercase, spaces→`-`, strip non-`[a-z0-9-]`, ~40 chars). **Issue behind the run → prefix it `<number>-`** (`693-booked-rename-confirm-reasons`); no issue → bare slug. Create and push:
  ```bash
  git checkout -b <slug>
  git push -u origin <slug>
  ```
  **Don't confirm the name and don't announce it.**
- **Issue behind the run** → assign it (idempotent):
  ```bash
  gh issue edit <number> --add-assignee @me
  ```

### 3. Build the increment
Write it in the project's style — read the files you're touching first and match their patterns, naming, structure. (Formatting is auto-applied by the `dotnet-format-on-edit` hook; don't hand-format. The `no-code-comments` hook hard-blocks any write that adds a non-`TODO:` comment.) Keep production code clean of test-only concerns.

**Build the least that satisfies the criterion in front of you.** No abstraction with one implementation, no extension point nothing extends, no parameterisation nothing varies, no per-case branch where one choke point covers all cases. If a second caller shows up later, that's when the abstraction is earned.

### 4. Show it — in whatever harness this project uses
Validated by *seeing it*, not describing it. **Don't hardcode a tool — use the project's harness.** A contract naming a harness instance (a simulator by device id, a port) → drive that one only. Otherwise check `CONTEXT.md` for a recorded `UI testing:` / UI-harness note; if present, follow it. Otherwise detect, pick, and record the note as a breadcrumb:
- **Web / Blazor** → Playwright MCP (drive the flow, screenshot each state), or bUnit for component logic.
- **iOS / native** → the project's device tooling (Xcode MCP build/run + device hub capture) — resolve those tools via ToolSearch when the project is iOS.
- **CLI / library / pure logic** → run it, or a quick test, and show the output.
- **None available** → say so and describe the manual check; don't invent a harness.

Attach the renders inline for the eventual PR as async-review evidence. A horizontal slice has no screen — show the tests or the call output instead.

### 5. React and iterate
Show, get the reaction, fold it in, next increment.

- **A question about the screen says where it is** — the area, the screen, and which one when two share a name. *"I thought we were on a completely different part of the UI since we had 'check out' listed in two areas."*
- **A driver's note on wording or layout is never dropped by you** — it goes to the findings list.
- **A fix from a review pass that changes the screen re-sends the screenshot** before the PR opens.

When nothing is left to fold in, ask in one line: *Looks done — say "go" to prep for a PR.* Anything other than "go" is more work first.

### 6. Commit and push the increment
Commit per meaningful increment and push immediately — the user follows along remotely, and the branch squash-merges to one commit anyway. Match the repo's `git log` convention (`<area>: <what changed>`). No AI attribution, no co-author trailer. **Never review here** — the review pass happens once, in Phase 2, when the functionality has settled.

### Off-ramps (take them, don't sprawl)
- **The scope stop tripped** — see above. Present the smaller shape and wait.
- **A capability question surfaced** — see **The boundary**. Stop and ask; don't build it and report afterwards.
- **The build would falsify an ADR** — the **ADR gate** below. Stop and ask; never edit one mid-increment.
- **Out-of-scope finding** — the **findings gate** below. Note it, keep building, surface it at the end.
- **A discovery inside the approved plan** — not an off-ramp. Decided, not asked: state the assumption, apply it, flag it in one line. It stops the loop only if it changes a decision the user made.
- **The remaining work is genuinely new capability** — stop and ask, per **The boundary**. Applying the same change to more of the codebase is not that.

### The ADR gate — the body of an Accepted ADR is immutable

**You never edit an ADR's body. Not a paragraph, not a consequence line, not one word.** Only the `**Status:**` line ever changes, and a decision that changes gets a *new* superseding ADR the user asks for. There is no "the ADR was stale so I fixed it" path — see `adr-conventions.md`.

When the build would falsify one, **stop before touching either the ADR or the code that falsifies it** and put the three outcomes to the user in a few lines:

1. **Change the code to obey the rule** — the default, and usually right.
2. **He changes the decision** — then a new ADR supersedes the old.
3. **It was never a decision** — implementation or convention written into an ADR by mistake, per the refactor test.

Then wait. **Don't pick for him, and never invent a fourth outcome.** Writing a brand-new ADR is the same ask.

**Most builds touch zero ADRs.** One getting in the way is a signal: usually a **capability** slipped past the boundary, so ask about the capability first — the ADR question follows the answer. Never enumerate "the ADRs this touches" as a checklist; a forced inventory manufactures conflicts.

### The findings gate — surface, don't file

Out-of-scope findings **accumulate; they are never filed mid-build**. A finding that blocks the current plan is built; each other one that survives the gate rides in the report (*Hand off*) with the disposition you recommend — a new item under a named id when the contract has ids, a new tree, or an issue. **A finding you'd recommend dropping is dropped, and never reported.** The caller writes the rest wherever the user says.

**The report never goes in the PR body.** A PR body describes the change; a finding is a question awaiting the user's ruling, and parking it there logs it somewhere he never rules on.

**Nothing reaches the report until it has survived all four questions, and the default answer is drop:**

1. **Is it reachable?** Trace the callers. A defect no code path can trigger is not a finding — it's dropped, not downgraded.
2. **Does a user see it?** Wrong output, lost data, a blocked flow. If nobody outside the team would ever notice, it's a drop unless the contract's goal owns it.
3. **Can I fix it here?** Trivial *and* in a file this diff already touches → just fix it; it's in the diff and needs no log.
4. **Which disposition?** item / new tree / issue / drop, per the global `CLAUDE.md` bar.

Answer them **in the code, not from memory** — the check costs minutes and most candidates die on question 1. A finding you'd have to defend if he asked "is this real?" hasn't been verified yet. **A finding surfaced by a review agent, a linter, or any tool is a lead, not a result** — it enters this gate exactly like one you spotted yourself, and carries no presumption of being right.

**Only the user's yes puts a finding anywhere.** No `/slyno:quick-issue`, no `gh issue create`, no line appended to a standing tech-debt issue on your own initiative — he is solo, and every line you add costs him a triage he didn't ask for. The one exception is the trivial in-branch fix above.

---

## Phase 2 — Prep the PR (reviews, then PR)

When the user says "go" to prep, land it clean. Every review below runs, and the code-review suggestion is answered, before `gh pr create`. The review lives here, on your own diff, before he sees it. The `pr-review-gate` hook enforces it at `gh pr create`; run it proactively so fixes fold into the branch.

**A repo with its own `.claude/skills/pr-review/` skill runs a draft-PR review loop in CI.** There: steps 1–6 below still run, step 7 and the code-review suggestion are skipped, the PR opens as a draft, and the `pr-review-gate` hook lets it through. Every other repo keeps the flow as written.

**Order: review the working tree first, commit after.** Don't make a "wrap-up" commit on entering this phase — committing right before the reviews just forces a second commit+push for their fixes.

**Write your own findings list before any review runs, and don't show it to anyone.** Reviews here fan out to agents; going in with no position of your own means whatever comes back becomes the answer by default. With a prior, the fan-out is a *check* against what you already believe — agreement is confirmation, and a finding you didn't predict is the one to dig into hardest, not to forward fastest.

Then re-run **the findings gate** over everything the reviews return, before a word of it reaches the report. Same four questions. Expect to discard most of it: the agents cannot see reachability across the codebase, so they surface plausible shapes rather than live defects. Discarding a finding is the pass working, not the pass failing — and a withdrawal you can explain is worth more than a list he has to disprove.

1. **`/simplify`** — apply only what this build left behind (dead code, unused state, a duplicate helper) or what drifts from an existing sibling it cites by `file:line`. Everything else is taste: neither applied nor listed. While you're in the diff, two checks nothing else makes:
   - **Platform-first, once more** — of every piece of infrastructure this diff added, does the framework already ship it? The approach gate asked this before the code existed; ask it again now the code does. *"Delete this, the platform does it"* is the best finding in the pass.
   - **ADR immutability** — only when the diff touches `docs/adr/`. Any edit to an `Accepted` ADR's body is wrong; revert it and take the **ADR gate** above.
2. **`/security-review`** only when the diff touches auth/authz, money, tenancy, or PII/PHI. Serious / design-level → stop and surface, don't paper over.
3. **Contract check** — every acceptance criterion satisfied, nothing built beyond them, no `## Scope` DON'T crossed.
4. **Tests where they warrant it** — complex/branching logic, calculations, state, security, data integrity. Match the project's test conventions (read an existing test first). Build + tests green (`dotnet build`, `dotnet test`) — the `dotnet-verify-prepush` hook blocks the push otherwise. UI feel isn't unit-tested; the harness renders are its evidence.
5. **Re-shoot what a fix touched.** A review fix in a view or view model gets its screens re-shot in the project's harness and sent — the user approves on those, never by re-testing.
6. **Re-read the tests a fix touched.** A review fix that changes a signature, a dependency, or what a method reads gets its backing tests read again, not just re-run — a test that still passes can still be testing the old shape.
7. **Suggest `/code-review`** when the diff warrants it, except in a draft-loop repo. See below. What survived the findings gate waits for the report.

### The code-review suggestion

`/code-review` is user-invocable only — you can't run it, you **suggest** it. It goes here, immediately before the commit, so whatever survives folds into the one commit instead of forcing a second.

**Never suggest `--fix`.** It applies every finding before anyone has looked at one, which is why a review used to change the tree every single time. Without it the findings come back as a report and get triaged — and the reviewer is worth triaging, because it reads the diff and nothing else: it cannot see the contract, so it re-litigates decisions already made, and past `high` it is explicitly trading precision for coverage.

**Suggest when any one holds:** more than ~100 production lines, more than 4 files, or the diff carries real logic — branching, calculations, state, async/concurrency, data access. **Otherwise say nothing and commit.** Wiring, config, wording, layout, a mechanical change: a suggestion on every build is a suggestion the user stops reading.

One line, this shape:

> \<size + what kind of code, one clause\>. Suggest `/code-review medium` before I commit — or say "go" and I'll open the PR.

**Level: always `medium`.** `high` adds findings the reviewer isn't sure of. **Never suggest `high` or `ultra`.**

Then **wait**. He types the command → the review reports → you check each finding against the code and the contract, fix what survives, re-shoot any screen and re-read any test a fix touched, and name what you dropped and why → you resume at the commit below. "go" → commit now. Nothing else stalls here, and you never run the review pass twice.

**A finding survives if it produces a wrong result the user would see, or contradicts something already decided.** "Could be tighter" is the reviewer's taste, not a defect — say you dropped it and move on. Relaying an inflated finding costs a triage he did not need; applying one silently costs him a change he never asked for.

### Commit, push, open the PR
1. **One ship commit** — remaining increment work + all review fixes together. Match the repo's `git log` convention. No AI attribution, no co-author trailer.
2. **Push it immediately** — a commit is never left unpushed; the user reviews remotely.
3. **Write the PR body** (Write tool → scratchpad file `build_pr_body_<slug>.md`). Which shape depends on whether an issue is behind the run.

   **Issue behind the run → the issue is the body.** One line:
   ```markdown
   Closes #<n>
   ```
   The user reads the issue and the diff; anything you restate from the issue is a third copy he has to reconcile. Add **one** band, and only for a real deviation — the built thing changed direction or took a vastly different approach from what the issue described:
   ```markdown
   ## Deviation
   <what the issue said, what got built instead, why — a line or two>
   ```
   Cleanup, renames, small refactors, an AC met a slightly different way: not deviations. The diff shows those. A breaking public-interface change or a required `.sql` migration also earns a line — those are things the diff won't announce.

   **No issue (build-and-grill) → write the full body**, since nothing else describes the change. Sections omitted entirely when empty — a present section is a deliberate review signal, never padded with "None":
   ```markdown
   ## What & why
   <what got built and the reasoning>

   ## Decisions made mid-build
   <notable calls and why — omit if none>

   ## Breaking changes
   <public interface / API / DTO shape changes — omit if none>

   ## Migration
   <required `.sql` when the project has no migration tool — omit otherwise>
   ```
   Attach the harness renders inline with a one-line caption each, either shape.
4. **Open the PR ready for review** (non-draft — the user *is* the reviewer):
   ```bash
   gh pr create --title "<concise title>" --body-file <scratchpad path>
   ```
   In a draft-loop repo add `--draft` — the CI review reworks it until clear and marks it ready.

**Spike opt-out:** if the user calls it a throwaway spike, stop at push (branch on the remote, no PR) and hand them the branch name. Default is a PR.

### Hand off — the report
Surface CI state once:
```bash
gh pr checks <pr_number>
```
Green/pending → hand off. Failing → fix the named checks first; don't hand over a red PR. A draft skips CI, so a draft-loop hand-off says the draft is open and the review loop is running.

**The report is the hand-off, and the caller owns what happens to it** — a tree writes it into its nodes, an issue's caller updates the issue, a conversation reads it as chat. It is also handed back when the loop stops short: a scope stop, a spike, an abandoned run.

- **The PR** — its URL, or the branch on a spike.
- **Stopped at** — on a hand-back, the wait it stopped for and each screenshot's path.
- **Blockers asked**, each with its answer.
- **Logged questions**, each tagged with the contract id it came from — plain when the contract has none.
- **Findings** that survived the gate, numbered, each with its recommended disposition, ending in a question answerable with a number.

A section with nothing in it is omitted.

**Handed an item by `/slyno:tree` → the hand-off returns to the tree, not to the user:** write the report into it and pick up its *One item per session* steps, starting with the PR watch.

Then stop. **Never merge** — the user squash-merges from the app when satisfied. Review comments are `/slyno:work-pr`'s job.

---

## Phase rules
- Phase 0 ends when there's enough shared direction to write the first increment — not a full spec.
- **Phase 0.5 runs whenever no contract is behind the run.** Approach + platform primitive + precedent + scope + rejected alternative + "Go?", then wait. Skipped only for a trivial change, and said out loud. With a contract, it posts only on a deviation from it.
- **The precedent check survives every skip of that gate.** A trivial change, a `/slyno:work-pr` rework, a mid-loop increment that needs no gate — none of them licence writing a new shape without naming the existing one. The gate is where it is *reported*; the lookup itself is unconditional.
- The branch is created lazily at the first edit, never before, never confirmed.
- Phase 1 loops (grill → build → show → react → commit+push) until the user says "go" to prep for a PR.
- **The scope stop fires the moment the change outgrows the agreed approach** — not at a line count.
- Phase 2 ends when the diff is reviewed and the PR is open (or, on a declared spike, pushed).
- The review pass runs once per branch, in Phase 2, on the uncommitted working tree — never mid-loop, and never again because a PR hook blocked; re-run `gh pr create` instead. `/code-review medium` is suggested there, never run by you, and not at all in a draft-loop repo.
- Grill and build interleave — never one big upfront grill, never silent building.
- **A `ready` issue's Acceptance Criteria are the contract. Everything else it says is a hypothesis you own and are expected to beat.**
- Presentation is built without asking. **Capability, ADRs, and filing anything on GitHub are always asked** — in every phase, and never satisfied by reporting the change after making it.
- The agent never merges. Never nudge the user forward.
