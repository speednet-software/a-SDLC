# Onboarding

What a person needs on their machine to work in the project. The onboarding command walks through it ([COMMANDS](COMMANDS.md)). The project's tools: `a-sdlc-binding/ONBOARDING.md`.

## Principle

- Onboarding follows the team's variant of a-SDLC: which model access (API or subscription), whether background processes run, which integrations. The process itself is the same for every variant.
- Identity is private and local: who you are lives in a private, untracked file in the knowledge repo, never in the repo's history.
- Everything a newcomer needs to clone or connect is listed in one place, nowhere else.

## What the binding lists

- The variant the team runs.
- Integrations: each external service the commands use, with its scope.
- Repositories: the knowledge repo and every code repo, with path and remote.
- The private identity file: its location and shape (name, commit email, person file, communication preferences, what differs on this machine).
- Git identity for the knowledge repo: set in the repo's local config by the onboarding command.
