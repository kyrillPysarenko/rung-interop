# Rung Interop

**Evidence suggests. Humans decide. Existing authorization infrastructure enforces.**

Rung Interop is a proposed open interoperability and conformance kit for progressive autonomy in agentic systems.

It connects four existing layers:

1. evaluation, human-review and production evidence;
2. a deterministic eligibility report;
3. a human-approved transition in the [Progressive Autonomy Architecture (PAA)](https://www.paa.dev/architecture);
4. runtime enforcement through [OpenID AuthZEN](https://openid.net/specs/authorization-api-1_0.html) and [COAZ-MCP](https://openid.github.io/authzen/authzen-coaz-mcp-binding-1_0.html).

```text
eval / HITL / runtime evidence
              ↓
deterministic eligibility report
              ↓
human-approved PAA transition
              ↓
current oversight state
              ↓
AuthZEN decision
              ↓
MCP / n8n enforcement
```

In plain language:

> Rung computes the proposal. A human decides. PAA records the decision. AuthZEN enforces it at real actions.

## Current status

**Design and funding preparation. No production-ready implementation exists yet.**

The immediate goal is to validate the system boundary with PAA, AuthZEN, COAZ-MCP, OpenTelemetry and n8n maintainers before freezing schemas or writing substantial code.

- Read the [design proposal](docs/design.md).
- Review the [planned milestones](ROADMAP.md).
- Open a [design feedback issue](https://github.com/kyrillPysarenko/rung-interop/issues/new?template=design-feedback.yml).

## Intended outputs

- a provenance-preserving evidence adapter contract;
- adapters for n8n HITL, generic eval results and selected OpenTelemetry signals;
- a deterministic eligibility evaluator and report schema;
- a PAA integration and PAA-to-AuthZEN interoperability profile;
- AuthZEN-compatible reference policy/configuration examples;
- COAZ-MCP and n8n enforcement examples;
- an implementation-neutral conformance corpus and CLI;
- a threat model and reproducible end-to-end demo.

## Non-goals

Rung Interop is not:

- another AI agent or LLM judge;
- a general evaluation platform;
- a new trust score, lease or authorization token;
- a replacement for PAA, AuthZEN, COAZ-MCP or existing policy engines;
- a central production database or hosted control plane;
- an automatic promotion mechanism;
- a legal compliance product.

Software may calculate that configured evidence conditions are satisfied, but only a human may approve a transition to less oversight. Missing, stale or ambiguous state must fail closed.

## Why this project

The individual building blocks exist, but an open reference lifecycle connecting them was not found during research in August 2026.

The project's narrow hypothesis is:

> Shared adapters and conformance scenarios can make progressive oversight portable across evidence sources, governance systems, policy decision points and runtimes without introducing another control plane.

This is not a claim that progressive autonomy, human approval, evals or policy engines are new. Related work is listed in the [design proposal](docs/design.md#related-work).

## License

Apache License 2.0. See [LICENSE](LICENSE).

## Funding transparency

This repository is being prepared for an NLnet Restack funding proposal. No grant has been awarded. Any future funding status and use of generative AI will be disclosed in the repository.
