# Workmode milestones

[Product](docs/product.md) · [Automation](docs/automation.md) · [Architecture](docs/architecture.md) · [Acceptance matrix](docs/acceptance.md)

This is the proposed delivery sequence. Each milestone depends on the preceding gate. Dates follow the first integration spike. The owner accepts each gate against recorded evidence.

| Gate | Deliverable | Exit criteria | Status |
| --- | --- | --- | --- |
| M0 | Specification baseline | Product, technical design, automation and acceptance cases available for review | Drafted |
| M1 | Private workspace and organization | Two synthetic businesses share a department without leaking data. AT01–02 | Planned |
| M2 | Durable playbook runner | A dry-run survives a restart and a departmental handoff. AT03–04 | Planned |
| M3 | Operator dashboard | Inbox, files, tasks and approvals work on test accounts. AT05, AT09–11 | Planned |
| M4 | **Operational MVP** | Verified automatic in-thread receipt, recovery and stop controls. AT01–11, AT16–18 | Planned |
| M5 | Goal-driven Agent Farm | One bounded agent changes strategy and proves an outcome over multiple sessions. AT12–14 plus M4 regression | Planned |
| M6 | **v1 across businesses** | External project rollup, operational review and full AT01–18 pass | Planned |

## M0 — Decisions to validate

- One operator, Japanese-first interface, configurable timezone with Asia/Tokyo as the proposed default. English repository documentation.
- One private host and SQLite. Google Sheets is an optional reporting destination.
- Pilot Gmail and Drive first, GitHub Issues for project rollups. No paid or unattended model execution by default.
- Propose a five-minute inbox poll, explicit approval for new outbound copy and a narrow automatic receipt rule. No live rule is enabled by this document.

## M1 — Establish the boundary

- [ ] Validate fake organization, business, department, assignment and account definitions.
- [ ] Build scoped storage, migrations, event history and a read-only Today shell.
- [ ] Spike test mailbox identity, threaded reply support, Drive root access and restricted agent execution. Record capabilities and gaps before committing to an adapter.
- [ ] Demo a shared Finance team, conflicting routing and denied access.

## M2 — Make one procedure reliable

- [ ] Parse Markdown metadata, validate actions, resolve versions and preview an execution plan.
- [ ] Implement durable steps, leases, effect journal, approval snapshots and handoff return paths.
- [ ] Run the invoice example entirely against fakes. Kill and resume at every write boundary.

## M3 — Make the dashboard useful

- [ ] Connect two test inboxes and scoped file roots. Implement thread detail, drafts and owner-approved replies.
- [ ] Add file operations, task transitions, reminders, search and evidence links.
- [ ] Verify one invoice from ingestion through owner decision on a single screen. Keep unattended sending disabled.

## M4 — Enable bounded automation

- [ ] Add scheduled ingestion, exact-match automatic receipts and per-rule, business and global stops.
- [ ] Exercise replay, missing receipts, authorization changes, backup restoration and redacted logs.
- [ ] Run 20 eligible and 20 excluded synthetic messages in isolation. Require all eligible replies exactly once and zero excluded, duplicate or misrouted sends. Confirm a real test-thread round trip.
- [ ] Roll back by disabling dispatch, reconciling outstanding intents and returning to draft-only mode.

## M5 — Delegate a measurable outcome

- [ ] Implement goal revisions, evidence ledger, cost reservations, deadlines and wake conditions.
- [ ] Build the strategy timeline, stalled-goal alerts and operator controls. Start with one runner.
- [ ] Demonstrate the supplier goal after restart and a second unsuccessful run that escalates within limits.

## M6 — Operate across businesses

- [ ] Add read-only GitHub issue synchronization, project summaries and scoped portfolio filters.
- [ ] Exercise all scenarios and a seven-day pilot. Review failures, cost per outcome and operator intervention with the owner.
- [ ] Document install, recovery, credential rotation, disconnect and rollback. Require zero unresolved wrong-scope actions or unknown sends before release.

## Deferred until measured demand

Parallel workers, outbound sales campaigns, Slack and Jira adapters, additional human accounts, automatic playbook promotion and infrastructure beyond one host. Revisit storage if lock contention or multi-host operation becomes a measured requirement.
