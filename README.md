# a-SDLC

Agentic Software Development Life Cycle with Security in mind: how a whole team, not only its developers, builds and runs software with AI agents, from a conversation in a meeting to a change in production and the lessons drawn from it.

a-SDLC is a process, written for people and agents alike. A person reads it to know who decides what; an agent reads it to know what to do next, what it may change on its own and when to stop and ask.

## The idea

Agents produce the code, the research, the notes and the reports. People set the direction, make the decisions and accept the results. Everything in between is written down in one place the whole team and every agent read: the knowledge repo.

- One knowledge repo per project, next to the code repos. It holds what is not code: decisions and their reasoning, a folder per topic of work, meeting notes, people, work journals, the vocabulary. Sharing is automatic: work in the repo is committed and merged with the team without anyone remembering to.
- Any role enters at any moment and produces within an hour. The knowledge repo is the onboarding of every role, including roles nobody has thought of yet.
- The routine is automated. Meetings turn into notes, notes into issues, issues into specs, specs into pull requests; recurring checks run around the clock and report where people already look.
- Decisions stay with people. An agent implements an issue a person specified with it, reviews its own work and opens a pull request with green CI; a person approves the merge.
- Fix the cause, not the symptom, and let the architecture improve itself: agents record structural problems they see outside their scope, and the team turns them into work at its own cadence.
- Security runs through the whole cycle: the agent never pushes with a developer's personal SSH key, the protections of the code host are decided per repository, and any change that loosens a protection is a question a person answers explicitly.

## The whole cycle

```mermaid
flowchart LR
  meeting([Meeting or idea]) --> note[Meeting note<br/>and handoff]
  note --> issue[Issue]
  issue --> grill[Grill: person and agent<br/>agree on the spec]
  grill --> impl[Agent implements,<br/>reviews, opens PR]
  impl --> review[Person reviews<br/>and approves]
  review --> merge[Merge, archive,<br/>test when wanted]
  merge --> notes[Retro and<br/>architecture notes]
  notes --> reviews[Team reviews<br/>at its cadence]
  reviews --> issue
  bg[Background processes:<br/>dependencies, security,<br/>health, auto-daily] --> issue
```

- Meetings. A recorded meeting becomes a note in the knowledge repo: threads, decisions, a tasks table, unclear fragments. A thread the team wants done gets a handoff, and the agent loop turns it into an issue with first research attached. Every issue the meeting touched gets a line in its topic folder.
- Issues. Anyone can report a bug or an idea, with or without access to the code; the agent asks for what is missing. The product owner orders the backlog.
- Grill. Before anything is built, the agent interviews the person: expected behaviour first, then the root cause, the patch and the architectural fix side by side with their costs. The result is a spec with acceptance criteria in the issue and the reasoning in the topic folder.
- Implementation. An agent loop takes specified issues from the queue in priority order, works test-first, reviews its own change against the spec and the repo's rules, opens the pull request, watches CI and hands the issue back.
- Review and merge. A person reviews the pull request with the agent's review comment, then merges it or approves it for the agent to merge. The issue's folder moves to the archive with a closing comment.
- Learning. Every agent run leaves a retro note (what slowed or misled it) and an architecture note (structural problems it saw). The team reads them in recurring reviews and turns the ones it agrees with into work.
- Around the clock. Background processes bump dependencies, scan for security problems, check production health, review pull requests and write an auto-daily: the last 24 hours, blockers, the state of epics.

## For everyone in the organisation

a-SDLC treats everyone as able to deliver: UX, PM and tester included. A specialist's value is better answers in a grill; the model supplies the code and the general knowledge.

- Leadership and managers read the state of a project without asking for a status report: the auto-daily, meeting notes with decisions and owners, epics with their done and open children, and the work journals of every person.
- Product owners and PMs set direction in the issue tracker (priority, rank, the selected pool) and see where each issue is and whose move it is. A meeting thread becomes an issue without anyone writing it up by hand, and every topic has a summary of what was decided and why.
- Developers act as process stewards: they define requirements, decide in grills and accept results, while the agent does the implementation, the review and the paperwork. Each morning the agent proposes the day's work from the pipeline, the journal and recent meetings.
- Testers get a spec with acceptance criteria and expected behaviour before code is written, a review comment on each pull request with the CI results and what was not run or not verified, and the test status as a step a person sets after the merge. Bugs go in through the same intake as everything else.
- Every newcomer starts with a guided onboarding and the knowledge repo: within the first hour they read what the team knows and run the same commands as everyone else.

## How work is coordinated

The stage of each issue lives in the issue tracker as a label that says whose move it is: `needs-triage`, `ready-for-agent`, `ready-for-human`, `blocked`. One actor moves an issue at a time, and any teammate or agent running the same command on the same issue gets the same next step. A blocked issue names the person who can unblock it and shows up first in that person's list.

## Process and binding

a-SDLC names no tool. The pages in [`a-sdlc/`](a-sdlc/README.md) describe the process; each project describes how it realises every page with its own tools (issue tracker, code host, chat, agent runtime) in its own `a-sdlc-binding/` folder, one file per page with the same name. The [binding procedure](a-sdlc/BINDING.md) walks a project through it element by element, and a binding may stay partial: skipped elements come back at the team's cadence.

| Page | What it covers |
|---|---|
| [README](a-sdlc/README.md) | principles and the list of elements |
| [KNOWLEDGE-REPO](a-sdlc/KNOWLEDGE-REPO.md) | what lives in the knowledge repo, meeting notes and handoffs, journals |
| [PIPELINE](a-sdlc/PIPELINE.md) | an issue from new to merged: stages, labels, queue, grill, implementation loop, review and merge |
| [COMMANDS](a-sdlc/COMMANDS.md) | the contract of every command and step, from onboarding and the morning plan to the reviews |
| [BACKGROUND-PROCESSES](a-sdlc/BACKGROUND-PROCESSES.md) | recurring automated work outside the pipeline |
| [CADENCE](a-sdlc/CADENCE.md) | recurring team activities and the binding check |
| [CODE-REPOS](a-sdlc/CODE-REPOS.md) | worktrees, branches, commits, where new code goes |
| [ONBOARDING](a-sdlc/ONBOARDING.md) | what a person needs to start |
| [WRITE-ACCESS](a-sdlc/WRITE-ACCESS.md) | how the agent gets its changes out |
| [BINDING](a-sdlc/BINDING.md) | tying the process to a project's tools |
| [GLOSSARY](a-sdlc/GLOSSARY.md) | the vocabulary |

## Status

This is the first public version, taken from the knowledge repo of the team that builds Speedwave at Speednet, where the process runs day to day. Versioning and a way for projects to take updates are not decided yet.

## License

[MIT](LICENSE)
