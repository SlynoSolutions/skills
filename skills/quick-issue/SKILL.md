---
name: quick-issue
description: Capture a finding in one shot from the current session — no exploration, no clarifiers, no approval gate — as its own `planning` issue. An issue is a real thing to do, walked and built soon-ish. For when you're deep in a session, notice a bug or improvement, and say "log a quick issue" / "flag this for later". The walk happens later via `/slyno:tree <number>`. Use as `/slyno:quick-issue` or `/slyno:quick-issue <one-liner>`.
user-invocable: true
arguments: summary (optional)
allowed-tools: Write, Bash(gh:*), Bash(git:*)
---

# Quick Issue

Fire-and-log. You're mid-session, something surfaced — a bug, a smell, an improvement — and the point is to **capture it and get back to work**, not to scope it. The walk happens later, deliberately, in `/slyno:tree <number>`.

**The whole ethos: don't bloat the context.** No `CONTEXT.md` load, no Glob/Grep, no reading files, no decision tree. Everything you need is already in this session — the symptom you both just saw, the file you were in, the reasoning on the table. Serialize *that*. If it isn't in context, don't go find it — the walk will.

**No approval gate.** Invoking this skill *is* the approval. Take what's in context, capture it, print the URL. Don't present a draft and wait. Don't ask clarifiers. The only stop is a genuine blocker (no repo, not authed).

**No bar.** Every finding is captured as its own issue, at any size.

## Search tools
None. This skill doesn't explore — that's the point. If you catch yourself wanting to Grep, you're in the wrong skill; the walk is `/slyno:tree`.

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

## Step 2 — Draft the body from context (no questions)

No headings. A sentence or a few: what the user typed, plus what this session's context — a tree walk included — says it means. Just enough to start planning a real thing to do, never a plan. **Write the body — don't show it for approval.**

The last line is the origin: `Created while planning <ref>` or `Created while building <ref>`, where `<ref>` is the session's issue (`#N`), else its PR, else the tree title or branch. Omit it only when the capture is the session's first ask.

Title: concise, from context.

Write it to the session **scratchpad** (path in the *Scratchpad Directory* section of your prompt) as `quick-issue-body_<repo>.md` — plain name, no `mktemp`, no cleanup.

---

## Step 3 — Create and surface

The `planning` label must exist first (`gh` errors on unknown labels); create-if-missing is idempotent:
```bash
gh label create planning --color BFD4F2 --description "Flagged for a future planning session" 2>/dev/null || true
```

**Never apply `ready` here.** `ready` is the work-ready gate and only `/slyno:tree` earns it, at landing — a capture is by definition unscoped.

Create:
```bash
gh issue create --title "<title>" --body-file <scratchpad path> --label planning
```

Print the URL in one line and stop. That's it — back to what you were doing.

- Resume later with `/slyno:tree <number>` — its landing sets any blockers and applies `ready`, which `/slyno:start-coding <n>` needs before it treats the issue as a contract. `planning` just says why.
