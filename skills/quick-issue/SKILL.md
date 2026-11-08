---
name: quick-issue
description: Capture a finding in one shot from the current session — no exploration, no clarifiers, no approval gate — and gate it so hygiene never becomes a tracked issue. For when you're deep in a coding session, notice a bug or improvement, and say "log a quick issue" / "flag this for later". Findings that clear the bar (correctness, security, MVP-blocking, needs-a-decision) become a `planning` issue; everything else becomes one checklist line on the repo's standing tech-debt issue. The deep dive happens later via `/slyno:create-issue <number>` or `/slyno:create-epic`. Use as `/slyno:quick-issue` or `/slyno:quick-issue <one-liner>`.
user-invocable: true
arguments: summary (optional)
allowed-tools: Write, Bash(gh:*), Bash(git:*)
---

# Quick Issue

Fire-and-log. You're mid-session, something surfaced — a bug, a smell, an improvement — and the point is to **capture it and get back to work**, not to scope it. The full grill happens later, deliberately, in `/slyno:create-issue <number>` (upgrade) or `/slyno:create-epic`.

**The whole ethos: don't bloat the context.** No `CONTEXT.md` load, no Glob/Grep, no reading files, no decision tree. Everything you need is already in this session — the symptom you both just saw, the file you were in, the reasoning on the table. Serialize *that*. If it isn't in context, don't go find it — a one-line "to plan" bullet noting the gap is enough for future-you.

**No approval gate.** Invoking this skill *is* the approval. Take what's in context, capture it, print the URL. Don't present a draft and wait. Don't ask clarifiers. The only stop is a genuine blocker (no repo, not authed).

**But capture ≠ a new issue.** The user is solo: issues cost nothing to create and real time to triage, so this skill is *also* the gate that keeps hygiene out of the backlog. Step 0 decides where the finding lands, and most findings are one line on a list, not a GitHub object.

---

## Step 0 — Which bucket? (decide before anything else)

Answer from context alone — no exploration. **Default to tech debt.**

**A real issue** — only if the finding clears one of these:
- **Correctness** — it produces a wrong result, loses data, or corrupts state
- **Security** — auth/authz, tenant scoping, secrets, injection, PII
- **Blocks the MVP path** — something on the roadmap can't ship until it's fixed
- **Needs the user's decision** — a genuine fork only he can call

→ continue to Step 1.

**Tech debt** — everything else. Naming, structure, style, duplication, dead code, missing tests on code that works, "this could be cleaner", a refactor that changes no behavior. → **Tech-debt path** below. Don't agonize; when torn, this one.

**Neither** — the finding is already fixed, already tracked, or is a restatement of something in the current diff. Say so in one line and stop. Creating a duplicate is worse than dropping it.

> The bar is deliberately high. A backlog the user can't read is worse than losing a good-but-unimportant observation, and anything that genuinely matters resurfaces on its own.

### Tech-debt path

One checklist line on the repo's standing tech-debt issue — one GitHub object for all of it, forever.

Run **Step 1's identity calls first** (they're the auth/repo gate for every path), then find the standing issue — or create it once, idempotent:
```bash
gh issue list --label tech-debt --state open --limit 1 --json number,body
```

**Found** → read its `body`, append one line to the checklist, write the full updated body to the scratchpad as `tech-debt-body.md` (Write tool), then:
```bash
gh issue edit <number> --body-file <scratchpad path>
```

**Not found** → create it once:
```bash
gh label create tech-debt --color FEF2C0 --description "Standing hygiene list — no ordering, pick any" 2>/dev/null || true
gh issue create --title "Tech debt — standing list" --body-file <scratchpad path> --label tech-debt
```
Body is a heading plus the checklist, nothing else:
```
Hygiene findings logged during other work. No ordering — pick any line. Not MVP-blocking by construction; anything that becomes blocking gets promoted to its own issue.

- [ ] <finding> (`path/to/file.cs`) — <PR or branch it surfaced on>
```

The appended line is **one line**: what's wrong, where, and where it surfaced. No Summary section, no To Plan, no paragraph. If it needs a paragraph it was probably a real issue — re-check Step 0.

Print the issue URL and the line you added, then stop. Skip every step below.

## Search tools
None. This skill doesn't explore — that's the point. If you catch yourself wanting to Grep, you're in the wrong skill; the deep dive is `/slyno:create-issue`.

---

## Step 1 — Identity (the only setup)

Three parallel Bash calls, one roundtrip. Don't chain with `&&` — the compound shape prompts.
```bash
git rev-parse --show-toplevel
git remote get-url origin
git branch --show-current
```
Parse `owner/repo` from origin. Keep the branch for the parent guess.

`gh auth status` — unauthenticated → stop. No repo → stop. Those are the only stops.

---

## Step 2 — Draft the body from context (no questions)

Pull straight from the conversation: what surfaced, why it matters, enough to pick it up cold later. Use the seed one-liner if one was passed. **Write the body — don't show it for approval.**

```
## Summary
[The gist from context: what was noticed, why it matters, where it lives. A paragraph is plenty — enough that future-you resumes without re-deriving it. If a file/symbol came up in session, name it here; don't go hunting for more.]

**Bar:** [correctness | security | MVP-blocking | needs a decision] — [one clause on why]

## To Plan
- [what needs deciding or scoping later]
- [known unknown / gap you didn't chase]
```

The **Bar** line is mandatory and names which Step 0 criterion this cleared. It's how the user sorts a glance-read backlog, and writing it is the last chance to notice the finding is actually tech debt — if the clause feels like a stretch, it is: reroute to the tech-debt path.

Keep `## To Plan` short — it's a head-start for the later deep dive, not the deep dive. Title: concise, action-oriented, from context.

**Standalone or epic — never a hidden prerequisite.** From context alone, does this need another open issue done first? If yes, it is *not* a bare issue: add `Blocked by #N` as the body's first line and apply the `blocked` label in Step 4 (`gh label create blocked --color D93F0B --description "Waiting on another issue or an external decision" 2>/dev/null || true`). The user picks work by what looks fast, so an unmarked dependency is a trap. Don't explore to answer this — if the session didn't surface a prerequisite, treat it as standalone.

Write it to the session **scratchpad** (path in the *Scratchpad Directory* section of your prompt) as `quick-issue-body_<repo>.md` — plain name, no `mktemp`, no cleanup.

---

## Step 3 — Parent guess (cheap, never prompt)

If the branch matches `<number>-*`, try the native parent — one call:
```bash
gh api 'repos/{owner}/{repo}/issues/<number>/parent'
```
200 → link it in Step 4. 404 or no match → no parent, move on. **Never ask** the user about a parent — a quick log doesn't stop for that.

---

## Step 4 — Create and surface

The `planning` label must exist first (`gh` errors on unknown labels); create-if-missing is idempotent:
```bash
gh label create planning --color BFD4F2 --description "Flagged for a future planning session" 2>/dev/null || true
```

**Never apply `ready` here.** `ready` is the work-ready gate and only `/slyno:create-issue` earns it — a capture is by definition unscoped.

Create:
```bash
gh issue create --title "<title>" --body-file <scratchpad path> --label planning
```

If Step 3 found a parent, link as a native sub-issue:
```bash
gh api 'repos/{owner}/{repo}/issues/<new_number>' --jq .id
gh api 'repos/{owner}/{repo}/issues/<parent>/sub_issues' -X POST -F sub_issue_id=<child_id>
```

Print the URL in one line and stop. That's it — back to what you were doing.

- Resume the deep dive later with `/slyno:create-issue <number>` (raises it to work-ready).
- No `ready` label → `/slyno:start-coding <n>` won't treat it as a contract until `/slyno:create-issue <number>` certifies it. `planning` just says why.
