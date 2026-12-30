# Workmode

One dashboard for an operator running several businesses. See which outcomes are off track, which decisions need you, and what the agents will do next.

**Status: design proposal v0.1.** This repository contains specifications and release gates. There is no runnable application yet. Examples are fictional.

## Start here

| Document | What it decides |
| --- | --- |
| [Product specification](docs/product.md) | Users, departments, dashboard interactions and scope |
| [Playbooks and Agent Farm](docs/automation.md) | Routing, goal pursuit, evaluation, handoffs and stopping |
| [Technical specification](docs/architecture.md) | State, integrations, commands, isolation and recovery |
| [Acceptance scenarios](docs/acceptance.md) | Observable behavior and release checks |
| [Milestones](MILESTONES.md) | Delivery order, dependencies and exit criteria |

## First useful workflow

A supplier emails an invoice. Workmode identifies the business, saves the attachment, creates one dated task for Finance and replies in the original thread under an explicit rule. If the sender or business is ambiguous, the operator sees a decision instead. Every step links back to the same case.

## Long-running work

Give a department a measurable goal. An agent chooses a playbook, acts within its permissions, checks external evidence and revises the plan. It can wait for a reply overnight and resume from a checkpoint. The dashboard distinguishes a completed procedure from an achieved goal.

## Design boundaries

- One operator, one small runner, one durable store. Existing services retain their source records.
- Markdown playbooks work with humans, Claude Code and other adapters. Skills are optional.
- Keep real accounts, credentials, business rules, messages, files and run state outside this public repository.
- The milestones describe intended behavior. No external accounts have been connected by this design.
