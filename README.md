# skills

A collection of skills to help with building software.

## Install

```
/plugin marketplace add SlynoSolutions/skills
/plugin install slyno@slyno
```

Skills are invoked as `/slyno:<skill>`.

## How they fit together

The skills form a lifecycle: **ground → plan → build → review → sync**. Planning and building never chain in one context — every path from an issue to code runs through `/slyno:start-coding`, the single build loop. `/slyno:tree` is the plan stage — every walk ends in GitHub issues.

| Type | Skill | What it's for |
|---|---|---|
| Grounding | [`audit-domain`](#audit-domain) | Stress-test terms, land glossary changes and ADRs as issues |
| Planning | [`tree`](#tree) | Durable decision tree that lands a plan as GitHub issues |
| Planning | [`quick-issue`](#quick-issue) | Capture a finding mid-session in one shot |
| Planning | [`quick-idea`](#quick-idea) | Capture an idea of any size as an `idea` issue |
| Building | [`start-coding`](#start-coding) | The build loop, from a `ready` issue to PR |
| Building | [`quick-code`](#quick-code) | A loose build with no issue, from idea to PR |
| Review | [`work-pr`](#work-pr) | Address a PR's review comments end-to-end |
| Review | [`conventions`](#conventions) | Sweep code for drift from existing precedent |
| Utility | [`sync-default`](#sync-default) | Back to the default branch after a merge |
| Utility | [`caffeinate`](#caffeinate) | Keep this Mac awake with the lid open |

---

## Grounding

### audit-domain

Audit project context and domain language — stress-test terminology against the codebase and the glossary, and land the glossary changes and ADR-worthy decisions as issues through `tree`. It changes nothing itself, so it can run again any time. Use to ground a repo that has no `CONTEXT.md` yet (it drafts a first glossary from the domain layer), or when terms conflict and you're introducing new concepts.

**Usage:** `/slyno:audit-domain`

---

## Planning

### tree

Keep a durable decision tree for a software planning conversation. One question per turn with a recommended answer, and every decision, open branch and parked item flushed to `<repo>/.claude/trees/<slug>.md` — a file that survives `/clear`, so a capped question list never costs a branch. Always asks before resuming an existing tree, and adopts whatever the current conversation has already settled. A finished walk lands on GitHub — one issue per item, each carrying its part of the tree in a comment — or, on your ask, as one artifact page with the full tree at the bottom, and the local file is deleted; each issue builds with `/slyno:start-coding <n>`.

**Usage:** `/slyno:tree`, `/slyno:tree <number>` to resume from an issue, `/slyno:tree <artifact-url>` to resume from an artifact, or just talk — `pause` preps for a cold resume, `skip` parks a branch, `new` starts a fresh one.

### quick-issue

Capture a finding in one shot from the current session — no exploration, no clarifiers, no approval gate — as its own `planning` issue: a real thing to do, walked and built soon-ish. The walk happens later via `/slyno:tree <number>`.

**Usage:** `/slyno:quick-issue` or `/slyno:quick-issue <one-liner>`

### quick-idea

Capture an idea in one shot — any size, from a UI tweak to a hosting move — as an `idea` issue that may never be done, never a plan. No exploration, no clarifiers, no approval gate. `/slyno:tree` lists open ideas on invoke, walks one when picked, and closes it when the walk lands.

**Usage:** `/slyno:quick-idea` or `/slyno:quick-idea <one-liner>`

---

## Building

### start-coding

The build loop, and the only one — grill the decisions code can't answer per increment, build it, show it in the project's harness, react, iterate, ship a PR. Auto-branches at the first line of code. A `ready` issue's acceptance criteria are the contract; a not-ready one goes back to `/slyno:tree <n>`.

**Usage:** `/slyno:start-coding <number>`

### quick-code

A loose build with no issue behind it — grill, build, show, react, iterate, ship a PR. For prototypes, POCs and UI ideas you only discover by building. Posts its own approach gate, then runs `/slyno:start-coding`'s build loop, reviews and PR included.

**Usage:**
- `/slyno:quick-code` — pick up the current conversation
- `/slyno:quick-code <title>` — start fresh

---

## Review

### work-pr

Address a PR's review comments end-to-end — check out the branch, grill each comment against the ADRs, code, and existing rules to decide what's real, rework the survivors, and (only when a comment exposes a recurring mistake) harden the rules. The mirror of `/slyno:start-coding <number>`: review comments → reworked PR.

**Usage:** `/slyno:work-pr <number>`, or `/slyno:work-pr` for the comments just discussed

### conventions

Sweep code against the precedent already in the repo — for each construct, find the closest existing implementation and report where the new code drifts from it. Use before writing a new surface, after a build lands, or when you suspect drift in DTO shapes, naming, route shapes, error wording, or domain language. Reports; never codifies.

**Usage:** `/slyno:conventions`

---

## Utility

### sync-default

Switch to the default branch and pull latest after a PR has been merged.

**Usage:** `/slyno:sync-default`

### caffeinate

Toggle a system-wide stay-awake assertion on this Mac (power + lid open). The display still sleeps.

**Usage:** `/slyno:caffeinate`

---

## Per-project skills

To use a skill in a specific repo instead of globally:

```bash
cp -r plugins/slyno/skills/start-coding /path/to/your/project/.claude/skills/
```
