# Slyno skills

The planning and building vocabulary shared by the slyno plugin's skills, from a planning walk to a merged PR.

## Language

### Planning

**Tree**:
The durable decision-tree file for one goal, `<repo>/.claude/trees/<slug>.md`, deleted at landing.
_Avoid_: "Open" as a state (say Item, Question, Tentative or Parked)

**Goal**:
The one-sentence smallest outcome a tree ships or a fleet run builds toward, never widened.

**Item**:
One unit of work toward the goal: one issue, one PR, one branch.

**Aim**:
An item's one sentence, used as its issue and PR title.

**Question**:
An unanswered decision under an item, asked as numbered options with the recommendation first.

**Walk**:
Answering an item's questions one per turn until none is left.

**Tentative**:
User-read wording answered on paper and approved against the built screen.

**Parked**:
Off-goal work held in the tree with its disposition until landing.

**Landing**:
Posting a fully walked tree as issues, or on ask as one artifact page.

**Watermark**:
The default-branch commit a tree was last verified against.

**Build list**:
Every file, type and public member an item adds or changes, by exact name.

**Tree comment**:
The `<!-- tree -->` comment on an issue holding that item's part of the tree.

### Building

**Contract**:
What a build must satisfy: the issue body, with its tree comment as the fallback where the body is silent, or in quick-code the approach the user said go to.

**Build loop**:
work-issue's grill, build, show, react cycle, the only path from an issue to code.

**Increment**:
One coherent step of a build the user can see and react to.

**Approach gate**:
The stop before the first line of code where the build's approach waits for the user's go.

**Deviation**:
A build that changes direction or takes a vastly different approach from its contract.

**Harness**:
The project's own way to show a change running, such as Playwright, a simulator or test output.

**Report**:
The build's hand-off: the PR, blockers asked, logged questions and surviving findings.

**Precedent**:
The closest existing implementation of the same kind in the same layer, cited `file:line`.

**Fleet run**:
One or more builds launched by one go toward one goal, each built by its own subagent from a brief.

**Lane**:
Builds in a fleet run that run one after another; lanes run side by side.

**Stack**:
A lane where each build branches from the one before it and its PR targets that branch.

**Outlined build**:
A build in a fleet run with no `ready` issue behind it, or one whose contract still has a decision open; its aim, files, check and open items are written in the scope message.

**Scope message**:
The one message before a fleet run launches, naming its goal, builds, lanes, merge order, deviations, wording to approve and what is left out.

### Capture

**Finding**:
An out-of-scope discovery, a lead until checked against the code, filed as a `planning` issue.

**Idea**:
An outcome of any size that may never be done, filed as an `idea` issue.

**Disposition**:
What happens to a finding: tree item, new tree, finding issue, idea issue, or no change.
_Avoid_: "drop" (say no change), "idea file" (say idea issue)

### Labels

**`ready`**:
Work-ready, applied only by plan at landing.

**`planning`**:
Still being planned, or a captured finding.

**`idea`**:
An idea not yet planned.

## Relationships

- A **Tree** has exactly one **Goal** and one or more **Items**
- An **Item** has one **Aim** and zero or more **Questions**, and lands as exactly one issue with one **Tree comment**
- A **Walk** turns an **Item**'s **Questions** into decisions; **Landing** happens only when none is left
- A landed issue carries `ready`; the issue body and its **Tree comment** together are the **Contract**
- The **Build loop** builds one **Contract** in one or more **Increments**, each shown in the **Harness**
- A **Deviation** from the **Contract** stops the build at the **Approach gate**
- A **Fleet run** has one **Goal** and one or more builds, in one or more **Lanes**; no builder launches before the user's go to its **Scope message**, which settles each **Deviation** and each **Outlined build**'s open items
- Each **Finding** gets one **Disposition**; a **Parked** node carries its **Disposition** until **Landing**

## Example dialogue

> **Dev:** "The tree comment says to reuse the existing label, but the issue body names a new one. Which is the **Contract**?"
> **Domain expert:** "The body. The **Tree comment** only binds where the body is silent. If you want the comment's way, that's a **Deviation**, so post it at the **Approach gate**."
> **Dev:** "While building I found a broken link in another skill. Do I file it?"
> **Domain expert:** "No. It's a **Finding**: check it against the code, then put it in the **Report** with a **Disposition**. If it doesn't survive, the disposition is no change, and you don't report it."

## Flagged ambiguities

- "contract" was used for the issue body alone and for the body plus its tree comment — resolved: the issue body is the **Contract**; its **Tree comment** also binds, as the fallback where the body is silent.
- "approach gate" was used for work-issue's deviation stop and quick-code's always-on approval — resolved: one term, the stop before the first line of code where the build's approach waits for the user's go; work-issue posts it only on a deviation from the issue, quick-code always posts it.
- "disposition" had varying lists — resolved: five, namely tree item, new tree, finding issue, idea issue, and no change; "no change" replaces "drop" and "idea issue" replaces "idea file".
