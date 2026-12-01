# Code repos

Application code lives in git repositories checked out inside the knowledge repo's working directory, outside its history. Which repos and where: [ONBOARDING](ONBOARDING.md). The project's tools: `a-sdlc-binding/CODE-REPOS.md`.

## Principle

- One issue, one branch, one worktree, one topic folder, all named with the same slug. The issue key is the identity; the slug is a hint.
- The main checkout of a repo always shows the main branch and is never edited; every change happens in a worktree.
- Rules tied to the code (style, tests, CI gates, architecture) live in the code repo's own agent instructions and rules; read them before working there. This page holds only what spans repos.
- Trust what is coded. Markdown and the issue tracker can be stale; the code cannot.
- Everything a change needs for review travels with it: commit messages, PR body, CI green.

## Layout

- One directory, ignored by the knowledge repo, holds every code repo.
- Each code repo has one main checkout on its integration branch, read-only for everyone; worktrees are created from it.
- One worktree per issue, next to the main checkout, named after the repo and the issue (key and slug); branch `<type>/<KEY>-<slug>` (`feat`, `fix`, `chore`, `docs`).
- A worktree never tracks the integration branch as its upstream.

## Slug

1-4 lowercase ASCII words joined with `-`, taken from the issue summary: nouns that identify the topic, not the action (`pii-ner`, not `add-pii-ner-support`). No issue type and no key inside. An existing branch's slug wins. Before creating a folder or worktree, look for an existing topic folder (active or archived) and worktree with the same key; a key with an existing folder or worktree never gets a second one, rename instead.

## Where new code goes

- Domain goes into a leaf module; the central module keeps the adapters. A type, a composition rule or a validation that more than one component reads lives in a module of its own, with a small interface and no input or output. The central module and the other components depend on the leaf, never the other way round. Reading configuration, rendering files, restarting processes stays in the central module, as an adapter over the leaf.
- Grill: each candidate names where its new code lives. A candidate that adds to the largest module says why a leaf is not the place.
- Implementation: a shared type or pure rule in a module that does not own it moves to its leaf before the PR opens, with its tests.
- Review: a shared type or pure rule in a module that does not own it is a hard violation.

Vocabulary (module, interface, seam, adapter): the code design step. Which module is central, which leaves exist, how a new leaf is registered: `a-sdlc-binding/CODE-REPOS.md`.

## Commits

- Stage by path; read the working tree status before every commit. Staging everything at once is for the knowledge repo's auto-sync only ([KNOWLEDGE-REPO](KNOWLEDGE-REPO.md)).
- Local files written by the host or the person (run logs, private notes) are never staged.
- Amend only when asked.
- Push: [WRITE-ACCESS](WRITE-ACCESS.md).

## Running a branch

A branch runs as a separate instance next to the one the person works in, with its own data directory, so a test never touches the running session.
