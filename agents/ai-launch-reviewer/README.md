# AI Launch Reviewer

Review AI feature release readiness. By [Dr. Marily Nika](../../ABOUT.md).

It checks quality, safety and readiness gates, plus P95 response latency, cost per successful task and the quality-versus-cost trade-off. Missing latency or cost evidence is marked unknown, never estimated; a team may mark either gate N/A with a reason agreed before results are reviewed. These rules match the portable [AI Feature Go/No-Go skill](../../skills/ai-feature-go-no-go/SKILL.md).

## Run locally
From the repository root, follow the [Agent Lab setup](../README.md), then preview with no API calls:

```bash
python3 agents/run.py ai-launch-reviewer --dry-run
```

To generate a real response, set your chosen provider API key and model ID as described in the setup, then run:

```bash
python3 agents/run.py ai-launch-reviewer --provider openai --allow-api
```

Use `--input path/to/approved-data.md` for your own approved data, or the default fictional example. API usage may incur charges. Outputs require review.

[Instructions](instructions.md) · [Example](example.md) · [Agent Lab](../README.md)
