# a-SDLC

Agentic Software Development Life Cycle with Security in mind: a process for a team that builds and maintains software with AI agents, from an idea to a merged change.

The process is written for people and agents alike. A person reads it to know who decides what; an agent reads it to know what to do next, what it may change on its own and when to stop and ask.

## The idea

Agents produce the code. What a team still has to own is the direction, the decisions and the acceptance of results. a-SDLC is built around that split:

- The developer is a process steward: defines requirements, decides in grills, accepts results. The agent produces the rest: research, code, tests, the review of its own work.
- Every role enters at any moment and produces within an hour. Everything the team knows that is not code lives in a knowledge repo: decisions, topic folders, meetings, people. That repo is the onboarding of every role, including roles nobody has thought of yet.
- One actor moves an issue at a time, and the stage lives in the issue tracker, so any teammate (or agent) running the same command on the same issue gets the same next step.
- Decisions stay with people. An agent implements a fully specified issue and opens a pull request that passed its own review and green CI; a person approves the merge. An agent merges only after that approval.
- Fix the cause, not the symptom. Each issue is traced to the structure that produced it, and the person picks between the patch and the architectural fix with both costs on the table.
- The architecture improves itself. An agent that sees a structural problem outside its scope records it instead of widening the scope; the team turns the records into issues at its cadence.
- Security runs through the pipeline: the agent never pushes with a developer's personal SSH key, protections the code host enforces are decided per repository, and any change that loosens a protection is its own question in the grill.

## How an issue moves

```mermaid
flowchart LR
  new([New issue]) --> grill[Grill: person and agent<br/>agree on the spec]
  grill -->|ready-for-agent| impl[Agent implements,<br/>reviews, opens PR]
  grill -->|ready-for-human| human[Person implements<br/>or decides]
  impl -->|ready-for-human| review[Person reviews the PR]
  human --> review
  review -->|approved| merge[Agent merges]
  review -->|merged by the person| done([Done])
  merge --> done
```

The labels `needs-triage`, `ready-for-agent`, `ready-for-human` and `blocked` say whose move it is. Around the pipeline run background processes (dependency bumps, security scans, maintenance) and recurring reviews where the team reads what the agents noted about their own work and about the architecture.

## Process and binding

a-SDLC names no tool. The pages in [`a-sdlc/`](a-sdlc/README.md) describe the process; each project describes how it realises every page with its own tools (issue tracker, code host, chat, agent runtime) in its own `a-sdlc-binding/` folder, one file per page with the same name. The [binding procedure](a-sdlc/BINDING.md) walks a project through it element by element, and a binding may stay partial: skipped elements come back at the team's cadence.

| Page | What it covers |
|---|---|
| [README](a-sdlc/README.md) | principles and the list of elements |
| [PIPELINE](a-sdlc/PIPELINE.md) | an issue from new to merged: stages, labels, queue, grill, implementation loop, review and merge |
| [COMMANDS](a-sdlc/COMMANDS.md) | the contract of every command and step |
| [KNOWLEDGE-REPO](a-sdlc/KNOWLEDGE-REPO.md) | what lives in the knowledge repo and how it is written |
| [CODE-REPOS](a-sdlc/CODE-REPOS.md) | worktrees, branches, commits, where new code goes |
| [ONBOARDING](a-sdlc/ONBOARDING.md) | what a person needs to start |
| [BACKGROUND-PROCESSES](a-sdlc/BACKGROUND-PROCESSES.md) | recurring automated work outside the pipeline |
| [WRITE-ACCESS](a-sdlc/WRITE-ACCESS.md) | how the agent gets its changes out |
| [CADENCE](a-sdlc/CADENCE.md) | recurring team activities and the binding check |
| [BINDING](a-sdlc/BINDING.md) | tying the process to a project's tools |
| [GLOSSARY](a-sdlc/GLOSSARY.md) | the vocabulary |

## Status

This is the first public version, taken from the knowledge repo of the team that builds Speedwave at Speednet, where the process runs day to day. Versioning and a way for projects to take updates are not decided yet.

## License

[MIT](LICENSE)
