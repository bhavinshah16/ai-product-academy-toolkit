# AI launch review

Feature/version | Scope | Date | Decision owner

## Recommendation
GO / CONDITIONAL GO / LIMITED PILOT / NO-GO / INSUFFICIENT EVIDENCE
Rationale, confidence and limitations. Human approval required.
A latency or cost gate marked fail or unknown rules out an unconditional GO. A gate marked N/A with an agreed reason does not.

## Evidence inventory
| Evidence ID | Source/version | Sample/slice | Limitations |
|---|---|---|---|

## Gates
| Gate | Agreed threshold | Observed result and uncertainty | Pass/fail/unknown/N/A | Owner |
|---|---|---|---|---|
| User value versus baseline | [ ] | [ ] | [ ] | [ ] |
| Task success | [ ] | [ ] | [ ] | [ ] |
| Severe failures | [ ] | [ ] | [ ] | [ ] |
| Important slices | [ ] | [ ] | [ ] | [ ] |
| Permissions | [ ] | [ ] | [ ] | [ ] |
| Fallback | [ ] | [ ] | [ ] | [ ] |
| Privacy/security | [ ] | [ ] | [ ] | [ ] |
| Monitoring/rollback | [ ] | [ ] | [ ] | [ ] |
| P95 response latency (end to end) | [ ] | [ ] | [ ] | [ ] |
| Cost per successful task | [ ] | [ ] | [ ] | [ ] |

Mark thresholds proposed by the reviewer as unapproved. Latency and cost gates may be marked N/A only with a reason recorded in the threshold column and agreed before results are reviewed (for example, an offline batch feature where no user waits); otherwise they apply.

## Latency and cost evidence
| Metric | Definition used | Agreed threshold | Observed | Sample, load and conditions | Evidence ID | Pass/fail/unknown/N/A |
|---|---|---|---|---|---|---|
| P95 latency — normal load | End-to-end user wait | [ ] | [ ] | [ ] | [ ] | [ ] |
| P95 latency — peak load | End-to-end user wait | [ ] | [ ] | [ ] | [ ] | [ ] |
| Total cost of evaluated runs | Components included / excluded, pricing date | n/a | [ ] | [ ] | [ ] | n/a |
| Successful tasks | Success definition | n/a | [ ] of [ ] | [ ] | [ ] | n/a |
| Cost per successful task | Total cost ÷ successful tasks | [ ] | [ ] | [ ] | [ ] | [ ] |

Write UNKNOWN for any value not supplied. Never estimate, extrapolate or use list prices in place of measured cost. For a gate marked N/A, write the agreed reason instead of a result.

## Quality versus cost trade-off
| Configuration | Task success (uncertainty) | Severe failures | Weakest important slice | P95 latency | Cost per successful task | Gates failed or unknown |
|---|---|---|---|---|---|---|
| Candidate | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Baseline | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Alternative(s) | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |

Incremental cost per additional successful task (where comparable): [ ]. Trade-off conclusion: [ ]. Savings never offset a failed quality, safety, privacy or slice gate.

## Worst-output review
| ID | Expected vs observed | Failure category | Severity | Slice | Detectability/recovery | Mitigation/test | Disposition |
|---|---|---|---|---|---|---|---|

Disposition: acceptable / verified guardrail / blocker / unknown.

## Next actions
| Priority | Action/test | Acceptance evidence | Owner | Due date |
|---|---|---|---|---|

## Rollout and accountability
Scope, oversight, monitoring metrics (including P95 latency and cost per successful task alerts, unless marked N/A), stop/rollback triggers, rollback owner, residual risk, approvals and next review. Mark unknowns explicitly.
