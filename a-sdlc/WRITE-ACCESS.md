# Write access

How the agent gets its changes out of its environment. The project's tools: `a-sdlc-binding/WRITE-ACCESS.md`.

## Principle

- The agent pushes; a person is not a relay for every commit.
- Never with a developer's personal SSH key: a key that opens many doors does not belong in an agent's hands.
- One credential per person, scoped to the code host, revocable without touching anything else.
- Until the agent has its credential, a command that has something to push ends with `push needed` and the person pushes.
- A change the agent's credential is not allowed to push is still made, never left out or reduced to a remark in the report: the agent commits it on the issue's branch after its last pushed commit, names in the report, in the issue's comment and, as a step for the person, in the PR description the branch, the commit, the files and the command, and asks the person to push it. Until the person pushes, the issue waits for them (`ready-for-human`).
- The knowledge repo follows the same rule: the sync script commits and pushes; when its push fails, it ends with `push needed` and the person pushes.
- The credential reaches the code host as the person, so what the agent can break is bounded by the code host's own rules, not by the agent's: the protections a repository needs before the agent pushes to it are part of the binding ([BINDING](BINDING.md), code host and CI). A prompt-injected agent that pushes to a branch with an existing pipeline runs its code there with that pipeline's secrets; branch and tag protection, protected secrets and review by a second person are what stops it.
