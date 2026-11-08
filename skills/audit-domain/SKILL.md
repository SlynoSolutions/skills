---
name: audit-domain
description: Audit project context and domain language — build/update the glossary, stress-test terminology against the codebase, and record decisions as ADRs. Use to ground a repo that has no CONTEXT.md yet, or when domain language is fuzzy, terms conflict, or you're introducing new concepts.
user-invocable: true
allowed-tools: Read, Grep, Glob, Write, Edit, Bash(git:*), Bash(gh:*), Bash(mkdir:*)
---

# Domain Audit

A collaborative session to audit and sharpen domain language — checking terminology against the codebase, resolving conflicts, building the glossary, and documenting decisions that stick.

## Search tools

Use Glob to find files and Grep to search content. Never use `find`, `grep`, `rg`, `cat`, `head`, or `tail` via Bash — those aren't in the allowed list and will error.

## Preflight

Verify cwd matches the repo root:

```bash
git rev-parse --show-toplevel
```

If the result doesn't match `$PWD`, tell the user to `cd` first — `CONTEXT.md` and ADRs are written relative to the current directory and the wrong cwd will scatter them.

## Starting the session

The user brings one of:
- **Nothing — the repo has no `CONTEXT.md` yet.** The bootstrap case; see below.
- A verbal idea or concept for a new feature or change
- A tracking-issue body / plan (e.g., from `/slyno:create-epic`)
- An existing feature they want to extend or revisit

If the input is vague, ask what the user-facing surface looks like (UI, API, CLI, background job) to ground the conversation.

### Bootstrap — no `CONTEXT.md` yet

`/slyno:create-issue` and `/slyno:create-epic` both send the user here when the repo has no glossary, so this is the common entry and there's no idea to ground. Work from the code instead: Glob/Grep the domain layer for the nouns the system is already built out of — entity and aggregate names, table names, the types the rest of the code passes around — and draft a first glossary from what's there.

Then run the session normally against that draft. **The terms worth grilling are the ones the code fights over:** a noun that means two things in two places, two nouns that mean the same thing, a name that stopped matching what it does. Skim `docs/adr/` if it exists; there may be decisions already recorded that the glossary should use the vocabulary of.

Don't try to cover the codebase. The twenty nouns the system is actually about, and stop — a glossary nobody finishes reading is worse than none.

Ask questions one at a time, waiting for feedback before continuing. For each question, provide your recommended answer. If a question can be answered by exploring the codebase, explore instead of asking. All questions are plain text in the conversation; for discrete decisions, write a short numbered list of options, recommendation first.

## File layout

Single-context repos: `CONTEXT.md` at root, `docs/adr/` at root for ADRs.

Multi-context repos: `CONTEXT-MAP.md` at root points to per-context `CONTEXT.md` files. ADRs live per-context next to their `CONTEXT.md` (e.g. `src/billing/docs/adr/`); decisions that span contexts go in a root `docs/adr/`. Numbering is per-directory, not global.

Create files lazily — only when you have something to write.

### Branch at the first write (lazy, silent)

`CONTEXT.md` and ADRs are repo files, so the `branch-guard` hook blocks the first Write on the default branch. **Right before that first Write** — not at preflight — get onto a branch and push it:

```bash
git checkout -b domain-<slug>
git push -u origin domain-<slug>
```

Slug from the topic being audited (lowercase, `-` separated, ~40 chars). Already on a feature branch → use it, skip creation. Don't confirm the name and don't announce it.

### Promotion to multi-context

Stay single-context unless the user asks to split. When promoting: create `CONTEXT-MAP.md` at the root, move the existing root `CONTEXT.md` into the appropriate context directory, and migrate root `docs/adr/` entries to per-context locations only when they're clearly scoped to one context — leave cross-cutting ADRs at the root.

## During the session

### Check against the glossary

When the user uses a term that conflicts with `CONTEXT.md`, surface it: "Your glossary defines 'cancellation' as X, but you seem to mean Y — which is it?"

### Clarify ambiguous terms

When terms are vague or overloaded, propose a precise canonical term: "You're saying 'account' — do you mean Customer or User?"

### Discuss concrete scenarios

Stress-test domain relationships with specific scenarios that probe edge cases and force precision about boundaries.

### Cross-reference with code

When the user states how something works, verify against the code. Surface contradictions: "Your code cancels entire Orders, but you said partial cancellation is possible — which is right?"

### Update CONTEXT.md inline

When a term is resolved, update `CONTEXT.md` immediately — don't batch. Use the format in [CONTEXT-FORMAT.md](./CONTEXT-FORMAT.md). Only include terms meaningful to domain experts, not implementation details. Announce updates briefly so the user can catch drift.

### Offer ADRs sparingly

Default is no. Criteria and format in [ADR-FORMAT.md](./ADR-FORMAT.md); the standing rules are in `~/.claude/adr-conventions.md`, already loaded. Only offer when all three criteria hold — **and run the refactor test on every sentence before writing it: could a behaviour-preserving refactor make this wrong?** If yes it's implementation and it doesn't go in an ADR.

**This is the one skill that writes ADRs deliberately** — a decision the user is making, in a conversation about the domain, which is exactly the right place for it. Everywhere else an ADR turning up mid-change is an alarm, not a deliverable. Offering here still needs his yes; it just isn't the anomaly it is elsewhere.

**Write what he said, at the length he said it.** 20 lines is a hard cap, and the common ADR is six. His one-sentence rule stays a one-sentence rule — do not expand it into scenarios, worked examples, consequence lists, or a defence. If you find yourself explaining *why the rule is good* past the single `*Why:*` line, you are inventing, and the invention is what makes the next issue fight the ADR.

**Editing an existing `Accepted` ADR is out of scope for this skill too.** Sharpening the glossary never rewrites a recorded decision. If one looks wrong, surface it and let him call it.

## Closing the session

The review is done when:
- All new or contested terms are resolved and reflected in `CONTEXT.md`
- No open contradictions between the design and the codebase
- Any ADR-worthy decisions have been recorded

Summarize what was resolved, what changed in `CONTEXT.md`, and any ADRs created. Then land it — the user reviews remotely, not in the terminal:

1. One commit matching the repo's `git log` convention (`docs: <what was resolved>`), no AI attribution, no co-author trailer.
2. Push immediately.
3. Write the PR body to a scratchpad file `audit-domain-pr_<repo>.md` (the *Scratchpad Directory* path in your system prompt) — what shifted in the domain language and why — then `gh pr create --title "<concise title>" --body-file <that path>`. Surface the URL. **Never merge.**

If the design is heading toward implementation, suggest `/slyno:create-epic` as the next step.

## Relationship to other skills

- **`/slyno:create-epic`** turns a clear goal into a GitHub tracking issue carrying a routed feature checklist (the plan lives in the tracking-issue body). Use `/slyno:audit-domain` first when the domain language is fuzzy or the idea touches boundaries that aren't well-defined yet.
- **`/slyno:create-issue`** authors one issue's outcome — goal, acceptance criteria, scope. If it surfaces an ambiguous term or boundary question, pause and run `/slyno:audit-domain` to resolve it before the term spreads. (`/slyno:quick-issue` is the one-shot capture; it never explores, so it never lands here.)
- **`/slyno:start-coding`** is the build. This skill is pre-implementation, and it's where a decision gets *recorded*; the build is where one gets *flagged*.
