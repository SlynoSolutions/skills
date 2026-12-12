---
name: quick-issue
description: Capture a finding or an idea in one shot from the current session — no exploration, no clarifiers, no approval gate. A finding becomes a `planning` issue, a real thing to do, walked and built soon-ish; an idea of any size, from a UI tweak to a hosting move, becomes an `idea` issue that may never be done. For when you're deep in a session and say "log an issue" / "flag this for later", or "log an idea" / "save this idea for later". The walk happens later via `/slyno:plan`. Use as `/slyno:quick-issue` or `/slyno:quick-issue <one-liner>`.
user-invocable: true
arguments: summary (optional)
allowed-tools: Write, Bash(gh:*), Bash(git:*)
---

# Quick Issue

Fire-and-log. You're mid-session, something surfaced — a bug, a smell, an improvement, an idea — and the point is to **capture it and get back to work**, not to scope it. The walk happens later, deliberately, in `/slyno:plan`.

**The whole ethos: don't bloat the context.** No `CONTEXT.md` load, no Glob/Grep, no reading files, no decision tree. Everything you need is already in this session — the symptom you both just saw, the file you were in, the reasoning on the table. Serialize *that*. If it isn't in context, don't go find it — the walk will.

**No approval gate.** Invoking this skill *is* the approval. Take what's in context, capture it, print the URL. Don't present a draft and wait. Don't ask clarifiers — the label included. The only stop is a genuine blocker (no repo, not authed).

**No bar.** Every capture is its own issue, at any size.

## Search tools
None. This skill doesn't explore — that's the point. If you catch yourself wanting to Grep, you're in the wrong skill; the walk is `/slyno:plan`.

---

## Step 1 — Identity (the only setup)

Three parallel Bash calls, one roundtrip. Don't chain with `&&` — the compound shape prompts.
```bash
git rev-parse --show-toplevel
git remote get-url origin
git branch --show-current
```
Parse `owner/repo` from origin. Keep the branch for the origin line.

`gh auth status` — unauthenticated → stop. No repo → stop. Those are the only stops.

---

## Step 2 — Pick the label (no question)

- **`planning`** — the default: the session has context and a real direction. *"Most often it will be a quick issue so default to that."*
- **`idea`** — the user says idea, or what's captured is vague. *"The user will most likely tell you if it's an idea."*

---

## Step 3 — Draft the body from context

No headings. A sentence or a few: what the user typed, plus what this session's context — a tree walk included — says it means. Just enough to start planning — a real thing to do, or an idea that may never be done — never a plan.

The last line is the origin: `Created while planning <ref>` or `Created while building <ref>`, where `<ref>` is the session's issue (`#N`), else its PR, else the tree title or branch. Omit it only when the capture is the session's first ask.

Title: concise, from context.

Write it to the session **scratchpad** (path in the *Scratchpad Directory* section of your prompt) as `quick-issue-body_<repo>.md` — plain name, no `mktemp`, no cleanup.

---

## Step 4 — Create and surface

The label must exist first (`gh` errors on unknown labels); create-if-missing is idempotent — run the one you picked:
```bash
gh label create planning --color BFD4F2 --description "Flagged for a future planning session" 2>/dev/null || true
gh label create idea --color D4C5F9 --description "Idea - not planned yet, plan with /slyno:plan" 2>/dev/null || true
```

**Never apply `ready`.** It is the work-ready gate and only `/slyno:plan` earns it, at landing — a capture is by definition unscoped.

Create:
```bash
gh issue create --title "<title>" --body-file <scratchpad path> --label <planning|idea>
```

Print the URL in one line and stop — back to what you were doing. The walk picks it up later:
- **`planning`** — `/slyno:plan <number>`; its landing sets any blockers and applies `ready`, which `/slyno:work-issue <n>` needs before it treats the issue as a contract. `planning` just says why.
- **`idea`** — `/slyno:plan` offers a ranked pick of open `planning` and `idea` issues on invoke and walks one when picked, closing it when the walk lands.
