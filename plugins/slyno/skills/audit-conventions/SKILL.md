---
name: audit-conventions
description: Sweep code against the precedent already in the repo — for each construct, find the closest existing implementation and report where the new code drifts from it. Use before writing a new surface (what does the codebase already do for this?), after a build lands, or when the user asks for a conventions sweep, wonders whether a diff matches house style, or suspects drift in DTO shapes, provider naming, route shapes, error wording, or domain language. Reports; never codifies.
---

# Audit Conventions

Bugs are not the failure mode this catches. The failure mode is code that works, passes review, and quietly does the same thing a third different way — because whoever wrote it read the three neighbouring files they happened to open instead of the corpus.

`/code-review` asks *is this correct*. `/simplify` asks *is this more than it needs to be*. Neither asks **do we already do this, and differently**. That question only has an answer if someone goes and looks, and the answer is almost always sitting in a file nobody opened.

## The rule this enforces

> Before writing a new implementation of anything, name the closest existing implementation in the codebase and say what it does. Match it, or state why this case differs.

Applied ahead of the code it is a lookup. Applied afterwards it is this sweep. Same question either way.

## What this is not

- **Not a bug hunt.** Correctness, security and performance belong to other passes. A finding here is *"we already do this differently"*, nothing else.
- **Not a style opinion.** Every finding cites pre-existing code at `file:line`. No "best practice", no "cleaner would be", no framework advice. If there is no precedent, the finding is *"first of its kind"* and that is the whole finding.
- **Not a way to answer what the screen actually renders.** The corpus says what a view *asks* for, never what it paints — inheritance, platform defaults and a host controller's own background all sit between the two. So a claim about a rendered colour, spacing or alignment is **measured or it is not made**: screenshot both states and sample the pixels. Reading the tokens and concluding "these match" is the specific way this sweep has been wrong, and it cost the user a hand-taken screenshot to disprove.
- **Not a codifier.** The user's rules are the user's to write. This skill reports; it never edits a `CLAUDE.md`, a conventions file, or an ADR, and never adds a test to enforce what it found. Proposing one is fine. Writing one is not.

## Scope

Take it from the argument:
- `/slyno:audit-conventions` — the working tree, else the current branch against its base.
- `/slyno:audit-conventions <sha|branch|PR#>` — that diff.
- `/slyno:audit-conventions <path>` — that file or directory, swept against the rest of the repo. This is the "audit what we already built" mode; prefer one tier at a time (all controllers, all providers, one app area) over the whole repo at once.

Read the repo's own stated rules first — root `CLAUDE.md`, any `CONTEXT.md`, the subject conventions file for the language, `docs/adr/`. A divergence from a **written** rule is worth reporting, but the point of this sweep is the **unwritten** precedent that exists only in the code.

## Method

For each new or changed construct in scope, four steps and no others:

1. **Name the construct.** Not the file — the decision. An HTTP verb. A route shape. A return type. A DTO's shape. A provider method's name and parameter order. A nullable-versus-throwing choice. The wording of a user-facing string. A test's base class. A naming prefix.
2. **Find the closest pre-existing analogue** and cite it `file:line`. Grep widely and do not stop at the first plausible hit (*Audit Conventions*). Sweep *all* of the tier: every controller, every provider, every DTO, every test file.
3. **Match or diverge.**
4. **If it diverges, judge it:** justified by a real difference in the case, or an unexamined slip?

Where precedent is genuinely mixed, say so and report it as *arguable* rather than picking a winner. A repo that does something two ways is telling you the rule was never decided; that is a question for the user, not a finding to rule on.

### Where drift actually hides

Weight the sweep here — this is where it has paid off, not in the class shapes everyone copies correctly:

- **HTTP verb and route shape** — is there an existing action doing the same *kind* of thing, and how is it spelled? Verb-in-route or sub-resource? Verb before or after the id?
- **What a write returns** — entity, DTO, parent, child, or no content.
- **Request/response DTO naming and shape**, and which fields are `required`.
- **Provider method naming, parameter order, nullable-versus-throwing** returns.
- **The wording of user-facing strings** — compare against the *most recently written* files, not the oldest. Check `git log` to find which sibling was touched last; that is the current house voice.
- **Audit/history event naming, and when an event is or is not written.**
- **Test file naming, base classes, seed helpers, and fixture plumbing.**

The tell to look for: a method that is otherwise a line-for-line copy of an existing one, with two lines that differ. That is drift caught mid-act, and it is the highest-value thing this sweep finds.

## Where it runs

**Inline, in the main context, by default.** This was shaped after `/code-review`, which delegates because its findings are the whole deliverable and the reading behind them is waste. Here it is the reverse: applied ahead of the code, the precedent found *is* what the next thing gets written against, so handing the reading to an agent and taking a report back throws away the part worth having.

A subagent is worth it only on the after-the-fact audit — a whole tier or a large diff, where nothing is about to be written. One agent, never a fan-out; parallel reviewers on the same diff manufacture findings, and this pass needs breadth of *reading*, which one wide grep does better. Give it the rule verbatim, the scope, the four-step method, the drift list above, and the hard constraint that every finding cites pre-existing code. **What it hands back is a lead, not a result** — open the cited precedent and confirm it before relaying anything.

## Reporting

Report as a numbered list, most load-bearing first — contract and naming drift above cosmetics. For each: the construct, the precedent with its `file:line`, and match-or-diverge. Say plainly which ones you would fix and which are the user's call.

End on the blunt verdict: **would this rule have caught anything?** A sweep that reports "largely consistent, the rule would have added nothing" is a successful sweep, and it is said unpadded. Overstating a finding costs the user a triage they did not need, and it is the fastest way to make them stop trusting the sweep.

Then stop and wait. Fixes happen on the user's word, one ruling per finding, and any user-facing string that changes goes to them for approval before it lands — shown with its current text, the proposed text, and the screen or surface where a user reads it.
