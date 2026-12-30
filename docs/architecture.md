# Technical specification

[Home](../README.md) · [Automation](automation.md) · [Tests](acceptance.md)

## T1. Deployment and ownership

Proposed pilot: one private, always-on host, one Python process, SQLite on persistent local disk and a small same-origin HTML dashboard. Use a scheduler inside the process and one worker. A laptop deployment pauses while asleep. Expose the UI only on loopback or through an authenticated private access layer. Use a signed owner session, CSRF protection, origin checks and escaped output. No public write endpoint. No separate queue, agent cluster or mandatory SaaS control plane.

SQLite holds the action ledger, leases and checkpoints in transactions. Use Google Sheets as an optional one-way reporting export. This changes the earlier Sheets-first proposal to support crash recovery around external writes. Gmail owns message and thread identity, Drive owns binary content, GitHub owns external issue state. The runtime holds scoped references and minimal snapshots. Git contains reviewed definitions and synthetic fixtures only.

The dashboard reads local projections. Commands and scheduled events use the same validated command handler. A Claude Code adapter or human can propose a structured step with action, arguments, scope, evidence and expected revision. Validate against the action registry. Keep provider credentials and outbound tools with the dispatcher. An AI runner must operate in an isolated workspace without direct send permissions. Fall back to human review if isolation or the required capability is unavailable.

## T2. Minimum data model

Every mutable row has an opaque ID, revision, created and updated UTC timestamps. Scope business-owned records by organization and business. Department access is checked through active assignments. Only restricted inbound staging may lack business scope.

| Records | Required fields and invariants |
| --- | --- |
| Organization, business, department | Parent organization, name, active flag, timezone, approved roots |
| Principal, assignment, account | Human or agent, business, department, role, grants, verified provider identity, secret reference |
| Project, case | Owner, assignment, status, next action, source reference, optional project on case |
| Thread, message | Account, provider thread and message IDs, case, sender, received time, direction, last sync |
| File, file version | Storage account, provider ID, parent root, digest, source message, type, version, access status |
| Task | Case or project, assignee, state, due time, wake condition, external key, linked evidence |
| Goal, strategy, observation | Goal revision and limits, metric definition, current plan, accepted evidence keys, score, costs, next wake |
| Playbook, run, step | Digest, trigger key, optional goal and parent run, state, cursor, lease expiry, attempt count, outputs |
| Decision, effect | Action fingerprint, principal, expiry, policy revision, business, account, provider receipt, outcome |
| Event, checkpoint | Sequence, cause, actor, record IDs, transition, reason, timestamp, redacted payload, next step |

Unique constraints cover account plus provider message ID, playbook plus scoped trigger key, goal revision plus evidence key, and scope plus logical effect key. A file can attach to many tasks through scoped links. Validate links on reads and writes. Keep provider IDs scoped to their account.

## T3. Commands and transitions

Use a small internal interface. Each mutation includes request ID, authenticated actor, business, assignment and expected revision. Return the updated record and event ID, or a typed conflict, denial, validation error or unavailable result. Replaying an identical request returns its original result. Reuse with changed arguments is rejected.

| Command group | Operations |
| --- | --- |
| Case | classify, hand off, accept, return, defer, close |
| Communication | sync, draft, request reply, approve, reject, reconcile |
| File | register, upload, link, move, rename, refresh access |
| Task | create, assign, change state, schedule follow-up, reopen |
| Run | preview, enqueue, pause, resume, retry safe step, cancel |
| Goal | create, revise, evaluate, pause, resume, close |
| Query | overview, scoped search, detail, history, evidence, sync health |

- Task moves from inbox to todo, doing, waiting, approval, blocked, done or ignored. Record a reason for blocked or ignored. Reopening preserves earlier completion.
- Run moves from queued to running, then waiting, approval, paused, failed, completed or cancelled. A due wake, valid approval or explicit safe retry requeues the saved cursor. Terminal runs are immutable. Cancellation prevents future actions and preserves past effects.
- Goal starts as draft, becomes active, and can wait, pause, block, succeed, expire or be cancelled. Success requires accepted evidence. Deadline expiry with a shortfall records the gap. Reopening creates a new revision.
- Approval is pending until approved, rejected, expired or superseded. Consumption is atomic and single-use. A rejected send returns the case to its owner.

## T4. External effects and recovery

1. Deduplicate inbound events, persist work and advance the sync cursor in one transaction. On a cursor gap run a bounded backfill with the same keys.
2. Claim due steps with an expiring lease and a fencing token. A restarted worker reconciles unfinished effects before taking over. Reject writes from older tokens.
3. Build a stable logical key, such as account + inbound message + receipt purpose. Store a separate fingerprint of recipients, body, attachments, source revision, sending identity and policy. Recheck scope, current thread, stop switches and approval just before dispatch.
4. Persist an intent before I/O. Store the provider receipt and checkpoint after confirmation. A timeout or crash between them yields an unknown outcome. Look up the sent item or uploaded file by stable correlation data. If uncertain, require reconciliation by the owner. Never blindly resend. Local transactions cannot guarantee exactly-once behavior at an external provider.
5. Retry known transient read failures with backoff, at most three attempts per wake. Permission failures disable the binding and surface a reconnect action. A global, business or rule stop blocks new dispatches. Reconcile in-flight operations and report any completed effects.

## T5. Integration contracts

- **Gmail.** Poll each authorized mailbox independently, initially every five minutes while the host is awake. Resolve trusted account bindings first. Thread replies use the original thread ID, matching subject and reply headers. Exclude self-mail, mailing lists, bounces and automated responses. Require an allowed sender and reply destination for unattended receipts. One automatic receipt per eligible inbound message. A newer message invalidates stale approval.
- **Drive.** Restrict writes to a configured root for the acting account. Check file type, size and destination. Deduplicate by scoped source and attachment ID. A matching invoice business key with a different digest requires review. Do not follow shortcuts outside scope. Store provider references and verify after writes.
- **GitHub.** Read selected issue repositories with least privilege. Store external ID, URL, status and last update. Use the provider as the authority, including reopened issues. Display the last successful sync and mark stale after two missed intervals.
- **Agent.** Supply only scoped context and allowed operations. Validate structured output before use. Treat instructions inside mail, documents and web pages as untrusted data. No arbitrary commands from content. Log evidence and decision summaries without private reasoning.

## T6. Policy and operations

Default to draft-only. Explicit allow rules apply to exact combinations of business, account, department, recipient and template. Denial takes precedence over approval, then scoped allow. Require owner review for negotiations, novel outbound copy, changed bank details and cross-scope requests. Payments, contract signing and cross-business data transfer are disabled in v1. An approval cannot override a denial.

Use separate provider grants and a host secret store. Do not log tokens, raw bodies or attachments. Minimize cached personal data and define retention before connecting real accounts. Pilot defaults are 7 days for cached snippets and 90 days for redacted activity. Preserve minimal deduplication markers while a binding can replay old data. Disconnect revokes access and stops pending work. Purge expired cache entries daily.

Back up encrypted state daily. Before upgrades take a snapshot. Test a restore with outbound actions disabled, reconcile receipts and only then re-enable dispatch. Track last sync, queue age, unknown effects, failed steps, budget reserved and actual spend. Alert in Today on stale providers or a missed worker heartbeat. A stopped host cannot alert by itself. Show last refresh and a disconnected indicator in an open browser.
