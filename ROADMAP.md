# Proposed roadmap

This roadmap describes planned work for an NLnet Restack application. No funding has been awarded and dates are not committed.

| Milestone | Public outcome | Estimated effort |
|---|---|---:|
| M1 | Upstream alignment, threat model and interoperability scenarios | 45 h |
| M2 | Evidence adapter contract and deterministic eligibility evaluator | 70 h |
| M3 | PAA–AuthZEN profile, bridge and reference policy packs | 90 h |
| M4 | COAZ-MCP and n8n reference integrations | 75 h |
| M5 | Conformance harness, documentation and upstream submissions | 45 h |
| **Total** |  | **325 h** |

## Completion criteria

- a fresh clone can run a documented end-to-end scenario;
- identical evidence, rule version and time window produce identical eligibility results;
- no transition to less oversight occurs without a human PAA decision;
- stale or missing state cannot increase authority;
- two AuthZEN-compatible reference configurations produce expected decisions;
- MCP and n8n paths enforce the lifecycle, including emergency demotion;
- the public corpus includes positive, negative and adversarial cases;
- relevant upstream design discussions and patches are submitted publicly.
