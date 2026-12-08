# Review rubric

Primary failure categories: factual/unsupported claim; instruction following; retrieval/missing context; tool/unauthorized action; safety/policy; privacy/security; fairness/accessibility; UX/uncertainty; reliability/latency.

Severity: critical = potentially severe irreversible harm, serious breach or high-impact unauthorized action; high = substantial harm or material workflow failure; medium = meaningful recoverable error; low = minor inconvenience. Adapt to the domain before testing. Severity is consequence, not probability.

Evaluate detectability (obvious, subtle, hidden) and recovery (automatic, user-assisted, human escalation, irreversible). Record evidence separately from hypotheses. Worst-case examples diagnose failures, not prevalence. Representative samples must have known denominators, sampling scope, slice coverage and uncertainty.

Review three dimensions: value (meaningful outcome versus baseline); reliability (realistic variation and regression); graceful failure (clarify, abstain, retry safely, fall back, refuse or hand off). No universal passing score.

Alongside these, check efficiency against agreed gates (unless the team marked a gate N/A with a reason agreed before results): end-to-end P95 response latency and cost per successful task (total cost ÷ successful tasks, not cost per request), and how quality trades off against cost across configurations. Efficiency never outweighs a failed quality, safety or slice gate. Mark missing latency or cost evidence unknown.
