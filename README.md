# skills
A collection of skills to help with building software.

## Install

```
/plugin marketplace add SlynoSolutions/skills
/plugin install slyno@slyno
```

Skills are invoked as `/slyno:<skill>`.

## Skills

The skills form a lifecycle: ground the domain, plan, author issues, build, review, sync. Authoring and building never chain in one context — every path from an issue to code runs through `/slyno:start-coding`, the single build loop. `/slyno:tree` runs *underneath* the lifecycle rather than at a point in it — it is the question-and-answer discipline plus the durable ledger the other skills write to.

### audit-domain

Audit project context and domain language — build or update the glossary, stress-test terminology against the codebase, and record decisions as ADRs. Use to ground a repo that has no `CONTEXT.md` yet (it drafts a first glossary from the domain layer), or when terms conflict and you're introducing new concepts.

Usage: `/slyno:audit-domain`

### tree

Keep a durable decision tree for a software planning or build conversation. One question per turn with a recommended answer, and every decision, open branch and parked item flushed to `<repo>/.claude/trees/<slug>.md` — a file that survives `/clear`, so a capped question list never costs a branch. Always asks before resuming an existing tree, adopts whatever the current conversation has already settled, and stays live through the build. Auto-invokes on software planning and build talk; never on anything else.

Usage: `/slyno:tree`, or just talk — `show` prints it, `skip` parks a branch, `new` starts a fresh one, `done` closes one.

### grill-me

Interview you relentlessly about a plan or design until you reach shared understanding — walking each branch of the decision tree, recommending an answer at every step.

**Superseded by `/slyno:tree`**, which does the same interview and writes the branches down instead of holding them in context. Kept on disk for standalone use; nothing references it.

Usage: `/slyno:grill-me`

### create-epic

Plan a feature as a GitHub tracking issue with native sub-issues. Explores the code, shapes the plan in the tracking-issue body itself (durable across `/clear` and fresh clones), and creates placeholder children that get blueprinted later, one at a time, via `/slyno:create-issue <number>`. Supports resume.

Usage: `/slyno:create-epic` or `/slyno:create-epic <number>` to resume

### create-issue

Create a single, well-formed GitHub issue from the current repo context — grilled on what we're doing, why, and how we'll know it's done, never on how to build it. Also upgrades an existing thin or stale issue in place when given a number, checking first that the work is still needed at all.

Usage: `/slyno:create-issue`, `/slyno:create-issue <one-liner>`, or `/slyno:create-issue <number>`

### quick-issue

Capture a finding in one shot from the current session — no exploration, no clarifiers, no approval gate — gated so hygiene never becomes a tracked issue. A finding that clears the bar (correctness, security, MVP-blocking, needs a decision) becomes a `planning` issue; everything else becomes one checklist line on the repo's standing tech-debt issue. The deep dive happens later via `/slyno:create-issue <number>` or `/slyno:create-epic`.

Usage: `/slyno:quick-issue` or `/slyno:quick-issue <one-liner>`

### start-coding

The build loop, and the only one — grill the decisions code can't answer per increment, build it, show it in the project's harness, react, iterate, ship a PR. Auto-branches at the first line of code. Runs with or without an issue behind it: a `ready` issue's acceptance criteria are the contract, and a not-ready one is offered as a baseline build (for UI/UX you only discover by building).

Usage: `/slyno:start-coding` (pick up the current conversation), `/slyno:start-coding <title>` (fresh), or `/slyno:start-coding <number>` (an issue as the contract or the baseline)

### work-pr

Address a PR's review comments end-to-end — check out the branch, grill each comment against the ADRs, code, and existing rules to decide what's real, rework the survivors, and (only when a comment exposes a recurring mistake) harden the rules. The mirror of `/slyno:start-coding <number>`: review comments → reworked PR.

Usage: `/slyno:work-pr <number>` or `/slyno:work-pr` for the comments just discussed

### sync-default

Switch to the default branch and pull latest after a PR has been merged.

Usage: `/slyno:sync-default`

### caffeinate

Toggle a system-wide stay-awake assertion on this Mac (power + lid open). The display still sleeps.

Usage: `/slyno:caffeinate`

### Per-project skills

To use a skill in a specific repo instead of globally:

```bash
cp -r skills/start-coding /path/to/your/project/.claude/skills/
```
