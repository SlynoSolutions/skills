---
name: audit-context
description: Audit project context and domain language — stress-test terminology against the codebase and the glossary, and land the glossary changes and ADR-worthy decisions as issues through `/slyno:plan`. Changes nothing itself, so it can run again any time. Use to ground a repo that has no CONTEXT.md yet, or when domain language is fuzzy, terms conflict, or you're introducing new concepts.
user-invocable: true
allowed-tools: Read, Grep, Glob, Write, Edit, Bash(git:*), Bash(gh:*), Bash(mkdir:*)
---

# Audit Context

A collaborative session to audit domain language — checking terminology against the codebase and the glossary, and settling conflicts into issues that change the glossary and record decisions.

**The audit changes nothing.** No `CONTEXT.md` edit, no ADR, no branch, no PR — every resolution lands as an issue, and `/slyno:work-issue` builds it. That is what lets it run again over time without touching the repo.

## Search tools

Use Glob to find files and Grep to search content. Never use `find`, `grep`, `rg`, `cat`, `head`, or `tail` via Bash — those aren't in the allowed list and will error.

## Starting the session

The user brings one of:
- **Nothing — the repo has no `CONTEXT.md` yet.** The bootstrap case; see below.
- A verbal idea or concept for a new feature or change
- A plan or issue body (e.g., from `/slyno:plan`)
- An existing feature they want to extend or revisit

**A standalone run opens a tree before its first question** — `/slyno:plan`, its `Goal:` the terms to settle. Every question this skill raises is one of that tree's question nodes, asked the way `/slyno:plan` asks it.

If the input is vague, the first question is what the user-facing surface looks like (UI, API, CLI, background job).

### Bootstrap — no `CONTEXT.md` yet

`/slyno:plan` sends the user here when the repo has no glossary, so this is the common entry and there's no idea to ground. Work from the code instead: Glob/Grep the domain layer for the nouns the system is already built out of — entity and aggregate names, table names, the types the rest of the code passes around — and draft a first glossary from what's there. The draft is a contract line of the item that creates `CONTEXT.md`.

Then run the session normally against that draft. **The terms worth grilling are the ones the code fights over:** a noun that means two things in two places, two nouns that mean the same thing, a name that stopped matching what it does. Skim `docs/adr/` if it exists; there may be decisions already recorded that the glossary should use the vocabulary of.

Don't try to cover the codebase. The twenty nouns the system is actually about, and stop — a glossary nobody finishes reading is worse than none.

## File layout

Where the landed issue puts each change.

Single-context repos: `CONTEXT.md` at root, `docs/adr/` at root for ADRs.

Multi-context repos: `CONTEXT-MAP.md` at root points to per-context `CONTEXT.md` files. ADRs live per-context next to their `CONTEXT.md` (e.g. `src/billing/docs/adr/`); decisions that span contexts go in a root `docs/adr/`. Numbering is per-directory, not global.

### Promotion to multi-context

Stay single-context unless the user asks to split. A split is its own item: create `CONTEXT-MAP.md` at the root, move the existing root `CONTEXT.md` into the appropriate context directory, and migrate root `docs/adr/` entries to per-context locations only when they're clearly scoped to one context — leave cross-cutting ADRs at the root.

## During the session

Each of the four below is a question node in the tree (*Starting the session*).

### Check against the glossary

A term the user uses against its `CONTEXT.md` meaning — the glossary's meaning beside the one they seem to mean.

### Clarify ambiguous terms

A vague or overloaded term — the precise canonical term proposed, beside the terms it could mean.

### Discuss concrete scenarios

A specific scenario that probes an edge case of a domain relationship and forces precision about its boundary.

### Cross-reference with code

How the user says something works, verified against the code — a contradiction is the code's behaviour beside what they said.

### A resolved term is a contract line

The glossary entry, written in the format in [CONTEXT-FORMAT.md](./CONTEXT-FORMAT.md), is the contract line — the build pastes it into `CONTEXT.md`. Only terms meaningful to domain experts, not implementation details.

### Offer ADRs sparingly

Default is no. Criteria and format in [ADR-FORMAT.md](./ADR-FORMAT.md); the standing rules are in `~/.claude/adr-conventions.md`, already loaded. Only offer when all three criteria hold — **and run the refactor test on every sentence before writing it: could a behaviour-preserving refactor make this wrong?** If yes it's implementation and it doesn't go in an ADR.

**This is the one skill that decides ADRs deliberately** — a decision the user is making, in a conversation about the domain, which is exactly the right place for it. Everywhere else an ADR turning up mid-change is an alarm, not a deliverable. Offering here still needs the user's yes; the ADR's text is then a contract line, and the build writes the file.

**Write what the user said, at the length the user said it.** 20 lines is a hard cap, and the common ADR is six. The user's one-sentence rule stays a one-sentence rule — do not expand it into scenarios, worked examples, consequence lists, or a defence. If you find yourself explaining *why the rule is good* past the single `*Why:*` line, you are inventing, and the invention is what makes the next issue fight the ADR.

**Editing an existing `Accepted` ADR is out of scope for this skill too.** Sharpening the glossary never rewrites a recorded decision. If one looks wrong, surface it and let the user call it.

## Closing the session

The audit is done when:
- All new or contested terms are resolved into contract lines
- No open contradictions between the design and the codebase
- Any ADR-worthy decision the user said yes to is a contract line

A standalone run then lands through `/slyno:plan`'s *Landing*, as issues.

## Relationship to other skills

- **`/slyno:plan`** walks a goal's decisions and lands them as GitHub issues. Use `/slyno:audit-context` first when the domain language is fuzzy or the idea touches boundaries that aren't well-defined yet; if a walk surfaces an ambiguous term or boundary question, run `/slyno:audit-context` to resolve it before the term spreads — its questions join that walk's tree.
- **`/slyno:work-issue`** is the build. This skill is pre-implementation, and it's where a decision gets *made*; the build is where it gets *written*, and where an unplanned one gets *flagged*.
