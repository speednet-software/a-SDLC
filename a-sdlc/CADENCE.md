# Cadence

Recurring activities the process asks a team to hold, and how the morning command keeps them from lapsing. The team's own cadences, owners and traces: `a-sdlc-binding/CADENCE.md`.

## Principle

- Every team sets its own cadence and owner for each recurring activity. The process names the activity and what it leaves; how often it runs and who runs it is the team's decision, written in the binding.
- Every activity leaves a dated trace in the knowledge repo or in a tool the binding names, so its last run is read from the source, never from memory.
- An activity whose last trace is older than its cadence, or that has none, is overdue. The morning command tells its owner ([COMMANDS](COMMANDS.md), Morning).
- A team adds its own activities (a planning meeting, a team retro) to the binding with the same four fields; the process does not need to know them.

## Catalog

| Activity | Leaves |
|---|---|
| Retro review: the retro review command ([COMMANDS](COMMANDS.md)) | a review report |
| Architecture review: the architecture review command ([COMMANDS](COMMANDS.md)) | a review report |
| Binding review: the binding review command ([COMMANDS](COMMANDS.md)) | a review report naming the process commit it covered |

Background processes keep their cadence in their own catalog ([BACKGROUND-PROCESSES](BACKGROUND-PROCESSES.md)).

## Binding check

The process and its binding drift apart when the process changes: a project that takes a newer `a-sdlc/` from upstream gets pages, commands, steps and catalog rows its binding does not answer yet. The check runs every morning, without a model, and reads only:

- every page of `a-sdlc/` has its binding file, and the file links back to its page ([BINDING](BINDING.md));
- every command and step of [COMMANDS](COMMANDS.md) has a row in the commands binding;
- every row of the catalogs in [BACKGROUND-PROCESSES](BACKGROUND-PROCESSES.md) and on this page has a row in its binding.

The check sees structure only. Whether the binding still answers what the pages say, and whether it carries anything they do not ask for, is the binding review's work, at its cadence.

The binding names one binding owner. The morning command shows the check's findings to everyone with the owner's name; the owner fixes them, anyone else reports them to the owner. An element the binding lists as skipped or not realised ([BINDING](BINDING.md)) is not a finding; the check counts the skipped ones, and the binding review offers them again.
