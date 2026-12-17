# AI Survival Field Guide

A one-page web app version of the **AI Survival Analyzer** skill. Type a company name and Claude researches it live, then shows:

- A conservation-status gauge (Critically endangered → Least concern) with survival odds
- The outcome mix: thrives, survives diminished, acquired, perishes
- Ten weighted survival factors and five moat families, with evidence
- Competitors, historical analogues, bull and bear cases, and a 2030 pre-mortem "newspaper clipping"
- A survival strategy across nine paths, with 12/24/36-month milestones, kill criteria and signposts
- A shared "specimen collection" of every company assessed, ranked

## How it runs

`index.html` is a self-contained claude.ai artifact page. It uses two artifact capabilities:

- `sample` with web search: the visitor's own Claude account runs the research, so there is no API key and no server cost
- `downloads`: "Download PDF" builds a formatted, multi-page PDF of the report on screen (jsPDF, loaded on demand)
- `db`: saves each report to a shared `reports` collection, so repeat lookups are instant and shareable (`…#company-name`)

Claude returns structured JSON. The page computes the weighted score `S` and the baseline probability `P = 1/(1+e^(−1.8(S−3)))` in code. It caps judgment adjustments at ±15 points and rescales the outcome mix so it always sums to 100% and matches the model.

Opened outside claude.ai, the page loads but cannot run new assessments.

Assessments are AI-generated research, not financial advice.
