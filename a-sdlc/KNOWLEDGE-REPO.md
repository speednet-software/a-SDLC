# Knowledge repo

Everything about the project that is not code, written for people and agents alike, readable in a plain markdown reader without an agent. Terms in [GLOSSARY](GLOSSARY.md). The project's tools: `a-sdlc-binding/KNOWLEDGE-REPO.md`.

## Principle

- One knowledge repo per project, however many code repos. It holds decisions, topic folders, meetings, people, the process; code rules stay with the code.
- Reasoning lives with the issue, actions live in the journal, vocabulary lives in the glossary. Each fact has one home.
- Every mention links its target, so a reader can follow any name to its page.
- Sharing is automatic: work in the repo is committed and merged with the team without anyone remembering to.
- Private material (identity, local tokens, host logs) never enters the repo.
- Everything the agent prepares for a person (a report, an explainer page, a diagram, a document) is a file in the repo, in the topic folder it belongs to. It is never published on an external hosting service, even a private one.

## Layout

- `a-sdlc/`: this process, without tool names.
- `a-sdlc-binding/`: how the project realises each page of `a-sdlc/` with its tools, one file per page with the same name ([BINDING](BINDING.md)).
- `topics/`: one folder per topic of work. `topics/<key>-<slug>/` for an issue (key in lowercase), `topics/<slug>/` for analysis without an issue. `topics/` holds only active work: a topic whose issue is still in backlog lives under `topics/backlog/`, a topic whose issue is done under `topics/archive/`. A folder moves between them when its issue changes status, and every link to it moves with it.
- `meetings/YYYY-MM-DD-<type>.md`: meeting notes.
- `people/<slug>.md`: one file per person, index in `people/README.md`.
- `journal/<person-slug>/YYYY-MM-DD.md`: work journals.
- The lessons-learned folder: retro notes and their reviews ([Lessons learned](#lessons-learned)).
- The architecture folder: architecture notes and their reviews ([Architecture notes](#architecture-notes)).
- `GLOSSARY.md`, `DOR.md`, `DOD.md`: project vocabulary, Definition of Ready and Definition of Done.
- The code repo directory ([CODE-REPOS](CODE-REPOS.md)), ignored by git.
- The agent's commands and scripts shared with the team; private files next to them are ignored by git.
- A private exchange folder, ignored by git, for files passed between the person and the agent that do not go into the repo: a screenshot or file the person cannot paste into the conversation, something the person asks the agent to prepare on the side, related to a task or not. The agent never reads it on its own and no command scans it: the agent opens a file there only when the person names it, and writes there only when the person asks. Nothing in it is a source of truth: a decision or fact that matters moves to its topic folder, and no tracked file links into it.

## Linking

A link at every mention:

- people: their person file, with the display name as the link text; nicknames and misspellings resolve to the real person
- issues: the key in text plus a link to the topic folder's summary (or the file that exists when there is no summary yet)
- meetings, DOR/DOD, any note: a link to the file
- code: a backticked path, never a link

A plain name, bare key or bare title is acceptable only when no target file exists. The link syntax is the one the team's markdown reader resolves.

## Topic folders

The topic folder is where work on an issue leaves its result; a topic without an issue gets a folder with the same files. Returning to a topic starts here, by key prefix, before rereading the issue or grepping the code.

- `SUMMARY.md`: the anchor. The problem, what was checked and how, what was decided and why, what was rejected and why; written so the topic can be picked up later without replaying a conversation.
- `HANDOFF.md`: the meeting handoff the issue was created from, with the code research; the grill starts from it.
- `CONVERSATION-YYYY-MM-DD.md`: progress of one session on a topic spanning several; `SUMMARY.md` stays the one current picture.
- The closing comment, drafted when the PR opens.
- Fixtures, test cases, drafts, generator scripts, issue drafts.
- `scratch/`: what a test run or a script generates in the folder (clones, environment files, outputs). Ignored by git; it moves with the folder.

Code never goes here; the folder links the branch, commit, PR and issue. Code references are `path:line` plus the branch and date they were verified on.

## Meeting notes

A meeting recorded in the project is persisted without asking:

- `meetings/YYYY-MM-DD-<type>.md`, structure of the previous notes in that folder: source and participants line with a link to the previous meeting, main threads, decisions, tasks table (who, what, deadline), unclear fragments. An existing file for that date is updated, never duplicated.
- Every person file the meeting touches gets project-facing facts only (role, areas, project threads, `updated` in frontmatter). A new recurring person gets a file and a row in `people/README.md`.
- An issue discussed in the meeting gets a line in its folder (carried over by the meeting note to topics step, [COMMANDS](COMMANDS.md), when the note arrives without it); a readiness or completion criterion that surfaces goes into `DOR.md` or `DOD.md`.
- A thread someone asks an agent to turn into an issue gets a meeting handoff, `meetings/YYYY-MM-DD-<type>-handoff-<slug>.md`, linked from the note: the request (who asked, when, why, priority, for whom when the thread names a person), the problem, general research, hypotheses, what is to be done in the project. A handoff only one person may turn into an issue names that person as its owner; only that person's agent loop or session takes it. The meeting handoff step ([COMMANDS](COMMANDS.md)) makes it an issue, moves it to the issue's topic folder as `HANDOFF.md` and repoints the note's link to the issue key.
- Writing notes needs no confirmation; posting to the issue tracker or team chat does.
- The reply ends with the list of files written or changed.

Informal language in transcripts reads as informal: sarcasm is not a decision.

## People

Project-facing facts only: role, areas, project threads. No opinions, no private matters, nothing about other projects.

## Work journal

`journal/<person-slug>/YYYY-MM-DD.md`, one file per person per day, header `# YYYY-MM-DD`, then one line per action, appended by the command that acted or by the session-end sync, never by hand:

```
- HH:MM <issue key linked to its topic>: <action>. session <agent session id>
```

Actions only: label changed, PR opened, grill finished, review posted, archived, session ended. Reasoning and decisions stay in the topic folder. Lines are written at every stage move and when a session ends with an issue topic or uncommitted changes (without an issue, a no-topic marker replaces the key); the pipeline view reads the last days to show where you left off and how to resume that session.

## Sync

Work here is committed and merged automatically by a sync script:

- When: at every stage move (the same moments as the journal line) and at session end.
- What: every change outside the code repo directory, tracked and new, with private files kept out by the ignore file. A nested repository that is not a declared submodule stays out of the commit and the sync names it. The commit message is the journal line.
- Pull with rebase before the commit lands on top of the team's work. A conflict inside a command is resolved by the agent quietly: read both sides, merge, continue the rebase, and mention it in the journal line. A conflict at session end (no agent) aborts the rebase, keeps the local commit and writes a conflict marker; the next command resolves it first.
- A failed fetch (no network) is not a conflict: the script commits locally, reports `fetch failed` and leaves no marker.
- Push follows [WRITE-ACCESS](WRITE-ACCESS.md): the script pushes after the rebase; when the push fails, it reports why and ends with `push needed`.
- Git identity for the commits comes from the repo's local config, written by the onboarding command.

## Lessons learned

One folder for the whole project, outside the topic folders, so archiving an issue never moves it:

- Retro notes: an agent's own observations on what slowed or misled it in one piece of work, one file each, written by the retro note step ([COMMANDS](COMMANDS.md)). Notes are raw and append-only: no index line, never edited, never read one by one by a person.
- Reviews: one report per retro review, the notes since the previous report grouped into themes; after the team's discussion the report holds the decisions and links the meeting handoffs they produced ([Meeting notes](#meeting-notes)).
- Lessons collected by hand before retro notes existed stay in an archive subfolder; reviews skip it.

## Architecture notes

One folder for the whole project, next to the lessons-learned folder and built the same way, so archiving an issue never moves it:

- Architecture notes: the structural problems an agent saw next to the scope of one piece of work, one file each, written by the architecture note step ([COMMANDS](COMMANDS.md)). Raw and append-only like retro notes.
- Reviews: one report per architecture review, the candidates from the notes and the code since the previous report; after the team's discussion the report holds the decisions and links the refactor issues and meeting handoffs they produced.

Retro notes and architecture notes stay apart: a retro note is about the agent's working environment, an architecture note about the code repo's structure.
