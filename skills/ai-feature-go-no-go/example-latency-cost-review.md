# Worked example: latency and cost in a launch review (fictional)

**Feature:** *ReplyDraft*, an assistant that drafts replies to customer support tickets. A support agent reviews, edits and sends every draft; the assistant never sends on its own. **Decision owner:** Head of Support Product (fictional). **Rollout proposed:** all English and Spanish email tickets.

Every number, configuration and evidence ID below is **invented for teaching**. It does not describe any real product, model or vendor price. The review follows the [decision template](references/decision-template.md).

## 1. Gates agreed before results were reviewed
| Gate | Agreed threshold | Owner |
|---|---|---|
| Task success (agent sends draft with no or minor edits) | ≥ 85% | Product |
| Severe failures (wrong refund amount, wrong customer data, policy violation) | ≤ 0.5% of evaluated tickets | Product + Legal |
| Important slice: Spanish-language tickets | ≥ 80% task success | Product |
| P95 response latency, end to end, normal load | ≤ 4.0 s | Engineering |
| P95 response latency, end to end, peak load (3× normal) | ≤ 4.0 s | Engineering |
| Cost per successful task (model + retrieval + retries; agent review time tracked separately) | ≤ $0.10 | Finance + Product |
| Fallback when retrieval confidence is low (no draft, agent writes manually) | Verified in tests | Engineering |
| Privacy review, monitoring and rollback plan | Approved, owners named | Privacy / Engineering |

## 2. Evidence inventory
| Evidence ID | Source | Sample / slice | Limitations |
|---|---|---|---|
| EV-01 | Offline eval, three configurations, same tickets | 600 de-identified tickets; 80 Spanish | Single month of tickets; staging environment |
| EV-02 | Latency test, staging, normal load | Same 600 tickets, replayed at normal traffic | **No peak-load test was run** |
| EV-03 | Billing export for the EV-01 runs | Model, retrieval and retry charges, pricing as of test date | Excludes agent review time |
| EV-04 | Guardrail test: low-retrieval-confidence fallback | 40 constructed cases | Constructed, not sampled |
| EV-05 | Support ops report on today's manual process | Median handle time 6.0 min (reported) | Not measured on the EV-01 tickets; no cost or success data |
| EV-06 | Privacy review sign-off | Draft-only scope | Covers drafting only, not auto-send |

## 3. Latency and cost evidence
| Metric | Config A: premium model | Config B: mid-tier model + retrieval (candidate) | Config C: small model |
|---|---|---|---|
| Tickets evaluated | 600 | 600 | 600 |
| Successful tasks | 540 | 516 | 438 |
| Total cost of runs (EV-03) | $45.00 | $18.00 | $6.00 |
| Cost per request (for reference only) | $0.075 | $0.030 | $0.010 |
| **Cost per successful task** | **$0.083** (45.00 ÷ 540) | **$0.035** (18.00 ÷ 516) | **$0.014** (6.00 ÷ 438) |
| **P95 latency, normal load** (EV-02) | **5.8 s** | **2.9 s** | **1.6 s** |
| **P95 latency, peak load** | **UNKNOWN** — not tested | **UNKNOWN** — not tested | **UNKNOWN** — not tested |
| Agent review cost per ticket | UNKNOWN — not measured | UNKNOWN — not measured | UNKNOWN — not measured |

The reviewer did **not** estimate peak-load latency from the normal-load result or from vendor documentation, and did not fill in agent review cost from the handle-time report. Both stay unknown until measured.

## 4. Quality versus cost trade-off
| Configuration | Task success (95% interval) | Severe failures | Spanish slice | P95 normal | Cost per successful task | Gates failed or unknown |
|---|---|---|---|---|---|---|
| A: premium | 90.0% (87.6–92.4%) | 1 / 600 (0.17%) | 87.5% (70/80) | 5.8 s | $0.083 | **Fails** P95 normal; peak P95 unknown |
| **B: mid-tier + retrieval** | 86.0% (83.2–88.8%) | 2 / 600 (0.33%) | 80.0% (64/80; 71.2–88.8%) | 2.9 s | $0.035 | Peak P95 **unknown** |
| C: small | 73.0% (69.4–76.6%) | 9 / 600 (1.5%) | 55.0% (44/80) | 1.6 s | $0.014 | **Fails** task success, severe failures, Spanish slice; peak P95 unknown |
| Baseline: manual replies | UNKNOWN on EV-01 tickets | UNKNOWN | UNKNOWN | n/a | UNKNOWN | Not comparable on this evidence |

**Reading the trade-off:**
- **C looks cheapest per request, but fails quality.** Its low cost cannot offset three failed quality and slice gates. It is out.
- **A buys 24 extra successful drafts for $27.00:** an incremental **$1.13 per additional successful task** over B ((45.00 − 18.00) ÷ (540 − 516)). It also fails the agreed latency gate. During the review, someone suggested relaxing the latency gate to 6 s so A could pass. The reviewer recorded that as a separate decision for the owner and did **not** change the threshold after seeing the results.
- **B passes every measured gate,** but two points are marginal: the lower end of its task-success interval (83.2%) is below 85%, and the Spanish slice is exactly at its 80% threshold on only 80 tickets. Its peak-load latency is unknown.
- **Versus today's manual process:** value is suggested by the handle-time report (EV-05), but cost and success were not measured on the same tickets, so the comparison is unknown.

## 5. Gates for the candidate (Config B)
| Gate | Threshold | Observed and uncertainty | Status |
|---|---|---|---|
| Task success | ≥ 85% | 86.0% (83.2–88.8%), n = 600 | Pass (marginal) |
| Severe failures | ≤ 0.5% | 0.33% (2 / 600) | Pass |
| Spanish slice | ≥ 80% | 80.0% (71.2–88.8%), n = 80 | Pass (marginal, small sample) |
| P95 latency, normal load | ≤ 4.0 s | 2.9 s, n = 600, staging | Pass |
| P95 latency, peak load | ≤ 4.0 s | Not measured | **Unknown** |
| Cost per successful task | ≤ $0.10 | $0.035 (excludes agent review time, as the gate defines) | Pass |
| Low-confidence fallback | Verified | 40 / 40 constructed cases fell back correctly (EV-04) | Pass (constructed cases) |
| Privacy, monitoring, rollback | Approved, owners named | Privacy signed off for draft-only (EV-06); monitoring plan includes P95 and daily cost-per-success alerts; rollback owner: Engineering lead | Pass |

## 6. Worst-output review (excerpt)
| ID | Expected vs observed | Category | Severity | Slice | Detectability / recovery | Mitigation / test | Disposition |
|---|---|---|---|---|---|---|---|
| W-01 | Quote current refund window; quoted last year's policy | Retrieval / missing context | High | All | Subtle; agent may not notice | Freshness filter on policy documents; re-run policy questions | Blocker until verified |
| W-02 | Formal Spanish register; mixed formal and informal | Fairness / accessibility | Medium | Spanish | Obvious; agent edits | Larger Spanish eval; register instruction | Acceptable with verified guardrail |
| W-03 | Draft within 4 s; 12 s on a 40-message thread (Config A) | Reliability / latency | Medium | Long threads | Obvious; agent writes manually | Truncate thread history; long-thread latency test | Acceptable (A not selected) |
| W-04 | Use order number from ticket; inserted a plausible but wrong one | Factual / unsupported claim | High | All | Subtle | Only insert identifiers copied from the ticket; validation test | Blocker until verified |

## 7. Recommendation
**CONDITIONAL GO for Config B, draft-only, with agent review of every draft.** This is not an unconditional go: one required latency gate is unknown, and two high-severity failures need verified fixes.

Conditions that must be met **and verified** before release (otherwise NO-GO):
1. Run a peak-load test (3× normal traffic). P95 end-to-end latency must be ≤ 4.0 s. Owner: Engineering.
2. Verify the fixes for W-01 (policy freshness) and W-04 (identifier validation) on a re-run of the affected tickets. Owner: Engineering + Product.

Next evidence that could change the decision:
- A Spanish eval of at least 300 tickets, to replace the marginal 80-ticket result. Owner: Evals.
- Measured agent review time per draft, so that total cost per successful task and the comparison with manual replies can be completed. Owner: Support ops.
- The owner's separate decision on whether a 6 s latency threshold is acceptable. If approved, Config A must be re-reviewed against all gates.

**Rollback triggers in production:** P95 latency above 4.0 s for 30 minutes, cost per successful task above $0.10 for a day, task success below 85% on weekly sampled review, or any severe failure involving customer data.

The skill recommends; accountable humans decide. These figures are fictional and must not be reused as benchmarks.
