# a-SDLC

Agentic Software Development Life Cycle with Security in mind: how a team produces and maintains software with agents, from idea to production. Vocabulary in [GLOSSARY](GLOSSARY.md).

`a-sdlc/` holds the process only and names no tool. How a project realises each page with its own tools lives in `a-sdlc-binding/`, one file per page with the same name; [BINDING](BINDING.md) creates it. The project's tools: `a-sdlc-binding/README.md`.

## Principle

- a-SDLC is a layer above tools. Skills, commands and workflows are an implementation that can be replaced; the process cannot depend on one of them.
- Any role enters at any moment, produces within an hour, leaves at any moment. The knowledge repo is the onboarding of every role, including roles we do not know yet.
- Everyone is a full-stack developer, including UX, PM, tester. A specialist's value is better answers in a grill; the model supplies the code and the general knowledge.
- The developer is a process steward: defines requirements, decides in grills, accepts results. The agent produces the rest.
- People set direction: the product owner orders the backlog and the selected pool; priorities in the issue tracker say what matters now (clients, management).
- Work is asynchronous. Pipeline during the day, background processes around the clock, each on the machine of the person who owns it.
- Fix the cause, not the symptom. Every change looks past the reported problem to the structure that produced it and leaves the architecture better. A patch is a deliberate, stated choice (a hotfix, a time limit), never the default.
- Every change moves toward the project's long-term direction and adds no debt against it: no new code that a planned direction would have to remove. The direction and the project's KPIs live in the project's binding README; an agent unsure which goal a change serves reads them there, and a team that has not set its KPIs yet says so in the same place.
- The architecture improves itself: an agent that sees a structural problem outside the scope it may change records it instead of widening the scope or dropping it, and the team turns the records into issues at its cadence ([CADENCE](CADENCE.md), architecture review).
- Review is continuous and done by the agent that produced the change; a person approves, then merges or hands the merge to an agent.
- The agent pushes code, never with a developer's personal SSH key.

## Elements

| Element | Page |
|---|---|
| Knowledge repo: what lives here and how it is written | [KNOWLEDGE-REPO](KNOWLEDGE-REPO.md) |
| Pipeline: an issue from new to merged | [PIPELINE](PIPELINE.md) |
| Commands: the contract of each command and step | [COMMANDS](COMMANDS.md) |
| Code repos: worktrees, branches, commits | [CODE-REPOS](CODE-REPOS.md) |
| Onboarding: integrations, repos, identity | [ONBOARDING](ONBOARDING.md) |
| Background processes: dependency bumps, security, maintenance, auto-daily | [BACKGROUND-PROCESSES](BACKGROUND-PROCESSES.md) |
| Write access: how the agent pushes | [WRITE-ACCESS](WRITE-ACCESS.md) |
| Cadence: recurring activities (retro review, architecture review, binding review) and the binding check | [CADENCE](CADENCE.md) |
| Binding: tying the process to a project's tools | [BINDING](BINDING.md) |

## Getting started

1. Clone the knowledge repo, then the code repos as the onboarding binding lists them ([ONBOARDING](ONBOARDING.md)).
2. Connect the integrations the onboarding binding lists.
3. Run the onboarding command ([COMMANDS](COMMANDS.md)): it writes your private identity file, your person file and your git identity.
4. Run the morning command.
