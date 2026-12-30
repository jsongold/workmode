# Playbooks and Agent Farm

[Product](product.md) · [Runtime](architecture.md) · [Acceptance](acceptance.md)

## A1. Two ways to start work

A known event selects a procedure. An open-ended goal selects a strategy and may invoke several procedures over time. Both paths create durable runs. One runner can perform the planning, execution and evaluation roles sequentially.

```mermaid
flowchart TD
  G[Goal and constraints] --> P[Choose next action]
  P --> R[Select playbook and pin version]
  I[Inbound event or manual request] --> R
  R --> C{Policy decision}
  C -->|Allow| X[Execute bounded step]
  C -->|Review| W[Wait for decision]
  W -->|Approved| C
  C -->|Deny| B[Record blocker]
  X --> E[Check evidence and checkpoint]
  E -->|Goal still open| P
  E -->|External dependency| S[Save wake condition]
  S -->|Event or time| P
  E -->|Verified| D[Record outcome]
```

## A2. Playbook format

A playbook is a versioned Markdown file with YAML metadata. The header defines machine-checkable limits. The prose explains judgment and procedure. A human can follow the same checklist. The runtime validates known action names and required fields before enabling a version. Prose cannot grant access.

Example specification for an invoice receipt, with a synthetic binding.

```markdown
---
id: invoice-receipt
version: "1.0"
department: finance
triggers: [mail.received, manual]
inputs: [account_id, message_id, case_id]
actions: [mail.read, drive.save, task.upsert, mail.reply]
outputs: [file_ref, task_id, response_status]
max_attempts_per_step: 2
---

# Objective
Record a supplier invoice and acknowledge receipt without committing to payment.

# Procedure
1. Match the verified account, sender and business. Escalate conflicting matches.
2. Validate the attachment. Extract vendor, invoice number, amount and due date.
3. Check existing records. Flag changed bank details or inconsistent totals for review.
4. Save the file in the scoped invoice folder. Verify its provider ID.
5. Upsert a Finance task with the due date and file link.
6. Request a reply using the receipt template. Wait if policy requires approval.

# Done
The file is accessible, one linked task exists and a sent receipt or an explicit
operator waiver is recorded. Pending approval keeps the run open.
```

Resolve the business from trusted account bindings before matching department and intent. Select the most specific eligible playbook in order of business plus department, business, department, organization. Ties, missing inputs or unknown procedures create a triage item. A matching rule never broadens permissions. Pin resolved content digest and configuration version on start. Resume the same instructions under current permissions. A revoked version pauses affected runs.

A handoff contains parent run, business, receiving assignment, purpose, allowed input references, expected evidence, due time and return step. Receiver acceptance transfers active responsibility. A rejection returns the reason to the sender. Do not copy unrelated thread history. Prevent circular handoffs by rejecting an active ancestor and bounding depth. A timeout alerts the accountable owner.

## A3. Goal contract

Example of a finite research goal. Values are proposed pilot settings.

```yaml
id: example-01
business: shop
department: sales
owner: operator
objective: Find three distinct eligible suppliers
metric: verified_suppliers
baseline: 0
target: 3
deadline: "2027-02-01T17:00:00+09:00"
evidence: [provider_id, current_source_url, eligibility_note, checked_at]
allowed_actions: [research.read, task.upsert, record.propose]
forbidden_actions: [mail.reply, purchase, contract.sign]
limits:
  max_cycles: 8
  max_minutes_per_cycle: 10
  max_total_cost_usd: 5
  replan_after_flat_cycles: 2
  escalate_after_flat_cycles: 4
```

Only the owner can change the goal, evidence standard, deadline, authority or budget. Revisions preserve prior results and re-evaluate old evidence. For an ongoing responsibility, create a new dated measurement window with its own limits and review the previous result.

## A4. One bounded cycle

1. Restore current revision, last checkpoint, available tools, pending decisions and prior attempts. Reconcile external changes before planning.
2. Compute the gap using accepted records. Stop if already achieved. Check cancellation, deadline, remaining budget and whether another cycle can fit.
3. Choose one next action, write the expected improvement and define its verification before acting. Reuse an eligible playbook. If none fits, propose a restricted exploratory step or a new draft for review.
4. Reserve the cost ceiling, validate the proposed operation and execute through the runtime. Waiting for a customer releases the worker. Store a wake event and a fallback review time.
5. Check actual outputs using deterministic checks first. Re-fetch source records and deduplicate. Use a separate review pass for qualitative judgments. Escalate disputed evidence. A model's completion claim alone never advances a metric.
6. Append observation, actual cost, accepted evidence, reason for the next decision and wake condition. Save the checkpoint before yielding. Replan when progress stalls and record how the approach changed. At the escalation threshold, stop and request a decision.

When a hard limit is reached, pause before further work. If cost cannot be bounded, use a metered adapter with an enforceable cap or block paid execution. A failed attempt consumes its actual budget. No waiting state may spin continuously.

**Example trace.** Cycle 1 finds three records, but two refer to the same supplier. The dashboard shows 2/3. Cycles 2 and 3 find only duplicates. The planner changes source and records why. A restart restores the revised strategy. Cycle 4 validates another supplier and closes at 3/3 with three distinct references. No outreach occurs.

## A5. Learning and reuse

Store observations and reusable lessons separately. A lesson includes scope, evidence, author and review date. Suggest playbook changes as a diff with regression fixtures. The owner promotes a tested version. Agents cannot publish their own expanded permissions. Keep feedback from private runs out of the public repository.

## Design references

- [Cursor pstack](https://github.com/cursor/plugins/tree/main/pstack) informs routing and checklist expansion. Workmode defines its own procedures. Verify licensing and pin a revision before importing upstream material.
- [Anthropic Labs on long-running harnesses](https://www.anthropic.com/research/harness-design-long-running-apps) informs advance agreement on outcomes and independent evaluation.
- [Project Vend, phase two](https://www.anthropic.com/research/project-vend-2) motivates business guardrails alongside performance metrics.
- [Claude Code goals](https://code.claude.com/docs/en/goal) are an optional execution aid. The durable objective belongs to Workmode.
