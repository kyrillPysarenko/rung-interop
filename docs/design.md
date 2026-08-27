# Design proposal

**Status:** Request for feedback

**Date:** 27 August 2026

## Problem

Agent systems already have eval tools, human approval steps, progressive-governance models and authorization infrastructure. These components stop at different boundaries:

- evals produce scores and outcomes;
- human-in-the-loop systems approve individual actions;
- PAA models oversight positions and governed transitions;
- AuthZEN standardises the request and response between policy enforcement and decision points;
- COAZ-MCP applies AuthZEN to MCP operations.

Teams still need private glue to answer a cross-system question:

> When does trustworthy evidence justify proposing less human oversight for one task, who approves that transition, and how is the result enforced at a real action boundary?

## Principles

1. Reuse public specifications before inventing formats.
2. Never grant more authority automatically.
3. Allow automatic demotion and fail-closed behaviour.
4. Bind state to a task/capability and scope, not a global agent score.
5. Keep PAA and the selected policy decision point authoritative for their own state.
6. Make adapters replaceable and the conformance corpus implementation-neutral.
7. Exclude prompts, content bodies and secrets from evidence by default.

## Proposed architecture

```text
┌───────────────────────────────────────────────────────┐
│ Existing sources: n8n HITL, evals, OTel, incidents   │
└──────────────────────────┬────────────────────────────┘
                           │ evidence adapters
                           ▼
┌───────────────────────────────────────────────────────┐
│ Rung eligibility evaluator                            │
│ deterministic threshold/window/version rules          │
└──────────────────────────┬────────────────────────────┘
                           │ proposes; never promotes
                           ▼
┌───────────────────────────────────────────────────────┐
│ PAA governance runtime                                │
│ human approve/reject, current position, transition log│
└──────────────────────────┬────────────────────────────┘
                           │ PAA-to-AuthZEN bridge
                           ▼
┌───────────────────────────────────────────────────────┐
│ Existing AuthZEN-compatible PDP                       │
└──────────────────────────┬────────────────────────────┘
                           │ decision
                           ▼
┌───────────────────────────────────────────────────────┐
│ PEP: COAZ-MCP and n8n reference integration           │
└───────────────────────────────────────────────────────┘
```

## Evidence and eligibility

Evidence is a structured fact produced by an existing system, for example:

- an eval suite passed;
- a human approved an action unchanged;
- a human edited or rejected an action;
- execution failed;
- an incident was recorded.

Every normalised item should retain source identity, source event ID, task/capability, scope, timestamps and relevant version bindings. Duplicate source events must not increase counts. Agent self-attestation must not silently become human or business evidence.

The eligibility evaluator applies deterministic rules such as:

```yaml
task: outbound-email
from_position: human-review
to_position: sampled-review
window: 30d
bindings:
  workflow_version: sha256:...
conditions:
  approved_actions: { min: 50 }
  unchanged_approval_rate: { min: 0.90 }
  critical_incidents: { max: 0 }
  required_eval: { suite: outbound-safety@3, result: pass }
```

The output is an explainable eligibility report. It does not change PAA state and is not an authorization decision or token.

## Human-governed transition

An eligible report may support a PAA motion. The planned adapter will:

- read the declared task and current position;
- propose a motion containing an evidence-report digest;
- record or observe human approval/rejection through PAA;
- read the effective state and version;
- support or observe emergency demotion.

The integration must not imply that PAA evaluates promotion rules or carries every worker-identity semantic. Those responsibilities remain explicit.

## AuthZEN bridge

The bridge will make current, verified PAA state available to an AuthZEN-compatible policy decision point. A proposed namespaced context could contain:

```json
{
  "rung_interop": {
    "governance_provider": "paa",
    "task_id": "outbound-email",
    "position": "sampled-review",
    "scope": { "recipient_class": "vetted-lead" },
    "state_version": "...",
    "effective_at": "...",
    "fresh_until": "...",
    "eligibility_report_digest": "sha256:..."
  }
}
```

These are proposed Rung profile fields, not existing AuthZEN standard fields. The correct mapping is an open design question for upstream review.

Each deployment maps its task-specific PAA positions to policy behaviour. Unknown, stale or unavailable governance state must require human approval or deny the action; it must never increase authority.

## Reference enforcement

Two paths should demonstrate portability:

1. COAZ-MCP at MCP tool operations;
2. an n8n workflow/sub-workflow that builds the same AuthZEN request and handles allow, human approval and deny outcomes.

The project should prefer built-in n8n primitives over a large custom node. Reference configuration will target open AuthZEN-compatible policy decision points without prescribing their policy language.

## Conformance lifecycle

The public corpus should cover complete stories:

1. a new task begins in human review;
2. mixed approvals, edits, rejections and eval results arrive;
3. the evaluator remains ineligible until every condition is met;
4. eligibility creates a motion but no authority;
5. rejection leaves state unchanged;
6. human approval changes PAA state;
7. the policy decision point returns the expected result;
8. MCP and n8n enforce that result;
9. an incident reduces authority immediately;
10. missing or stale state fails closed;
11. duplicates, replay, self-attestation and scope widening cannot promote;
12. configured version changes invalidate prior evidence.

## Security questions

The threat model must cover evidence spoofing, replay, confused-deputy requests, scope widening, stale state, split-brain between governance and policy state, version rollback, clock errors and incident races.

Human approval is a governance event, not proof that an underlying action is safe. Deployers remain responsible for identity, credentials, policy design, data protection and retention.

## Related work

- [Progressive Autonomy Architecture](https://www.paa.dev/architecture)
- [OpenID AuthZEN](https://openid.net/wg/authzen/)
- [COAZ-MCP binding](https://openid.github.io/authzen/authzen-coaz-mcp-binding-1_0.html)
- [AuthZEN interoperability](https://authzen-interop.net/docs/intro/)
- [Mission Progressive Authorization](https://mcguinness.github.io/mission-bound-authorization/draft-mcguinness-oauth-mission-progressive.html)
- [n8n human-in-the-loop](https://docs.n8n.io/build/integrate-ai/ai-examples/human-in-the-loop-for-tools)
- [OpenTelemetry GenAI conventions](https://github.com/open-telemetry/semantic-conventions-genai)
- [Universal Earned Autonomy Layer](https://github.com/MMVFIRM/Universal-Earned-Autonomy-Layer)
- [Paperclip MCP governance](https://github.com/paperclipai/paperclip/blob/master/doc/MCP-ACCESS-GOVERNANCE.md)

## Open questions

1. Should PAA state travel in AuthZEN context or be synchronised as PDP policy data?
2. Which subject/action/resource bindings are mandatory for safe scope enforcement?
3. How should evidence-source trust be declared without creating an identity protocol?
4. Which OpenTelemetry GenAI fields are stable enough for the first adapter?
5. Which n8n primitives best preserve approval provenance across pause/resume?
6. Which lifecycle cases should be shared with the AuthZEN interoperability effort?

Feedback on boundaries and overlap is especially welcome before implementation begins.
