# Background processes

Recurring automated activities outside the pipeline, running around the clock on the machine of the person who owns them. The project's tools, owners and state: `a-sdlc-binding/BACKGROUND-PROCESSES.md`.

## Principle

- Pull requests are checked atomically; the whole system needs its own recurring checks: dependencies, security, production health. Architecture drift is the team's architecture review, a recurring activity ([CADENCE](CADENCE.md)).
- Each process has one owner. It runs on the owner's machine and the owner learns what it did.
- A process carried by the agent loop is the exception: every running loop may act on it, the first claim wins.
- A process reports into the places people already read: issues in the tracker, the knowledge repo, the daily.

## Catalog

| Process | Cadence |
|---|---|
| Dependency versions: monitor and bump | continuous |
| Security scan of the whole system (pentest, blackbox) | periodic |
| Maintenance: liveness of production or named servers | daily |
| Asynchronous PR review | hourly |
| Auto-daily: last 24 h, blockers, epic state | daily |
| Meeting handoffs to issues: the meeting handoff step ([COMMANDS](COMMANDS.md)) | every agent loop poll |
| Meeting notes to topic folders: the meeting note to topics step ([COMMANDS](COMMANDS.md)) | every agent loop poll |

## Open

- How the owner is informed: a separate observing session, sessions talking to each other, or a chat message to the person directly.
- Model access for unattended runs: subscription or API.
- Which PR classes merge without a person (documentation, dependency bumps).
