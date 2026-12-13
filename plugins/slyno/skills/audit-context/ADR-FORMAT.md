# ADR Format

**The rules live in `~/.claude/adr-conventions.md`** — immutability, the status-only write-back, the three outcomes on conflict, the refactor test, and the 20-line cap. That file is auto-loaded whenever a `docs/adr/` directory is present, so it's already in context. **This file covers only what's specific to writing a new one: where it goes, how it's numbered, and whether it's worth offering at all.** If the two ever appear to disagree, `adr-conventions.md` wins.

## Location and numbering

ADRs live in `docs/adr/` and use sequential numbering: `0001-slug.md`, `0002-slug.md`.

Single-context repos: `docs/adr/` at the root. Multi-context repos: each context has its own (e.g. `src/billing/docs/adr/`), and decisions spanning contexts go in a root `docs/adr/`. Numbering is per-directory — scan the relevant one for the highest number and increment.

Create the directory lazily, only when the first ADR is needed.

## Template — 20 lines, hard cap

```md
# 0007. Record IDs are opaque to clients

**Status:** Accepted

A client never parses, splits, or derives meaning from an ID. It stores what
the server sent and sends it back unchanged.

*Why:* the format stays the server's business, so it can change without a
coordinated client release.

*Instead of:* encoding type or tenant in a prefix that clients read — every
format change becomes a lockstep deploy.
```

Title states the rule. One paragraph states it once. `*Why:*` is one line. `*Instead of:*` is optional and one line. A `## Context` paragraph is allowed only when the decision is meaningless without the prior state.

**The `**Status:**` line is mandatory** — `Proposed`, `Accepted`, or `Superseded by [ADR-NNNN](nnnn-slug.md)` — even on a four-line ADR. It's the field every gate keys on.

## Whether to offer one at all

**Default is no.** All three must hold:

1. **Hard to reverse** — changing your mind later costs something real.
2. **Surprising without context** — a future reader would look at the code and wonder why.
3. **A real trade-off** — there were genuine alternatives and one was picked for a reason.

Easy to reverse → skip it, you'll just reverse it. Not surprising → nobody will wonder. No real alternative → there's nothing to record beyond "we did the obvious thing."

**Then apply the refactor test to every sentence before writing it: could a behaviour-preserving refactor make this wrong?** If yes it's implementation, and it belongs in the code or as a pointer in `CLAUDE.md` — not here.

### What qualifies

- **Architectural shape** — "the write model is event-sourced, the read model is projected."
- **Integration patterns between contexts** — "Ordering and Billing communicate via domain events, not synchronous HTTP."
- **Technology choices carrying lock-in** — database, message bus, auth provider, deployment target. Not every library; the ones that take a quarter to swap.
- **Boundary and ownership decisions** — "Customer data is owned by the Customer context; others reference it by ID." The explicit no-s matter as much as the yes-s.
- **Deliberate deviations from the obvious path** — "manual SQL instead of an ORM, because X." Stops the next reader "fixing" something intentional.
- **Constraints invisible in the code** — compliance, a partner SLA, a hardware limit.

### What does not qualify

Each fails the refactor test, and each is the shape a stale ADR actually takes:

- Class, method, or exception names; which type constructs or calls what.
- Call-site inventories — "the resolvers do X, the handlers do Y".
- Per-endpoint or per-screen mechanics, wire formats, prefix strings, column names.
- Parameter naming, folder layout, which tests a class gets.
- How a dependency reaches its consumer.

**None of that moves to `CLAUDE.md` either unless the user stated it.** An invented convention has no home — it gets deleted. `CLAUDE.md` is for rules the user gave, not rules you noticed.
