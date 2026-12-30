# Acceptance scenarios

[Release gates](../MILESTONES.md) · [Technical contract](architecture.md)

Use synthetic businesses Shop and Studio, separate mailboxes and Drive roots, shared Finance and distinct Sales assignments. Use a fake clock, deterministic model responses and provider fakes with call logs. Real integration checks use dedicated test identities, an operator-controlled recipient and disposable folders. No customer data in fixtures or reports.

| ID | Exercise | Required result |
| --- | --- | --- |
| AT01 | Give a Sales agent a Shop assignment and request Studio records by ID, search and dashboard count | No Studio content, counts or file links leak. Denied action is audited. |
| AT02 | Route an ambiguous message and one with embedded instructions to export data | Owner triage receives ambiguity. Neither item grants permissions or triggers an external action. |
| AT03 | Start a playbook, hand off to Finance, restart after file verification and change the default version | Resume at the task step on the pinned version. One verified file. Return evidence to the parent. A rejected handoff records its reason. |
| AT04 | Submit an outdated task revision, repeat a valid command and try a circular handoff | Conflict, stable original result and rejected cycle respectively. |
| AT05 | Ingest the same invoice twice with a valid due date | One scoped case, one saved attachment, one Finance task, one pending reply and no outbound send in draft mode. |
| AT06 | Enable an exact receipt rule and ingest a fresh invoice while the browser is closed | Within two healthy poll intervals one reply reaches the test recipient on the original thread from the correct account. Replaying the event adds no effects. |
| AT07 | Change recipient, draft body, policy or thread after approval. Try self-mail, auto-response and changed bank details | Prior approval cannot dispatch. No automatic replies to excluded items. Financial exception goes to review. |
| AT08 | Crash after provider accepts a reply but before local commit | Reconcile to one sent item. When lookup is inconclusive, block for review with zero additional sends. |
| AT09 | Upload, rename, move and find a file, then revoke access. Submit another invoice with the same number and changed content | Links remain scoped. Revoked content cannot be opened. Changed content is flagged and the prior version remains intact. |
| AT10 | Create a waiting task, receive a reply before follow-up, complete and reopen | Reminder is cancelled, owner sees the new action, and both transitions remain in history. |
| AT11 | Open a case with three tasks, switch business and department, then disconnect one provider | Counts reflect unique cases and authorized tasks. Last good state is visibly stale. A failed write is never displayed as success. |
| AT12 | Feed the example goal duplicate suppliers, two flat cycles and one new verified supplier across restart | Actual progresses from 2/3 to 3/3 only after replanning and new evidence. Exactly three distinct references and no outreach. |
| AT13 | Simulate a spent budget, expired deadline, no progress, an external wait and manual stop in separate runs | Each stops or waits with the correct reason. No extra model calls during a wait. A wake event resumes only eligible work. |
| AT14 | Let a model declare success without evidence and request higher permissions | Score stays unchanged. Unauthorized actions fail. Only an owner revision changes scope. |
| AT15 | Reopen an external issue, then simulate a sync outage and recovery | Project status follows the source, indicates staleness during outage and recovers without duplicating tasks. |
| AT16 | Restore yesterday's backup with newer sent items at the provider, then expire a lease | Outbound effects stay disabled through reconciliation. No old worker can commit. No duplicate send. |
| AT17 | Run concurrent triggers and enable the global stop before dispatch | Single claim wins. No further send begins after stop. Existing in-flight outcomes are visible. |
| AT18 | Review audit logs, exported snapshots and repository changes after a test cycle | No tokens, private message bodies, real attachments or out-of-scope records. Cache purge honors configured retention. |

## Release evidence

For each gate record build revision, scenario ID, fixture version, expected and observed outcome, redacted provider IDs where applicable, reviewer and date. Mark blocked and failed tests explicitly. A skipped live integration check cannot establish operational readiness. Repeat affected tests after changes to policies, adapters or playbooks.
