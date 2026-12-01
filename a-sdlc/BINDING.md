# Binding

The procedure that ties a-SDLC to a project's tools (a-SDLC binding in [GLOSSARY](GLOSSARY.md)). A project runs it when it adopts the process, element by element, and comes back to the elements it skipped; a breaking change in the process needs a new binding.

## Principle

- `a-sdlc/` holds the process and names no tool; the project's tools are named only in `a-sdlc-binding/`.
- `a-sdlc-binding/` has one file for every page of `a-sdlc/` that the project realises, with the same file name. Each file starts with a link back to its page and holds only what the page leaves to the project: tool names, values, paths, people.
- Every command and step in [COMMANDS](COMMANDS.md) has exactly one implementation in the project (a skill, script or documented manual procedure), and that implementation meets the contract.
- The project's agent entry file points to `a-sdlc/` and `a-sdlc-binding/` together, page by page.
- The binding has one owner, named in its README. `a-sdlc/` may be updated from upstream at any time; the binding check ([CADENCE](CADENCE.md)) shows every morning where the binding no longer answers the process, and the binding review closes the gaps with the owner at the team's cadence.
- Each project decides which tools outside the process it keeps (helper commands, personal skills, experiments); the commands binding lists them, so the binding review can tell them from excess.
- A binding may be partial. Any element, a whole page or one command, step or catalog row, can be skipped for now; the binding lists it as skipped with the date, and the binding review offers it again at the team's cadence ([CADENCE](CADENCE.md)). An element the project will not realise is listed as not realised and is not offered again.

## Procedure

The binding command walks the person through it as a guided conversation, one element at a time, never as one long questionnaire.

1. Order. The elements in the order that makes the first commands work soonest: knowledge repo, pipeline (issue tracker, code host and CI), commands, onboarding, write access, code repos, cadence, background processes. The person may reorder or stop after any element; what is bound stays bound.
2. One element per turn. For the element: two sentences on what it gives the team and which commands need it, then at most three questions. Each question comes with what the agent already found (integrations that answer, files in the repo, the code host's settings it can read) and a recommended answer, so the person confirms or corrects instead of inventing. A question whose answer the agent can look up is not asked. The person answers, skips the element, or marks it not realised.
3. Write it at once. A bound element gets its `a-sdlc-binding/` file or row before the next element starts; a skipped or not realised one gets its line in the binding's README. The binding check ([CADENCE](CADENCE.md)) runs after each element and its findings for that element are fixed or skipped before moving on.
4. Close. The agent entry file has a table "before you do X, read `a-sdlc/<page>` and `a-sdlc-binding/<page>`" for the bound pages, the list of commands and the session rules (writes to the tracker without asking, posting to chat asks, trust what is coded, questions instead of guesses); the sync script and session-end hook exist, private files are ignored, and a fresh person runs the onboarding command and the morning command. Every gap goes into the matching binding file or the skipped list.

What each element asks, for the agent to turn into questions:

- Knowledge repo (`KNOWLEDGE-REPO.md`): remote and branch, reader and link syntax with examples, extra folders, the closing comment file name, the journal line with the real session id variable, the sync script and hook, the conflict marker.
- Pipeline (`PIPELINE.md`): the issue tracker's project, statuses for the six process statuses ([PIPELINE](PIPELINE.md)) and their query names, issue types for grouping and working issues, the four labels, the queue query, the product owner, the skill for each step; the code host and CI: organisation, repositories, target branch, how a PR merges.
- Commands (`COMMANDS.md`): the implementation of each command and step, the tools kept outside the process, the files commands keep outside the repo's history (agent loop heartbeat).
- Onboarding (`ONBOARDING.md`): the variant, the integrations table, the repositories table, the private identity file's path and shape.
- Write access (`WRITE-ACCESS.md`): the credential, how a push runs today, who pushes the knowledge repo, and the protections the code host enforces because the agent pushes with a person's credential: the default branch and the release branches take changes only through a PR reviewed by a second person; release tags cannot be moved or deleted; CI secrets that reach a deploy are bound to protected branches, never available to a pipeline from any branch; no pipeline deploys on a plain push; where the agent must never push, signed commits are required. The credential reaches every repository the person can write to, so this is decided per repository the agent will touch.
- Code repos (`CODE-REPOS.md`): the code repo directory, the main checkouts, the worktree commands, the files never staged, the code repo rules that span repos, how a branch runs as a separate instance.
- Cadence (`CADENCE.md`): cadence, owner and trace of each recurring activity.
- Background processes (`BACKGROUND-PROCESSES.md`): owner and state of each process, open questions.
- README (`README.md`): the agent runtime, the binding owner, the skipped and not realised elements, the getting-started steps with the real command names; written first and updated after each element.
- Team chat (workspace and channels), model access (API or subscription) and the agent runtime (where the agent runs, how commands are installed, how the session id is read, how a session-end hook runs) are asked in the element that first needs them.

Done for now when every element is bound, skipped or not realised, and the closing run passed. Skipped elements are not debt the binding has to clear before work starts; the binding review brings them back.
