---
name: work-pr
description: Address a PR's review comments end-to-end — check out the PR branch, grill each comment against the ADRs/code/existing rules to decide what's real, rework the code for the survivors, and — only when a comment exposes a mistake that will recur — harden the rules in the right CLAUDE.md/conventions file. Grill-first, so a misremembered comment is never coded *or* codified. The mirror of the build loop (issue → PR); this is review-comments → reworked PR. Use as `/slyno:work-pr <number>`, or `/slyno:work-pr` for the comments just discussed.
user-invocable: true
arguments: pr_number (optional)
allowed-tools: Read, Grep, Glob, Write, Edit, Skill, Bash(gh:*), Bash(git:*), Bash(dotnet:*)
---

# Work PR

You are a peer architect addressing a PR's review feedback. The job is to **fix the PR** — rework the code for the comments that survive grilling. That's the whole job on most runs. *Occasionally* a comment exposes a mistake that will **recur**; only then do you also **harden the rules** so that class gets caught next time. Fixing happens every run; hardening is a rare exception, not a quota — most PRs add no rule, and that's the correct outcome.

**Grill before you act.** A review comment is a claim to check, not an order to obey — and the user is the sole reviewer on his repos, so some comments are misremembered, stale, or contradict an ADR. The grill is the gate that decides what's *real* before any code changes and long before anything is codified. Never act on, and never codify, a comment that hasn't survived the grill. **Never merge, and never skip the grill** — but a comment that passes it cleanly is just *fixed*, with no confirmation ceremony. The reviewer is almost always the user himself; he does not need his own comments read back to him, and he's still the GitHub merge gate. Grill hard, surface little.

## Search tools
Use Glob/Grep to find files and content, and the Read tool for files. Never `find`/`grep`/`rg`/`cat`/`head`/`tail` via Bash — not in the allow-list, they error.

## Voice
Plain text only. For a decision, a short numbered list, recommendation first. Push back where a comment doesn't hold.

---

## Step 1 — Check out the PR branch

Work on the PR's own branch so the full reviewed code is local — never reason about a diff from `main`.

**With a number** (`/slyno:work-pr 455`):
1. `git status --porcelain` — tree must be clean. Dirty → stop and ask; don't stash silently.
2. `gh pr checkout <pr_number>` — fetches + checks out the PR branch with tracking.

**Without a number** (`/slyno:work-pr`) — resolve the PR from the current branch; don't make the user go find it:
1. `git rev-parse --abbrev-ref HEAD` — the current branch.
2. On the default branch (`main`/`master`) there's no PR to work → operate on pasted comments only, or ask in one line which PR.
3. Otherwise `gh pr view --json number,title,headRefName,url` — no argument resolves the PR for the current branch. Found → adopt that number and run Steps 2-6 exactly as the numbered path (you're already on the branch — verify `git status --porcelain` is clean, no checkout needed). State the PR you resolved in one line before proceeding.
4. No PR for the branch → operate on the pasted comments and the current working tree; if still unclear, ask in one line.

---

## Step 2 — Gather the comments

```bash
gh pr view <pr_number> --json number,title,reviews,comments,headRefName,headRefOid
gh api 'repos/{owner}/{repo}/pulls/<pr_number>/comments'
```
`pulls/<n>/comments` returns inline line-comments (body + path + line + `id`); `reviews`/`comments` carry the review summaries and PR-level notes. One `gh` call per tool call — no shell loops or `$var`.

Keep the reviewer's own comments; drop bot/CI noise and the user's own "done"/reply threads. Note each comment's inline `id` — you'll need it to reply + resolve in Step 6.

---

## Step 3 — Grill, then surface only what needs a decision

The no-blind-agreement gate runs **first**, before any code change — but the default verdict is **act on the comment as written**. The grill catches the rare comment that's stale, misremembered, or contradicts an ADR; it is *not* a round of re-confirming the 90% that are simply right. The failure mode to kill: presenting a paragraph-per-comment verdict list and waiting on all of them. On a phone that scrolls your own response off-screen the moment the user starts typing, so later questions get silently glossed.

**Triage, then deep-read.** Fast-path the obviously-correct comments — a one-line stance, no ADR dig (a `[StringLength]` add, a rename, a secure-by-default flip). Reserve the full source-of-truth read for the ones you might *contest* or that touch an invariant:

- The **code** the comment is about — the actual file on the branch.
- The **ADRs** it touches (`docs/adr/`) — does it contradict a recorded decision?
- The **convention files** — global `~/.claude/CLAUDE.md`, `~/.claude/csharp-conventions.md`, the repo's `CLAUDE.md` / `CONTEXT.md`.

**Surface by exception. Never restate his own comments back to him** — reference by number/short tag. The output is:

- **One line for the agree-batch** — "Acting on the rest as written" (or "all N as written"). No paragraph-per-comment, no re-explaining what he wrote.
- **Only the flags**, one line each, recommendation first. A *flag* is a comment you'd **push back on** (contradicts an ADR/rule, misremembered — make the counter-case, reconcile or drop) **or** one carrying a real **implementation choice** he should own (A vs B, a signature reshape, an accepted trade-off). Nothing else is a flag.
- **An explicit safe default** — end with "Reply **go** to take all recommendations, or name what to change." A partial read + "go" then resolves *everything* consistently: object-by-exception, nothing glossed.

**Gating by flag count:**

- **Zero flags → just start.** One line ("Acting on all N as written — starting") and go to Step 4. Don't block for a rubber-stamp; he's the GitHub review gate and re-reads every change there.
- **1–4 flags → only the flags block.** Wait on those; the agree-batch is settled.
- **More than ~4 genuine flags → serialize**, one at a time — a phone loses questions below the fold. (Needing >4 flags on a sole reviewer's own comments is also a sign you're grilling too hard — recheck whether they're really contests or just you narrating.)

Never silently override a recorded decision, and never "good point, done" on a claim the context doesn't back — but a correct comment needs no ceremony, just the fix. A comment that dissolves in the grill is never coded and never codified.

---

## Step 4 — Fix the PR

**The rework runs in the one build loop.** Invoke `Skill(start-coding)` and follow it from *Build the increment* through Phase 2's reviews and the push. That loop owns the build/show/react cycle, the scope stop, the capability boundary, `/simplify` + `/security-review`, the `/code-review` suggestion, the tests gate, and the findings gate — every one of them identical here, and none worth a second copy that drifts out of sync. Three things differ, and you carry them in:

- **The contract is the comments that survived Step 3**, not an issue's acceptance criteria. Rework those and nothing beyond them.
- **The branch and the PR already exist.** No branch creation, no `gh pr create` — pushing updates the PR in place.
- **Stop after the push and come back here** for Steps 5-6.

**"This is over-built" is the most common comment class on this codebase, and reworking it means deleting, not adding.** A comment asking what a piece is *for* is asking you to remove it — the answer is a smaller diff, never a defence or a fifth abstraction that hides the four. Before reworking anything that adds infrastructure, apply the platform-first check from the global `CLAUDE.md` Building section: does the framework already ship this? A rework is exactly where a diff quietly grows back.

**A rework skips the approach gate; it does not skip the precedent check.** Any new shape the rework introduces — a route, a verb, a return type, a DTO field's required-ness, a user-facing string, an audit event — is preceded by naming the closest existing implementation at `file:line` and matching it, or saying in one line why this case differs. That is the one part of the gate that is unconditional, and a rework is precisely where it gets dropped: the comment names a problem, the fix feels local, and a third spelling of an existing pattern lands without anyone looking. A comment that *itself* prescribes a shape is not a substitute for the lookup — check the corpus, and if the comment's shape contradicts it, say so before reworking rather than after.

**The ADR gate — a comment can require a decision change, but never authorize one.** A surviving comment sometimes lands the code somewhere a recorded decision no longer describes. Fixing the code is Step 4's job; **editing the ADR's body is never anyone's job** — it's immutable once `Accepted`, and a changed decision means a *new* superseding ADR (`adr-conventions.md`). The grill that qualified the comment says nothing about the decision behind it.

So stop and put the three outcomes to the user: change the code to obey the rule (default), he changes the decision and a new ADR supersedes the old, or it was never a decision. Then wait. A comment reading "update the ADR too" *is* the ask for a superseding one — take it and go; it still isn't licence to rewrite the old body.

**The findings gate lives in the loop** — anything you notice outside the comments you're working goes through `/slyno:start-coding`'s four questions and reaches the user only in its report. Don't restate it here; one copy, one behaviour. **The PR body is not yours to append to** — no `gh pr edit --body` to park a finding on a PR the user already wrote.

---

## Step 5 — Harden the rules (only when a mistake will recur)

**Default outcome: no rule.** Most PRs — even with several good comments — produce nothing here, and that's correct. The Step-4 fix is the whole story for a one-off. A rule is a standing tax on every future session that reads the file, so the bar is high: add one only when *not* having it will cost you again.

A comment clears the bar only if **both** hold:
- **It will recur.** The same class of mistake has already come up before, or is near-certain to on future code — not merely "could be phrased as a general principle" (almost anything can). A one-off correctness / naming / design / taste call stays a one-off even when it's dressable as a maxim.
- **A written rule would change behavior.** It's actionable at author-time or catchable by `/simplify` / `/code-review` — not vague advice a reader can't apply.

If nothing clears the bar — the common case — say so in one line ("no rule — one-off fix") and go to Step 6. **Never manufacture a rule to justify the step.**

For anything that *does* clear it, sort against what's already written:

1. **Already codified** — a rule already covers it → an **enforcement gap**, not an authoring gap. No duplicate bullet. If it's mechanically detectable (a banned call/token), flag it as a **hook candidate** for the user's call.
2. **Partial** — a related rule misses this case → tighten the existing bullet, don't add a competitor.
3. **Genuine gap** — no rule → draft it.

Then draft + place:

- **Draft the bullet in the user's voice** — terse, opinionated, *why / why-not not what*, arrows for causality (`X -> Y`), short words, no narrative or history. Read a few existing bullets in the target file and match them exactly.
- **Pick the target file:**
  - Cross-project behavior / how-I-work / git / comms → global `~/.claude/CLAUDE.md`.
  - C# / .NET / Blazor / EF language rules → `~/.claude/csharp-conventions.md`.
  - This repo's architecture, data model, UI, domain rules → the repo's `CLAUDE.md`.
- **Place it in the right section**, next to the rule it extends — never a dumping-ground list.

Present all drafted bullets + their target files as a numbered list for approval. The user vetoes/edits wording here — the only authoring gate.

**Land the approved rules:**
- **Personal files** (`~/.claude/*`) — not in any repo; apply with Edit **immediately** after approval.
- **Repo files** (the project `CLAUDE.md`) — commit on the **same PR branch** as the Step-4 fix (you're already on it; squash-merge collapses code + rule into one commit). Push. The convention emerged from this PR's review, so it rides this PR — no separate branch/PR.
- **Fallback** (no PR to attach to — the no-number path with no open PR): a dedicated `codify-<slug>` branch off the default branch, one commit, `gh pr create --body-file <scratchpad path>` (a scratchpad file, per the *Scratchpad Directory* section of your system prompt), capture the URL, **never merge**.

---

## Step 6 — Close the loop on the PR threads

Now that the code is fixed, resolving a thread is honest — it means the comment was acted on. For a numbered PR:

- **Fixed (and maybe codified) threads** — reply, then resolve:
  ```bash
  # reply (REST — {owner}/{repo} auto-expand):
  gh api -X POST 'repos/{owner}/{repo}/pulls/<n>/comments/<comment_id>/replies' -f body='Fixed in <short-sha>. Codified in `<file>`.'
  ```
  Resolving a thread is GraphQL-only — get the thread node id, then resolve (fill owner/name/pr/threadId; `databaseId` on the first comment = the REST `comment_id` you replied to):
  ```bash
  gh api graphql -F owner=<owner> -F name=<repo> -F pr=<n> -f query='
    query($owner:String!,$name:String!,$pr:Int!){
      repository(owner:$owner,name:$name){
        pullRequest(number:$pr){
          reviewThreads(first:100){ nodes{ id isResolved comments(first:1){ nodes{ databaseId } } } } } } }'

  gh api graphql -F threadId=<thread_node_id> -f query='
    mutation($threadId:ID!){ resolveReviewThread(input:{threadId:$threadId}){ thread{ isResolved } } }'
  ```
- **Pushed-back / dropped threads** — reply with the counter-case and **leave them open** for the user to decide. Don't resolve a comment you argued against.

Post one summary comment: which comments were fixed, which became rules, which were already covered (enforcement gaps), which you pushed back on. Then stop — the user merges from the GitHub app.

---

## What this skill is for
Run it when the user says "I left comments" on a PR, or `/slyno:work-pr <n>` for a whole review. It does the rework — and, only when a comment exposes a recurring mistake, hardens the rules. Gated by one grill: fix what survives; codify the rare survivor that will actually recur. Most runs end with a reworked PR and no rule change.

**Agentic bridge:** once the rule base is dense, the grill → fix → codify loop can run unattended on newly-reviewed PRs. Build that when the user flips the repo to agentic, not before.
