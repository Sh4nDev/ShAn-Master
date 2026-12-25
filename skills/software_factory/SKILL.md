---
name: software-factory
description: "A shared vocabulary for designing a software factory — the tasks it performs and the services it connects to."
disable-model-invocation: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A **software factory** is an arrangement of agents, running on remote infrastructure the user picks, that converts tickets, pull requests, and schedules into merged code. This skill supplies the words for designing such a system. Stick to these terms in discussion and on the whiteboard; when the user reaches for a word listed under _Avoid_, offer the canonical one instead.

## Tasks and runs

**Task**:
A category of work the factory does, defined a single time and executed repeatedly — reviewing, exploring, implementing, ratcheting. Its subject may be a ticket, a PR, or the whole codebase.
_Avoid_: job, workflow, action as names for the task itself. A CI vendor's workflow file and its jobs are merely where a task gets wired up.

**Trigger**:
Whatever sets a run in motion: a change in the ticket tracker or git host, a clock inside the orchestrator, or another run.

**Run**:
A single execution of a task on one runner, from trigger to finish, treated as a black box. Further runs get triggered directly, through orchestrator logic, or because the run changed the tracker or git host. A run never sits waiting on a person — it ends, and the person's later edit to the tracker or git host starts a fresh run.
_Avoid_: session

**Runner**:
The throwaway machine a run executes on. Nothing stored on it outlives the run, even if the machine itself is long-lived; the only memory a run has of earlier runs is what the ticket tracker, git host, and orchestrator hold.
_Avoid_: server, host, box, compute, sandbox

## Services

**Ticket tracker**:
Where tickets live, and the factory's interface to humans: people schedule work by filing tickets, converse with agents in comments, and their edits trigger runs.
_Avoid_: issue tracker, ticket manager, project board

**Ticket source**:
Anything outside the factory that creates tickets in the tracker — a feedback button, a monitor, an error tracker, an inbox.
_Avoid_: data source, trigger source, intake

**Git host**:
Where branches, PRs, and reviews live.
_Avoid_: code host, forge, repo

**Orchestrator**:
The piece that receives triggers, launches runs on runners, and keeps track of which runs are queued, in flight, or done.
_Avoid_: dispatcher, scheduler, control plane

**Observability platform**:
Where runners send logs, traces, and status so a human can inspect what happened inside a run. This slot is optional — the product filling the runner or orchestrator slot often shows enough by itself. A run never acts on it until something writes the relevant fact into the tracker or git host.
_Avoid_: observability, logs, monitoring, dashboard

## Designing one

A design has two halves: the **services**, each a slot to fill with a product, and the **tasks**, whose runs move work through those services.

Begin from the user's actual problem rather than from the factory: tickets nobody triages, PRs waiting on automated review, a stricter check to migrate toward, bug reports nobody reads. When the user names a problem, or does not know what to build, consult [EXAMPLE-TASKS.md](EXAMPLE-TASKS.md) for tasks that address common ones.

### Start slow

Every trigger is an accelerator, and accelerators without brakes produce slop at speed. Three brakes exist:

- **Automated checks**: deterministic gates — types, lint, tests — that every run must pass.
- **Automated review**: a separate run that reads the diff cold, judged against the codebase's standards and the ticket when there is one.
- **Human review**: a person reads the PR before it merges; whatever they catch becomes new automated checks and sharper automated review.

Introduce one automated trigger at a time, throttled at first (one bug report in ten, a clock once a day), with human review on every PR. Loosen the throttle only as the brakes prove trustworthy, and cap every loop of runs at a few attempts before a human steps in.

### Fill every slot

Each service is a slot; a single product may fill several, and one server may host several services. Three designs side by side:

| Service                | All on GitHub                   | Linear tickets                 | Own tracker              |
| ---------------------- | ------------------------------- | ------------------------------ | ------------------------ |
| Ticket tracker         | GitHub Issues                   | Linear                         | own app                  |
| Ticket source          | feedback button                 | feedback button, monitor       | feedback button, monitor |
| Git host               | GitHub                          | GitHub                         | GitHub                   |
| Orchestrator           | GitHub Actions                  | own server + database          | own app                  |
| Runner                 | Actions runner                  | Actions, E2B, Daytona or a VPS | own app, or sandboxes    |
| Observability platform | none: Actions run pages suffice | an LLM tracing platform        | own app                  |

When the user is picking a product for a slot, read that slot's survey to get oriented, then research the current options yourself. Each survey groups choices by type and lists the questions that decide the slot:

- [TICKET-TRACKERS.md](TICKET-TRACKERS.md)
- [GIT-HOSTS.md](GIT-HOSTS.md)
- [RUNNERS.md](RUNNERS.md)
- [OBSERVABILITY-PLATFORMS.md](OBSERVABILITY-PLATFORMS.md)

Buy the services, build the tasks: the tasks embody the user's design, while the services are generic. Prefer an off-the-shelf ticket tracker — it is battle-tested, people already know it, and letting outside users in is easy.

### Interrogate every task

For each task, answer:

1. What triggers it?
2. What does it do, and which services does it read from and write to?
3. What does it trigger next?
4. Where does a human come back in?
5. What prevents two runs from doing the same work?

For each ticket source, answer: what prevents it filing the same ticket twice?

The design is complete when every slot names a product (or, for observability, a deliberate "none") and every task and ticket source has an answer to every question.
