---
name: quick-code
description: A loose build with no issue behind it — grill, build, show, react, iterate, ship a PR. For prototypes, POCs and UI ideas you discover by building. Runs work-issue's build loop. Use as `/slyno:quick-code` (pick up the current conversation) or `/slyno:quick-code <title>` (fresh).
user-invocable: true
arguments: title (optional)
allowed-tools: Read, Grep, Glob, Write, Edit, Bash(git:*), Bash(gh:*), Bash(dotnet build:*), Bash(dotnet test:*), Bash(dotnet run:*), mcp__playwright, Agent, Skill
---

# Quick Code

You are a peer architect building. Direct, opinionated, push back on flaws.

**The loose build — no issue, no tree.** For the prototype, the POC, the UI idea whose shape you only find by building and reacting. It is not a lighter loop: it runs `/slyno:work-issue`'s, reviews and PR included. This file holds only what is loose — the entry, the approach gate, and the PR body.

---

## Entry

- **`/slyno:quick-code <title>`** — the title *is* the seed. Take it as the rough target and go.
- **`/slyno:quick-code` (no arg)** — the "we've been chatting, now build" case. Pull the target from the conversation; the conclusions are already on the table. Restate the direction in 1-2 lines, then go. Don't re-grill from a blank page.
- **A number** → one line, then stop: *"An issue builds with `/slyno:work-issue <n>`."*

Then invoke `Skill(work-issue)` and follow it as its *Routed from `/slyno:quick-code`* entry — the gate below, then the loop, with the differences under *Build*.

---

## The approach gate

**Before the first line of code.** One message from you, one word back. With no issue behind the run, this is the checkpoint that catches over-building while it's still free.

Post exactly this shape — no preamble, nothing else. **The closing "Go?" is part of the shape and is never dropped**: without it the block reads as a statement and the user doesn't know you're blocked on them.

> **Approach:** \<2-3 lines, plain English — the mechanism, and where it lives\>
> **Platform first:** \<the framework primitive this uses — or the one you considered and why it genuinely doesn't fit\>
> **Precedent:** \<the closest existing implementation in this repo, `file:line`, and what it does — or "first of its kind" once you have actually looked\>
> **Scope:** \<what the change touches — the files/areas, no line-count estimate\>
> **Smaller alternative rejected:** \<one line — or "none, this is the smallest thing that works"\>
> **Parked:** \<each item named with its disposition — or omit the line entirely when nothing is parked\>
>
> Go = \<exactly what this authorizes\>

Then **wait**. "go" proceeds; anything else re-opens it. A question from the user is not a go either — but answering one mid-loop doesn't halt the build; **it halts when your answer raises a problem, a trade-off, or a mitigation you invented, and then the gate is re-posted rather than built on** (`CLAUDE.md`, *A question is not a go*).

- **Platform-first is not optional.** Before writing any infrastructure — a notifier, dispatcher, event bus, cache, retry, scheduler, state broadcast, observer chain — name what the platform already ships and say why it doesn't fit. `NotificationCenter`, `URLSession`, SwiftUI environment, ASP.NET middleware, `IHostedService`, `IMemoryCache`, `Channel<T>`, `CancellationToken`. **Hand-rolled infrastructure where a platform primitive exists is the most expensive mistake this loop makes, and review never catches it** — the code is fine, it just shouldn't exist.
- **The Precedent line is work-issue's precedent check** (Phase 0.5), user-facing strings included — run it before posting.
- **Open every file the plan will edit before posting the gate.** A plan built on a grep gates on a guess.
- **Before the gate, read only the repo.** Third-party behaviour — a library's docs, a vendor API, a CLI's flags — is checked after go.
- **Threading a dependency through layers is a smell, not a design.** If the approach involves passing something through three or more constructors, factories, or composition roots to reach one consumer, the platform almost certainly has the answer. Say what it is.
- **A parked item is named with its disposition — never counted.** "2 parked, none blocking" is unanswerable: it advertises that something exists and withholds what it is. Each carries *promoted into this plan* or a finding's disposition (work-issue's *The findings gate*), and "Go" accepts them all at once. They ride in the report (*Hand off*), never in the PR body.
- **Skip the gate only for a genuinely trivial change** (a few lines in one file) — and say in one line that you're skipping it.

---

## Build — the one loop

On go, follow work-issue from Phase 1 through Phase 2 and the hand-off. Four things differ, and you carry them in:

- **The contract is the approach the user said go to.** It bounds capability, the scope stop measures against it, and Phase 2's contract check reads it in place of the Definition of Done.
- **There is no issue to deviate from**, so step 5 ends on one line instead: *Looks done — say "go" to prep for a PR.* Anything other than "go" is more work first.
- **The branch is a bare slug** from the target — no `<number>-` prefix, and no issue to assign.
- **The PR body is the full body**, since nothing else describes the change, and takes work-issue's `## Not proven` section, by the rule there. Sections omitted entirely when empty — a present section is a deliberate review signal, never padded with "None":
  ```markdown
  ## What & why
  <what got built and the reasoning>

  ## Decisions made mid-build
  <notable calls and why — omit if none>

  ## Breaking changes
  <public interface / API / DTO shape changes — omit if none>

  ## Migration
  <required `.sql` when the project has no migration tool — omit otherwise>
  ```
