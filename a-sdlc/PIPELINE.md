# Pipeline

The synchronous path of one issue: triage, grill, spec, implementation, review, merge. Terms in [GLOSSARY](GLOSSARY.md); commands and steps named here in [COMMANDS](COMMANDS.md). The project's tools: `a-sdlc-binding/PIPELINE.md`.

## Principle

- The stage of an issue lives in the issue tracker, visible to people and agents alike. Any teammate running the same command on the same issue gets the same next step.
- An issue moves forward by exactly one actor at a time: a person in grills and reviews, an agent in implementation and in a merge the person approved.
- The result of triage and grill is a specified issue, not code. The result of implementation is a pull request that passed the agent's own review and green CI, not a merge.
- The decision to merge, the test status and closing stay with a person. An agent carries out a merge only after a person approved the PR.
- Every stage move leaves a trace: a comment on the issue and a line in the mover's work journal ([KNOWLEDGE-REPO](KNOWLEDGE-REPO.md)).
- Every agent that ran a grill, the implementation loop or a part of it (implementation, CI fixes), or a merge, runs the retro note step ([COMMANDS](COMMANDS.md)) before its journal line or its report, a stopped run too.
- Every agent that ran a grill or the implementation loop runs the architecture note step ([COMMANDS](COMMANDS.md)) next to its retro note: a structural problem it saw outside the issue's scope, or a candidate the person did not pick, is recorded there, never left in the session.
- A blocked issue names the person who can unblock it and shows up first in that person's list.

## Statuses

The issue tracker's workflow carries where an issue is on the board; the stage label carries what the next action is. The workflow needs these statuses, under whatever names the tracker uses:

| Status | Meaning | Who moves there |
|---|---|---|
| backlog | everything not yet picked; the product owner orders it (rank) | anyone creating an issue |
| selected | the pool to take from | the product owner; anyone, for an issue directly needed to finish an issue already selected or later |
| in progress | implementation runs | whoever picks the issue |
| test | a person wants it tested after the merge | a person |
| done | merged; the furthest status the team moves to | the archive step |
| closed | closed with a resolution | the product owner only |

Grouping issue types (epics, stories) belong to the product owner: their descriptions carry the product vision. The team creates working issues and sub-issues freely: one big issue with as many sub-issues under it as needed.

## Stage labels

An issue carries at most one stage label; `blocked` sits next to it.

The label picks the track. A label on a parent issue makes the parent one track: its sub-issues are its tickets, implemented together on the parent's branch. A label on each sub-issue makes each one its own track, with its own branch and PR. When the parent is in progress on a branch of its own, a sub-issue's track branches from the parent's branch and that branch is its target: its review and PR run against it, the person merges the PR there, and the sub-issue is done when it lands there. Only an issue that should be taken on its own gets `ready-for-agent`.

An issue without a stage label is `needs-triage`, except a ticket: a sub-issue without a stage label, or a child without a stage label of a grouping issue that carries a stage label, is a ticket of its parent. It moves with the parent, is never triaged or queued on its own, and is closed when the parent's work lands.

| Label | Meaning | Set by | Next |
|---|---|---|---|
| `needs-triage` | completely new; needs a priority and a grill | whoever creates the issue | a person prioritises (priority field, rank); the issue command grills |
| `ready-for-agent` | the next action belongs to an agent: implement a fully specified issue, or merge a PR a person approved | the grill's outcome, or the person's approval of a PR | the agent loop or the issue command implements or merges |
| `ready-for-human` | the next action belongs to a person: review a PR, implement by hand, decide after the agent stopped | the grill's outcome, or the agent when it finishes or stops | the issue command reads the context and leads |
| `blocked` | cannot move until a named person acts | whoever hits the block | the blocker's morning list shows it first |

An issue the team will not do gets a comment with the reason and goes to done; the resolution is the product owner's at closed. The issue type carries the kind of work; labels do not.

Commands write to the issue tracker (labels, assignee, status, comments, description) without asking. Posting to team chat asks.

Hand-off: the agent loop is the default actor for agent work. Once the issue command has laid out the issue and the person has answered everything it asked, and the next action is an agent's (implementation, a merge, steps after a merge), the command checks the person's loop heartbeat and asks whether to hand the issue to the loop, naming a loop that is down: `ready-for-agent`, with `Approved:` or `Resume:` when the issue is in progress. On yes the session ends there and the person moves on; the pipeline view shows the loop's progress. On no the session does the work itself.

## Queue

The order in which people and the agent loop take issues: selected first; when it is empty, the first items of backlog. Within a status: priority, then rank, then creation date. Rank is the product owner's ordering of the backlog, so it carries their direction.

The queue holds `ready-for-agent` issues that are unassigned or assigned to the person asking. Picking an issue assigns it to the picker; an issue picked from backlog passes through selected. Merges sit in in progress: `ready-for-agent` issues assigned to the person, with an open PR and an approval that counts. Any other `ready-for-agent` issue is an implementation. An issue in in progress whose approval was withdrawn, that stopped, or whose spec changed is implemented again on its existing branch and PR: in the issue command's session, or in the agent loop once the person handed it back with a `Resume:` comment newer than its `Withdrawn:` or `Stopped:`. Without that comment an in-progress `ready-for-agent` issue is being implemented by the issue command in a person's session, and the loop leaves it alone (one actor at a time). An issue blocked by another issue (a dependency link to an issue that is not done) waits out of the queue until that issue is done; a dependency between issues is the link, never a label, and `blocked` stays for a block by a person. The status never excludes an issue from the queue; only the label, the assignee, the markers and dependency links do. Merges go before implementations.

An issue created or found during work on an issue that is selected or later (a sub-issue from a grill, a prerequisite) goes to selected right away when that issue cannot be finished without it. Related issues that are not required stay in backlog for the product owner to order.

## Grill (`needs-triage` → `ready-for-agent` or `ready-for-human`)

An issue the team specified in an architecture review ([COMMANDS](COMMANDS.md)) as a plain refactor has had its grill there: it is created with its spec and `ready-for-agent`. Every other issue from an architecture review starts at `needs-triage` and is grilled.

1. Check the project's Definition of Ready.
2. Premise before root cause: reproduce the reported symptom on the current target branch, with the pinned versions of the external tools the issue depends on. A reproduction already recorded on the same commit and versions counts, so a fresh issue passes at once and an old one gets a new run. The topic summary records what was run, the commit, the versions and the result. A premise that no longer holds (the symptom is gone, behaviour the issue relies on changed, the need moved elsewhere) stops the grill: the person decides between closing the issue as one the team will not do and rewriting it on the current premise.
3. Root cause before shape: trace the reported problem to the structure that produces it and lay out two candidates side by side, the patch and the architectural fix, each with its cost and what it leaves behind, in the vocabulary of deep modules and seams. That vocabulary is for the analysis: the person reads plain words, each design term replaced or explained in one sentence at its first use. Each candidate is checked against the long-term direction (`a-sdlc-binding/README.md`): one that deepens an assumption the direction will remove is named as debt.
4. Method: recommend a grill or a decision map ([COMMANDS](COMMANDS.md)); the person picks. A decision map when the issue holds several independent decisions that each need their own research or prototype, or when it will not fit in one session; a grill otherwise. A decision map ends like a grill: the steps below hold for it.
5. Grill step, or decision map step ([COMMANDS](COMMANDS.md)): rounds until the frontier is empty, glossary and decision records updated inline. The person picks between the candidates.
6. Write the spec into the issue description (shape of the spec step, without creating a new issue) and the reasoning into the topic summary ([KNOWLEDGE-REPO](KNOWLEDGE-REPO.md)).
   The spec names the root cause and states whether the change is an architectural fix or a deliberate patch, with the reason.
7. The person decides the outcome: agent or human. Replace `needs-triage` with the chosen label.
   A grouping issue (epic, story) belongs to the product owner: its description stays as it is, and the grill's result goes into a comment on it. The person picks the shape. One change: the grouping issue is one track with the chosen label, and its children without a stage label are its tickets, implemented on its branch in one PR. Separate changes: sub-issues under it, each its own track with the label the person picks, and the grouping issue itself gets `ready-for-human`.
8. Journal line, sync.

Done when the issue carries exactly one stage label and its description holds the spec, root cause and chosen shape included (for a grouping issue: the comment or the sub-issues hold it); or, when the premise no longer holds, the issue is closed with the reason or rewritten on the current premise and the topic summary holds the reproduction.

## Implementation loop (`ready-for-agent` → `ready-for-human`)

Runs end to end without asking for confirmation of each step. Code rules: [CODE-REPOS](CODE-REPOS.md).

1. Move the issue to in progress (from backlog: through selected), assign it to the person running the loop. An issue already in in progress keeps its branch, worktree and PR; the loop resumes there.
2. Worktree and branch for the issue; topic folder if missing.
3. Implement: the issue's branch is the integration branch, in its own worktree; each work unit (the issue's tickets, that is its open sub-issues without a stage label, or the issue alone when it has none) runs through the test-first implementation step; then a quick look at the impact on existing tests: which tests, end-to-end included, exercise the changed behaviour (a search through the test sources, not a run); one the change visibly breaks or leaves stale is fixed in the same branch; commit; push (or ask the person to push, see [WRITE-ACCESS](WRITE-ACCESS.md)). The review, the PR, CI and labels follow steps 4 to 9.
4. Review step against the target branch. Fix every hard violation and missing requirement, push, review again; at most 3 rounds. A fix that changes documentation only is checked by reading its diff, without a new round. A red round whose findings are only mechanical (code style such as comments, visibility or order of items, or a failing test whose fix is obvious) does not count towards the limit: the fix is checked by reading its diff and by green CI. A finding that names a class of violation is fixed with a search or script that finds the whole class across the branch's diff, and its empty result is part of that check. A missing requirement or a design flaw always takes a review round. Each round's verdict goes into the topic summary when the round ends, as the review gave it: the round, the hard violations and missing requirements with the commit that fixed each, the judgement calls, the structural observations. A third round still red with a finding that is not mechanical: stop, hand over with `ready-for-human` and a comment listing what remains and what earlier rounds fixed.
5. Check the project's Definition of Done. Open the PR against the target branch with the body from the PR description step.
6. Once the PR is open, draft the closing comment in the topic folder with the PR's link (file name in the project's [KNOWLEDGE-REPO](KNOWLEDGE-REPO.md) binding; shape in the archive command, language of the issue).
7. Monitor CI until every check finishes; on a failure diagnose, fix, push, monitor again. A run the issue's acceptance criteria require (an end-to-end run as proof of the fix) happens here, on the PR's head commit, and its result goes into the review outcome; the impact look of step 3 stays a search.
8. Post the review outcome as an issue comment, written from the verdicts in the topic summary (shape: [COMMANDS](COMMANDS.md), review).
9. When the latest `Approved:` comment counts and names the PR's current head commit (the person approved the PR while the loop was finishing it), keep `ready-for-agent` and go on with the merge by an agent (section Review and merge below). Otherwise replace `ready-for-agent` with `ready-for-human`; an approval for an older head commit is named in the review comment as no longer matching. Journal line, sync.

Done when the PR is open, CI is green, the review comment is posted and the label is swapped, or the agent merge has taken over.

When implementation shows that the spec leads to a patch over a deeper problem, the loop keeps the agreed scope: it stops with `ready-for-human` and a `Stopped:` comment that describes the deeper problem and proposes the architectural fix. Widening the scope is the person's decision.

A deeper problem next to the scope, one the spec does not lead into a patch over, does not stop the loop: the loop finishes the issue and the architecture note records the problem.

When the loop cannot finish (spec drifted, impossible, environment broken, a decision needed): set `ready-for-human`, comment `Stopped: <reason>. Needs: <decision or action>.`, journal line, sync. Nothing is guessed.

## Review and merge (`ready-for-human` with an open PR)

The issue command walks the person through the PR and the review comment. The person then merges the PR or approves it for an agent to merge.

- Approval: on the person's explicit word in the issue command or in the agent loop's session, comment `Approved: PR <link> at <head commit>. <after-merge scope>` and set `ready-for-agent`; the after-merge scope is optional, in the person's words: what the agent does once the change lands (run a workflow, wait for its result, keep the issue open, move or assign another issue); the assignee stays. Only the issue command or the agent loop's own session writes an approval, and only on that word; the loop's subagents never write one. Commands write to the issue tracker with the person's account, so the comment's author does not show who approved; this rule does.
- Withdrawal: on the person's explicit word in the issue command or in the agent loop's session, comment `Withdrawn: PR <link> at <head commit>. <reason>` and set `ready-for-human`; the assignee stays. An approval counts while no `Withdrawn:` or `Stopped:` comment is newer than it; a `ready-for-agent` issue whose approval no longer counts is an implementation again ([Queue](#queue)).
- Resume by the agent loop: on the person's word in the issue command or in the agent loop's session, after a `Withdrawn:` or `Stopped:` comment, comment `Resume: <scope>.` and set `ready-for-agent`; the loop resumes the implementation on the existing branch. Without that word the issue command runs the implementation loop in the person's session.
- Merge by an agent (`ready-for-agent`, open PR into the default target branch, an approval that counts): the PR's head commit equals the one in the latest approval and CI is green; the agent adds the PR to the code host's merge path, watches it until the change lands on the target branch, carries out the approval's after-merge scope, step by step, with one issue comment listing each step and its result (an empty scope gets that comment in one sentence), and then runs the archive command for that one issue unless the scope keeps it open. A different head commit, red CI, a merge path that rejects the PR, or an after-merge step that cannot be done: `ready-for-human` and a `Stopped:` comment, and the steps after it are skipped; nothing is retried.
- Merge by the person: after the merge the person says so (or runs the issue command again) and the archive command runs for that one issue.

The archive command moves the issue to done, removes its stage label and `blocked`, posts the closing comment draft, removes the worktree, moves the folder to the archive. Journal line, sync.

## Markers

Comments whose first line starts with a marker carry the pipeline's state between the person, the issue command and the agent loop:

| Marker | Written by | Means |
|---|---|---|
| `Approved:` | the issue command or the agent loop's session, on the person's word | merge this PR at this head commit, then the after-merge scope |
| `Resume:` | the issue command or the agent loop's session, on the person's word | the loop resumes the implementation on the existing branch, within the scope |
| `Withdrawn:` | the issue command or the agent loop's session, on the person's word | the approval no longer counts |
| `Stopped:` | the agent, loop or session | the agent hands the issue back, with what it needs |
| `Blocked:` | whoever hits the block | a person must act, with `blocked` |

The newest marker wins: `Approved:` and `Resume:` count while no `Withdrawn:` or `Stopped:` is newer. `Approved:`, `Resume:` and `Withdrawn:` count only when their author is the account the commands write with; from anyone else they are plain comments.

## Close-out

A topic is finished when its issue reaches done or closed, whoever moved it there. Its worktree goes away and its folder moves to the archive. The pipeline view lists every topic waiting for that; the agent loop runs the archive command for it, or the issue command when the person opens the issue first.

## Blocked

Comment on the issue, first line: `Blocked: <what is needed>. Blocker: <name>.` Add `blocked`. When the blocker has an account in the issue tracker, assign the issue to them and name in the comment who it returns to; otherwise the issue stays with you and the pipeline view shows it under "blocked on me" with its `Blocked:` line and the date of the last comment, the last ping. Unblocking: the blocker removes `blocked`, reassigns if needed, comments what was done.

## Test status

Only a person moves an issue to test, after the PR is merged, when they want it tested.
