# skills

A collection of skills to help with building software.

## Install

```
/plugin marketplace add SlynoSolutions/skills
/plugin install slyno@slyno
```

Skills are invoked as `/slyno:<skill>`.

## How they fit together

The skills form a lifecycle: **ground → plan → build → review → sync**. Planning and building never chain in one context — every path from an issue to code runs through `/slyno:work-issue`, the single build loop. `/slyno:plan` is that stage — every walk ends in GitHub issues.

| Type | Skill | What it's for |
|---|---|---|
| Grounding | [`audit-context`](#audit-context) | Stress-test terms, land glossary changes and ADRs as issues |
| Planning | [`plan`](#plan) | Durable decision tree that lands a plan as GitHub issues |
| Planning | [`quick-issue`](#quick-issue) | Capture a finding or an idea mid-session in one shot |
| Building | [`work-issue`](#work-issue) | The build loop, from a `ready` issue to PR |
| Building | [`build`](#build) | A goal at a time: one build or many in one run, to PRs |
| Building | [`quick-code`](#quick-code) | A loose build with no issue, from idea to PR |
| Review | [`audit-conventions`](#audit-conventions) | Sweep code for drift from existing precedent |
| Utility | [`sync-default`](#sync-default) | Back to the default branch after a merge |

---

## Grounding

### audit-context

Audit project context and domain language — stress-test terminology against the codebase and the glossary, and land the glossary changes and ADR-worthy decisions as issues through `plan`. It changes nothing itself, so it can run again any time. Use to ground a repo that has no `CONTEXT.md` yet (it drafts a first glossary from the domain layer), or when terms conflict and you're introducing new concepts.

**Usage:** `/slyno:audit-context`

---

## Planning

### plan

Keep a durable decision tree for a software planning conversation. One question per turn with a recommended answer, and every decision, open branch and parked item flushed to `<repo>/.claude/trees/<slug>.md` — a file that survives `/clear`, so a capped question list never costs a branch. Always asks before resuming an existing tree, and adopts whatever the current conversation has already settled. A finished walk lands on GitHub — one issue per item, each carrying its part of the tree in a comment — or, on your ask, as one artifact page with the full tree at the bottom, and the local file is deleted; each issue builds with `/slyno:work-issue <n>`.

**Usage:** `/slyno:plan`, `/slyno:plan <number>` to resume from an issue, `/slyno:plan <artifact-url>` to resume from an artifact, or just talk — `pause` preps for a cold resume, `skip` parks a branch, `new` starts a fresh one.

### quick-issue

Capture a finding or an idea in one shot from the current session — no exploration, no clarifiers, no approval gate. It picks the label itself: a `planning` issue by default, a real thing to do, walked and built soon-ish via `/slyno:plan <number>`; an `idea` issue when you say idea or it's vague — any size, from a UI tweak to a hosting move, and it may never be done. `/slyno:plan` offers a ranked pick of open `planning` and `idea` issues on invoke, walks one when picked, and closes it when the walk lands.

**Usage:** `/slyno:quick-issue` or `/slyno:quick-issue <one-liner>`

---

## Building

### work-issue

The build loop, and the only one — grill the decisions code can't answer per increment, build it, show it in the project's harness, react, iterate, ship a PR. Auto-branches at the first line of code. A `ready` issue's Definition of Done is the contract; a not-ready one goes back to `/slyno:plan <n>`.

**Usage:**
- `/slyno:work-issue` — pick the next `ready` issue
- `/slyno:work-issue <number>` — build that issue

### build

Build toward a goal — an area, a set of issues or a described piece of work — as one build or many, each worked through to a PR by a subagent. It drafts the goal in one sentence, or asks when there is nothing to draft it from. It surveys what reaches the goal: `ready` issues are checked cold, issues still rough and work no issue covers are outlined with their open items and the call each will take, and what cannot be built is left out with its fix. One scope message shows the goal, the builds, the lanes they run in, the merge order, the deviations, the wording to approve and what is left out, and no builder launches until you say go. Each build then runs in its own subagent from a brief the orchestrator writes, in parallel from the default branch or stacked on the build it needs. A second subagent drives the simulator, browser or device and hands back the screenshots, so the orchestrator's context stays small. A builder never asks you anything; the orchestrator keeps one question open at a time. Each builder runs the same code review as `/slyno:work-issue` and fixes what it finds. Each PR is reported once its checks finish, and your reaction is the next round, sent back to the builder that built it. A final report gives the merge order, the builds that stopped, the decisions made and what is left of the goal, and offers to write those to their issues. What a run learns about the project's tools goes to `docs/build-lessons.md` in a PR of its own, and the next run starts from it. The run is the same for one build or a hundred.

**Usage:**
- `/slyno:build` — suggest a goal from the conversation or the open issues
- `/slyno:build <goal or area>` — "finish payments", "build world 2"
- `/slyno:build <number> <number> ...` — those issues

### quick-code

A loose build with no issue behind it — grill, build, show, react, iterate, ship a PR. For prototypes, POCs and UI ideas you only discover by building. Posts its own approach gate, then runs `/slyno:work-issue`'s build loop, reviews and PR included.

**Usage:**
- `/slyno:quick-code` — pick up the current conversation
- `/slyno:quick-code <title>` — start fresh

---

## Review

### audit-conventions

Sweep code against the precedent already in the repo — for each construct, find the closest existing implementation and report where the new code drifts from it. Use before writing a new surface, after a build lands, or when you suspect drift in DTO shapes, naming, route shapes, error wording, or domain language. Reports; never codifies.

**Usage:** `/slyno:audit-conventions`

---

## Utility

### sync-default

Switch to the default branch and pull latest after a PR has been merged.

**Usage:** `/slyno:sync-default`

---

## Per-project skills

To use a skill in a specific repo instead of globally:

```bash
cp -r plugins/slyno/skills/work-issue /path/to/your/project/.claude/skills/
```
