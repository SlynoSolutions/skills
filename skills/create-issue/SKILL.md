---
name: create-issue
description: Create a single, well-formed GitHub issue from the current repo context — grilled on what we're doing, why, and how we'll know it's done. Never on how to build it. Also upgrades an existing thin/stale issue in place when given a number, checking first that the work is still needed at all. For boy-scouting and follow-ups that deserve a real ticket. To just *flag* something mid-session without scoping it, that's `/slyno:quick-issue`; for a multi-issue feature, `/slyno:create-epic`. Use as `/slyno:create-issue`, `/slyno:create-issue <one-liner>`, or `/slyno:create-issue <number>`.
user-invocable: true
arguments: summary, issue number, several issue numbers, or --convert <label>
allowed-tools: Read, Grep, Glob, Write, Bash(gh:*), Bash(git:*), Skill(quick-issue), Skill(tree)
---

# Create Issue

Single-issue creation — no plan file, no batching, no sub-issue tree. One issue, grilled on the band the user signs. Two modes:

- **Work-ready** (default): interview the user until the outcome is nailed — what we're doing, why, and how we'll know it's right.
- **Upgrade** (`/slyno:create-issue <number>`): an issue already exists but is thin or stale. Establish it's still worth doing, then raise it to standard and write the upgrade back **in place**.

**This skill always fully specs the *outcome*.** If the user just wants to *flag* something for later without scoping it — "log a quick issue", "flag this", "capture this for later" — that's `/slyno:quick-issue`, not this. Don't do a slimmed-down create here; hand off (see Determine mode).

---

## The line this skill does not cross

**An issue states the outcome. It never states the mechanism.**

This is the whole design. An issue authored before anyone has read the code and tried the change cannot know how the change should be built — and an issue that says how anyway hands the implementer a guess wearing the authority of a spec. The implementer then builds it verbatim, because that is what a spec is for. That failure has a shape: threaded dependencies where a platform primitive existed, per-case wiring where one choke point sufficed, four hundred lines where seventy were needed.

So:

- **In bounds:** what changes for a user of the system, why it matters, what "done" looks like as a checkable statement, what's explicitly out, hard invariants the change must not break.
- **Out of bounds:** file paths, class or method names, which type constructs what, how a dependency reaches its consumer, injection mechanism, a list of files to touch, a list of files to read, pseudo-code, "add a flag to X", "extend Y with Z". **None of it, not as a suggestion, not as orientation, not in a nested detail block.**

The Summary is prose and may name a surface in plain English — "the app's HTTP layer", "the booking screen", "the schedule import" — because that's what the change is *about*. The moment it names a path or a symbol it has become a parts list.

**The implementer finds the code. That is cheap, it is their job, and unlike a file list written today it cannot be wrong next month.**

**The one exception is a constraint that is expensive to get wrong** — schema shape, money representation, auth, tenant scoping, a hard "no new packages". Those go in `## Constraints` as invariants ("money is `decimal(10,2)`", "every query is tenant-scoped"), never as wiring. If you can't phrase it as something that must remain true, it isn't a constraint — it's a mechanism, and it doesn't go in.

---

## What every issue must be

Three things at once. Every skill that creates, audits, or works an issue holds this same bar — keep the vocabulary identical:

- **Readable** — the body reads like a short article: prose, real sentences, what it is and why it matters. No file paths, no line numbers, no symbol names.
- **Approvable** — Summary → Acceptance Criteria → Scope → Dependencies is a contract the user can sign off on without reading the code, on a phone.
- **Checkable** — **the bar: could the user tell, from the Acceptance Criteria alone, whether the finished thing is right?** If an AC can only be judged by reading the diff, it isn't an AC. If the finished work could satisfy every AC and still be the wrong thing, the ACs are incomplete — keep grilling.

There is no fourth bar about the agent implementing without asking questions. **That bar is retired.** It was unmeetable in principle — you cannot spec an implementation nobody has tried — and grilling toward it manufactured mechanism decisions that nobody actually made. Mechanism questions get answered at the code, by the person reading it, in the build.

**Work-ready signal — the `ready` label, nothing else.** `/slyno:start-coding <n>` builds an issue as its contract only if it carries `ready`; the label's presence *is* the gate (no banner, no body sentinel). **Not-ready is the default and it fails closed:** an issue born anywhere — this skill, `/slyno:quick-issue`, `/slyno:create-epic`, the GitHub UI, a drive-by `gh issue create` — is a planning draft until something explicitly certifies it. Apply `ready` only when: `## Open Questions` is empty, every decision in the approve band is made, and the Checkable bar is cleared.

**No ADR cross-check.** Earlier versions required every issue to enumerate the ADRs it touches, mark each *upholds / falsifies / silent*, and pre-write replacement wording for falsifications — as a precondition of `ready`. That requirement is deleted. It was the same machine as the retired no-guessing bar: demand an answer from someone who hasn't read the code yet and one gets manufactured, and here the manufactured answer also pre-authorised an ADR rewrite at build time. **Most issues touch zero ADRs.** An issue that genuinely needs a recorded decision changed is making a decision — say so in plain text and let the user decide, in the conversation, before the issue is written. Otherwise leave ADRs alone; the build-time gate in `adr-conventions.md` handles the rest.

Two labels say *why* an issue isn't ready. Neither gates on its own — the missing `ready` already did that:
- `planning` — captured but not yet scoped (`/slyno:quick-issue` captures, `/slyno:create-epic` holds it while an epic is in flight and on any child it captures).
- `blocked` — waiting on an external decision, or on another issue in this backlog. `/slyno:start-coding <n>` stops cold on it rather than offering a baseline build.

(`scoping` is retired — a parked Open Question is just an issue without `ready`. Strip it wherever an old issue still carries it.)

**An issue never carries a hidden prerequisite.** The user is solo and picks work by what looks fastest to close, so an issue that silently needs another one done first is a trap he walks into mid-build. Before finalizing, ask whether this can be picked up cold and worked to completion on its own:
- **Yes** → the default, and worth designing toward — prefer a slightly larger self-contained issue over two that must be ordered.
- **No** → give it `Blocked by #N` as the body's first line plus the `blocked` label. Never leave the order implicit in the prose.

## Search tools

Use Glob to find files and Grep to search content. Never use `find`, `grep`, `rg`, `cat`, `head`, or `tail` via Bash — those aren't in the allowed list and will error.

**Scratch files:** Write intermediate files (issue bodies) into your session **scratchpad** directory — the absolute path in the *Scratchpad Directory* section of your system prompt. It's session-isolated, so use a plain descriptive name (e.g. `create-issue-body_<repo>.md`) — no `mktemp`, no uniqueness suffix, no cleanup. Pass that absolute path to the Write tool and to `--body-file`.

---

## Preflight

1. **Verify repo and capture identity** — run as three parallel Bash calls (one tool-use roundtrip). Do NOT chain with `&&`; the compound shape doesn't match `Bash(git:*)` and prompts.
   ```bash
   git rev-parse --show-toplevel
   git remote get-url origin
   git branch --show-current
   ```
   Parse `owner/repo` from origin URL. Save branch name for parent lookup.

2. **Verify gh auth:** `gh auth status` — if unauthenticated, stop.

3. **Load project context (soft gate).** Check for `CONTEXT-MAP.md` at the repo root: if present, read it and load the relevant per-context `CONTEXT.md`; otherwise read root `CONTEXT.md`.
   - **Found** → use it to keep terminology consistent; treat any `docs/adr/` decisions as settled (don't re-grill what an ADR answers). If a user term conflicts with the glossary, surface it.
   - **Absent** → recommend grounding first: "No `CONTEXT.md` here — a one-time `/slyno:audit-domain` run would surface the domain language and ADRs and make every issue sharper. Proceed without it?" Recommend, don't block. Remember the choice for the session.

---

## Determine mode

Infer from the opening; only ask if genuinely ambiguous.

- **Bare integer argument** (`/slyno:create-issue 42`) → **Upgrade mode.** The issue already exists; jump to that section, which decides for itself whether it's a mechanical Convert or a grill.
- **Several integers** (`/slyno:create-issue 42 43 44`) **or `--convert <label>`** → **Batch conversion** — Convert-only, see that section under Upgrade mode.
- **Flag-only signals:** "flag this", "for later", "just log it", "capture this idea", "don't work on it yet" — the user wants to *capture*, not spec. → **Hand off to `/slyno:quick-issue`:** invoke the `quick-issue` skill and stop. Don't run the grill; that's the whole distinction. (When the user typed `/slyno:create-issue` explicitly but described a flag, still hand off — the intent wins over the command.)
- **Otherwise:** Work-ready mode.

Only ask to disambiguate if it's genuinely unclear whether the user wants a specced ticket or a quick flag: "Full issue, or a quick `/slyno:quick-issue` flag for later?" — recommendation first.

---

## Work-ready mode

### Stance

You're a peer architect, not a stenographer. Grill, don't gather — **on the outcome**. Every gap you leave in the *contract* is a thing the user can't check when the PR arrives. Every gap you leave in the *mechanism* is correct and deliberate.

**Read code before asking.** If the code answers it (existing behaviour, current naming in the domain, what already exists), explore — don't ask. Read to ask sharper questions and to avoid specifying something that already exists. **Do not turn what you read into body content**: exploration informs the grill, it does not become a file list.

**The grill runs as `/slyno:tree`, with the *Readiness gate* dimensions as its rubric.** Tree owns the walk — one question per turn, the file, the tree comment; this skill owns the rubric and when it is done.

**When the user hands you a mechanism, take it as a constraint and say so.** "Use middleware", "put it in the existing job", "don't add a service" — that's the user making an architectural call, and it belongs in `## Constraints` phrased as the limit it is. Don't expand it into wiring, and don't quietly replace it with something you like better.

### Opening

**If a one-liner argument was passed**, treat it as the seed and start exploring + grilling from there.

**If no argument**, ask:
> What did you notice? (A sentence or two — what's wrong or missing, and what should be true instead.)

### Exploration

Scoped, breadth-first. Use Glob/Grep to find the relevant area and read enough to grill well: does this already exist, is the behaviour actually what the user thinks it is, is the domain language right. Pull context from the current session too. **Stop when you can ask sharp questions** — not when you could write an implementation plan. You're not going to write one.

### Readiness gate — don't skip

Before drafting, walk the decision tree once more and confirm every branch is either *decided*, *consciously out of scope*, or *parked as an Open Question* — never silently open. The dimensions, and only these:

- **The outcome** — what is true after this lands that isn't true now? In one sentence a non-implementer could repeat back.
- **Acceptance criteria** — concrete, checkable `When [action], then [outcome]`. **Behaviour the user can observe**, not code the reviewer would read. Edge cases live here too: an empty list, a concurrent write, a failed call are all "when X, then Y" lines, not a separate band.
- **Scope** — what's explicitly in, and what adjacent thing is explicitly out. The DON'T list is the load-bearing half; it's what stops the build sprawling.
- **Constraints** — only genuine invariants: schema shape, money, auth, tenant scoping, no-new-packages, a mechanism the *user* mandated. If there are none, there is no `## Constraints` section.
- **Dependencies** — does this need anything else done first? (Then see the standalone-or-epic rule above.)
- **Doc deliverables** — if a decision got made in this conversation that belongs in `CONTEXT.md` or an ADR, that doc update is itself an acceptance criterion. Adding an ADR is a decision the user makes here, in conversation, not something the issue asserts.
- **The Checkable bar: could the user tell, from the ACs alone, whether the finished thing is right?** If not, it's not baked — keep grilling.

Resolve everything you can — lead each with your recommended answer. A question that genuinely can't be answered now (blocked on an external decision) gets **parked in `## Open Questions`**, and the issue ships without `ready` (plus `blocked` if it's waiting on something external) instead of being forced shut. Don't park what you could resolve.

**A question about *how to build it* is not an Open Question.** It's not this skill's business, it doesn't block `ready`, and it doesn't get parked. Drop it — the build answers it.

---

## Upgrade mode

Triggered by a bare issue number. The issue exists — this mode raises it to standard and writes the upgrade back **in place** via `gh issue edit`.

### Load the existing issue

```bash
gh issue view <number> --json title,body,labels,state,assignees,comments
gh api 'repos/{owner}/{repo}/issues/<number>/parent'
```
If `state` is `CLOSED`, tell the user and stop — re-open it first if they genuinely want to upgrade it.

### Reconcile against the code — first, always

A backlog issue drifts: part of it ships under a neighbouring PR, part of it stops mattering. Polishing a stale body is the most wasteful thing this mode can do, so reconcile before reading the body for anything else.

```bash
gh pr list --search "<number>" --state merged --json number,title,url
gh api repos/{owner}/{repo}/issues/<number>/timeline --jq '[.[] | select(.event=="cross-referenced" or .event=="connected")]'
```

Then **check every checkable line the body already carries** — each acceptance criterion, each checklist item — against the code with a targeted Grep or Glob. One outcome is one check; eleven checklist lines are eleven. **Scale the reconcile to the body, never to a fixed call budget** — a long body is exactly where drift hides, and a single yes/no pass slides straight past it.

**Report the drift and stop there.** Which lines have landed and under which PR, which haven't, which no longer make sense. Never edit the body first and mention the drift after.

Then route on the body's shape:

- **Roadmap-shaped** — an `epic` label, native sub-issues, or a feature checklist standing in where acceptance criteria would be. **Not an upgrade target.** Stop at the report and recommend ticking the landed lines, narrowing, or closing. Speccing one of its lines is `/slyno:create-issue "<the line>"` with this issue as the parent — never `/slyno:create-issue <this number>`, and never a handoff to `/slyno:create-epic`, whose resume only ever picks up an epic it shaped itself.
- **Issue-shaped** — everything landed or moot → stop and say so: recommend `gh issue close <number>` (the user runs it), or narrowing to the unfinished slice. Otherwise continue to triage, with the drift now known.

### Triage the body — three routes, and only one of them grills

The backlog holds hundreds of issues written under the retired bar. Most of them are **complete** by the old standard — a real Summary, real Acceptance Criteria, a signed Scope — and are carrying dead `## Implementation` weight on top. **Those need converting, not re-planning.** Grilling a ticket the user already signed is the exact friction this skill is supposed to spend his attention avoiding.

So the first thing Upgrade mode does is decide which of these it is:

| Body has | Route |
|---|---|
| Legacy bands **+** Summary + ACs + Scope that hold up | **Convert** — mechanical, no questions |
| Legacy bands **+** thin or missing ACs/Scope | **Convert, then grill only the gaps** |
| No legacy bands, thin | **Upgrade grill** (the old path) |

Legacy bands = any of `## Implementation`, `### Design & conventions`, `### Files`, `### Context to Read`, `### Edge cases`.

### Convert — the mechanical transform

**No questions, no exploration, no approval gate.** Reading a file list to decide it's stale does not require the user, and a conversion that costs him a turn is a conversion he won't run a hundred times. Apply the transform and write it back.

1. **Keep verbatim:** `## Summary`, `## Acceptance Criteria`, `## Scope`, `## Dependencies`, `## Open Questions`. The approve band was always the good half.
2. **`### Edge cases` → acceptance criteria.** Each one becomes a `When [action], then [outcome]` line appended to `## Acceptance Criteria`. This is the only judgment in the transform, and it's light — an edge case is already a behaviour.
3. **`### Design & conventions` → mostly deleted.** Lift out **only** a genuine invariant — schema shape, money representation, auth, tenant scoping, no-new-packages, or a mechanism the *user* mandated in the original conversation — into `## Constraints`. Phrase it as what must remain true, never as wiring. **If nothing qualifies, there is no `## Constraints` section**, and that's the common result.
4. **Delete outright, do not relocate:** `### Files`, `### Context to Read`, and everything else in `## Implementation` — class names, which type constructs what, injection mechanism, pseudo-code, "add a flag to X". It was a guess about code nobody had read, and it has since also gone stale. **Deleting it is the point of the conversion.**
5. **Don't touch the title, labels, assignees, comments, or the parent.** A `ready` issue stays `ready` — conversion removes dead weight, it doesn't decertify anything.
6. **Don't explore the repo to check the file list first.** You're deleting it either way; verifying it is wasted work. The reconcile above is the only code question this mode asks.

Then write back and report in **one line**: `#N converted — dropped the Implementation band, N edge cases became ACs, <constraint kept | no constraints>.` No draft preview, no diff dump, no per-section itemising. If the transform lifted nothing into Constraints and folded no edge cases, the line is just `#N converted — dropped the Implementation band.`

**Convert-then-grill:** run the transform first, then grill *only* the gaps it exposed — usually missing or uncheckable ACs. Don't re-open what the old body already settled.

### The grill route

Rebuild the tree from the issue's `<!-- tree -->` comment, or adopt the body's decisions when there is none (tree *Run by a caller*), explore enough to grill well, then run the **Work-ready grill** — seeded by what's already written, not from a blank page. Carry over what the body already nails; grill only the gaps. The bar is identical to Work-ready: could the user tell from the ACs alone whether the finished thing is right?

### Batch conversion

`/slyno:create-issue <n> <n> <n> …` or `/slyno:create-issue --convert <label>` runs **Convert only** across several issues in one pass. It is allowed to run unattended precisely because Convert asks nothing — but it is **strictly Convert**: an issue that lands on convert-then-grill or the grill route is skipped and named at the end, never silently half-done.

```bash
gh issue list --label ready --state open --limit 100 --json number,title,body
```
Filter to bodies containing a legacy band, convert each, then print one line per issue plus a final count. **Cap a batch at ~25** and say how many remain — a hundred body rewrites in one turn is not something the user can sanity-check, and the rest are still there tomorrow.

**Never batch anything but Convert.** No batch grilling, no batch label changes, no batch closing.

### Preserve, don't clobber

The rewrite raises the **body** and may sharpen the **title**. It does **not** touch labels, assignees, comments, or the parent link. If the rewrite would drop something the original body said *other than the legacy bands above*, surface that as a deliberate call — never silent loss.

Then continue to **Draft** and **Create / Update**.

---

## Parent lookup

(Work-ready creation — a new issue needs its parent link; upgrade preserves the existing one.)

1. **From branch name** (captured in preflight): if it matches `<number>-*`, query the native parent:
   ```bash
   gh api 'repos/{owner}/{repo}/issues/<number>/parent'
   ```
   200 → that's the parent. 404 ("No parent issue found") → fall through.

2. **If no parent from context**, ask: "Should this belong to a parent/tracking issue? Number or 'none'."

3. **If parent provided**, verify: `gh issue view <parent-number> --json title,state`. If `state` is `CLOSED`, warn the user and confirm before linking.

---

## Draft

**Assemble the body. Don't re-litigate what's already agreed.** When the grill walked every decision and the user signed off as you went — the normal case — that standing agreement *is* the approval. Create it, then surface the title + URL. Do **not** paste the whole assembled body back and wait for a "create it".

Re-present for an explicit gate **only** when the body carries something he never confirmed:
- A one-liner seed you auto-expanded with little or no back-and-forth.
- An inferred default, or a decision *you* made, that he didn't sign off on.
- Parked Open Questions (see the gate below).

Then surface **only** the unconfirmed part for approval — never a full re-dump.

**Before it posts, tree checks the draft against the tree in both directions** (tree *Run by a caller*).

The body uses real markdown headings throughout — never bold labels. `**Title:**`/`**Parent:**` are preview-only lines, not part of the body written to GitHub.

**The whole body:**
```
**Title:** <action-oriented, concise>
**Parent:** #<parent-number> — <parent-title> — or "None"

---

## Summary
[Prose, like a short article — what it is, why it matters, what's happening now and what should happen instead. Real sentences. May name a surface in plain English; never a path, a symbol, or a mechanism. No length cap, but this is context, not instructions.]

## Acceptance Criteria
- [concrete, observable `When [action], then [outcome]` — including the edge cases]
- [doc deliverable when a decision was made here: "update CONTEXT.md term X"]
- All existing tests still pass

## Scope
- DO: [exactly what outcome to deliver]
- DON'T: [adjacent areas explicitly out of scope]

## Constraints
<!-- OMIT ENTIRELY unless there are real invariants. Never a mechanism the agent chose. -->
- [invariant that must hold, or a limit the user mandated]

## Dependencies
- Plain English, or "None"

## Open Questions
<!-- include ONLY if a decision is parked — its presence means the issue does NOT get the `ready` label -->
- [unresolved decision + what's blocking it]
```

There is no `## Implementation` band, no `### Files`, no `### Context to Read`. **If you find yourself wanting one, that is the failure mode this skill was rewritten to prevent.**

Close the loop by the Open Questions state:
- **None parked, all agreed** (the common case): create on the standing agreement — Upgrade mode writes back in place. One line: title + URL. No gate.
- **None parked, but something unconfirmed** (auto-expanded seed, an inferred default): surface just that piece — **"create it"** (Upgrade: **"update it"**), say what to change, or **"cancel"**.
- **Questions parked:** offer: keep grilling (preferred), or save as a planning draft (only when the user genuinely can't answer yet; ships without `ready`, carrying `planning` — or `blocked` when waiting on something external), or cancel.

---

## Create / Update

1. Write the body (via the Write tool) to a scratchpad file `create-issue-body_<repo>.md`.

**Determine the readiness label** — the body decides it. Every issue leaves this skill labelled; there is no unlabelled state:
- **No Open Questions** → `ready`.
- **Parked Open Questions** → `planning` (or `blocked` if waiting on an external dependency). Never `ready`.

Any label used must exist first — `gh` errors on an unknown label. Create-if-missing is idempotent (the `||` swallows a duplicate):
```bash
gh label create ready --color 0E8A16 --description "Work-ready — /slyno:start-coding can pick this up" 2>/dev/null || true
gh label create planning --color BFD4F2 --description "Flagged for a future planning session" 2>/dev/null || true
gh label create blocked --color D93F0B --description "Waiting on another issue or an external decision" 2>/dev/null || true
```
Only run the line for the label you're about to apply — one call, not all three.

**Upgrade mode** — write back in place (no create, no new parent link):
```bash
gh issue edit <number> --body-file <scratchpad path>
```
Add `--title "<title>"` only if the title was sharpened. Then **reconcile the readiness label** (one call; the removes are harmless if the label is absent):
- Open Questions now empty → `gh issue edit <number> --add-label ready --remove-label planning --remove-label scoping --remove-label blocked`
- Questions still parked → `gh issue edit <number> --remove-label ready --add-label planning` (use `blocked` instead when it's waiting on an external dependency).

Assignees, comments other than the tree comment, and parent are left untouched. Tree rewrites the tree comment (tree *The tree comment*). Surface the URL. Done — skip steps 3–5.

**If this upgrade came from `/slyno:start-coding <n>`'s not-ready line** (a not-ready issue had to be authored before it could be built) — now ready, but **don't chain into building it.** Tell the user to `/clear` then `/slyno:start-coding <number>`, so the build starts from a clean context, not this grill's accumulated one.

**Work-ready mode** — create a new issue:

3. Create the issue (`gh issue create` prints the URL) with the label the section above determined — always exactly one:
   ```bash
   gh issue create --title "<title>" --body-file <scratchpad path> --label "<ready|planning|blocked>"
   ```
   Never create without `--label`: an unlabelled issue reads as a planning draft nobody will pick up.
4. **If parent**, link as a native sub-issue:
   ```bash
   gh api 'repos/{owner}/{repo}/issues/<new_number>' --jq .id
   gh api 'repos/{owner}/{repo}/issues/<parent>/sub_issues' -X POST -F sub_issue_id=<child_id>
   ```
   The first call fetches the new issue's database ID (not number); the second links it.

   Then **register it in the parent's body** — the feature checklist is the epic map, and work missing from it is invisible in the plan:
   ```bash
   gh issue view <parent> --json body --jq .body
   ```
   If this issue specs an existing feature line, append ` — #<new_number>` to that line, leaving its sentences alone. If it's new work the roadmap never listed, add `- [ ] **<title>** — <one or two sentences>. #<new_number>` under a `### Follow-ups` heading. Either way the line stays one or two sentences — never paste the issue body into the epic. No checklist at all → add one under `## Features`. Write the amended body to the scratchpad, then:
   ```bash
   gh issue edit <parent> --body-file <scratchpad path>
   ```
   Nothing else in the parent body changes.
5. **Hand the new number to tree**, which posts the tree comment (tree *The tree comment*).
