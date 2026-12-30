# Product specification

[Home](../README.md) · [Delivery plan](../MILESTONES.md)

## P1. Operator and outcomes

A single owner operates multiple businesses with shared departments. From one screen they must be able to answer “What needs me?”, “What changed?”, “What is stuck?” and “What happens next?”. The owner can reply, approve, delegate, pause and inspect the evidence without reopening each provider. Deep project planning stays in existing tools.

The first operational release requires automatic replies, file management and task management together. The full v1 adds adaptive goals and cross-business progress. Team tenancy, accounting, payments, contract execution, a replacement for issue trackers and a visual workflow builder are outside v1.

## P2. Organization

One organization owns businesses and departments. A business defines its accounts, file roots, vocabulary and objectives. A department defines responsibilities, roles, permitted playbooks and metrics. Assignments join them many-to-many. A shared Finance department can support Studio and Shop. Its Shop run cannot read Studio records.

- A role grants specific operations within an assignment. A human or agent can hold several roles. Every action identifies one acting role.
- A project groups related work and may reference external milestones. A goal describes a measurable outcome. Either can exist independently.
- A case groups the conversation, files, tasks, approvals and runs for one matter. It has exactly one business after triage, one accountable department and one next action while open. A handoff changes responsibility and preserves history.
- Unclassified inbound items live in a restricted owner inbox. Only the operator can resolve conflicting business matches. Changing scope after an external action requires a linked correction with an audit entry.

Seed only Operations, Sales and Finance for the pilot. Add departments through configuration. Archiving a department requires reassignment of open work.

## P3. Dashboard contract

The global scope selector filters every list, count, search result and detail panel by business, department and time window. Default to all authorized scopes. Always show the acting account on write actions. A detail drawer keeps the originating filter and links to the provider record.

| Surface | Required information | Operator actions |
| --- | --- | --- |
| Today | Decisions, overdue work, stalled goals, failed runs, next wake, activity since last visit | Open case, prioritize, retry safe steps, stop automation |
| Business / department | Goal actual vs target, projects, open tasks, owner, last meaningful change and blocker | Filter, reassign, drill down to evidence |
| Inbox | Thread, recipients, sending identity, business, proposed reply, rule and original message | Reply, edit, approve, defer, ignore, convert to task |
| Files | Name, type, source, version, storage location, related case and access status | Upload, find, open, link, rename or move within approved roots |
| Tasks / projects | Owner, due time, status, source, dependencies and external permalink | Create, assign, update, complete, reopen, follow up |
| Decisions | Exact proposed change, reason, risk, evidence and expiry | Approve once, reject with reason, edit and re-evaluate |
| Playbooks / runs | Version, current step, attempts, outputs, cost and errors | Preview, dry-run, start, pause, resume, cancel |
| Goals / Agent Farm | Target, trend, strategy, failed approaches, budget left, next action and next check | Create, revise, pause, resume, close with evidence |
| Settings / history | Accounts, bindings, policies, sync health, effects and actors | Test connection, disable rule, revoke account, inspect audit trail |

Each surface distinguishes empty, loading, unavailable and stale data. Preserve the last good snapshot with its timestamp. Never translate missing data into zero progress. A stale approval or failed write explains the next safe action. Destructive or external actions show their scope and outcome. Keyboard navigation and text labels must work without relying on color. Use operator timezone for display and due dates.

## P4. Daily operations

1. Connect a test mailbox and Drive root. Verify identity and choose the allowed business and departments. Repeat for a second account. Preview routing before enabling writes.
2. New messages become cases or join a scoped thread. Default to draft. An enabled rule may send a fixed receipt automatically. The operator can answer other threads from the same screen. A reply awaiting a customer sets a follow-up date. Incoming replies wake the case and cancel obsolete reminders.
3. Save selected attachments and upload local documents. Index metadata by business, project, case and type. Keep prior versions discoverable. Search by name, sender or label. Opening a file rechecks access. Never silently delete originals.
4. Create a task manually or from a message, file or playbook. Require an owner and next action. Dated tasks appear when due. Waiting tasks require a wake condition. Completing a task records who did it and when.
5. Show external project state and recent changes from GitHub Issues first. Link to the original for complex edits. Keep local follow-ups separate from external completion. Jira and Slack are candidate later adapters.
6. The daily view ranks unresolved decisions, failures, overdue items and stalled objectives ahead of routine successes. Count open cases once even when several tasks belong to the same case.

## P5. Pilot measures

Track time from ingestion to receipt, count of cases requiring manual intervention, duplicate or misrouted effects, overdue tasks, goals with verified progress and cost per verified outcome. Show sample size and observation period. Use only eligible messages as the denominator for automatic reply coverage. Any wrong-account or duplicate outbound send suspends that rule pending review.
