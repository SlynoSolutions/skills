---
name: quick-idea
description: Capture an idea in one shot from the current session — any size, from a UI tweak to a hosting move — as an `idea` issue. An idea may never be done. No exploration, no clarifiers, no approval gate. For when the user says "log an idea" / "save this idea for later". `/slyno:tree` walks it later and closes it when the walk lands. Use as `/slyno:quick-idea` or `/slyno:quick-idea <one-liner>`.
user-invocable: true
arguments: summary (optional)
allowed-tools: Write, Bash(gh:*), Bash(git:*)
---

# Quick Idea

Fire-and-log. An idea surfaced — as small as square corners instead of rounded, as big as moving all hosting — and the point is to **keep it and get back to work**, not to plan it. The walk happens later, in `/slyno:tree`, against the code as it stands then.

**Don't bloat the context.** No `CONTEXT.md` load, no Glob/Grep, no reading files. Everything you need is already in this session. Serialize *that*.

**No approval gate.** Invoking this skill *is* the approval. Capture it, print the URL. Don't present a draft and wait. Don't ask clarifiers. The only stop is a genuine blocker (no repo, not authed).

**No bar.** Any idea at any size is captured.

## Search tools
None. This skill doesn't explore — that's the point.

---

## Step 1 — Identity (the only setup)

Two parallel Bash calls, one roundtrip. Don't chain with `&&` — the compound shape prompts.
```bash
git rev-parse --show-toplevel
git remote get-url origin
```

`gh auth status` — unauthenticated → stop. No repo → stop. Those are the only stops.

---

## Step 2 — Draft the body from context (no questions)

No headings. A sentence or a few: what the user typed, plus what this session's context — a tree walk included — says it means. Just enough to start planning an idea that may never be done, never a plan. **Write the body — don't show it for approval.**

The last line is the origin: `Created while planning <ref>` or `Created while building <ref>`, where `<ref>` is the session's issue (`#N`), else its PR, else the tree title or branch. Omit it only when the capture is the session's first ask.

Title: concise, from context.

Write it to the session **scratchpad** (path in the *Scratchpad Directory* section of your prompt) as `quick-idea-body_<repo>.md` — plain name, no `mktemp`, no cleanup.

---

## Step 3 — Create and surface

The `idea` label must exist first (`gh` errors on unknown labels); create-if-missing is idempotent:
```bash
gh label create idea --color D4C5F9 --description "Idea - not planned yet, plan with the tree skill" 2>/dev/null || true
```

**Never apply `ready`.** An idea is unplanned by definition.

Create:
```bash
gh issue create --title "<title>" --body-file <scratchpad path> --label idea
```

Print the URL in one line and stop — back to what you were doing. `/slyno:tree` lists open `idea` issues on invoke and walks one when picked.
