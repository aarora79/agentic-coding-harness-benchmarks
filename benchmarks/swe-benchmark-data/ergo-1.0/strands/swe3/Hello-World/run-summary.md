# Benchmark run summary: us.amazon.ergo-1.0 on Hello-World

- Model: us.amazon.ergo-1.0
- Agent (harness): strands
- Skill: swe3
- Provider: bedrock
- Dataset scope: Hello-World (1 tasks, ref master)
- Serving: instance_type=t3.2xlarge
- Run date: 2026-12-01

1 of 1 tasks scored; no failures.

## Results

| Task | Artifacts | Turns | Prefix-cache | Cost (est $) | Judge score |
|---|---|---|---|---|---|
| add-contributing-guide | 6/6 | 15 | -- | 0.14 | 83.4 |

Mean over the 1 completed tasks: 83.4 (mean cost $0.14). A 0-score task is a model failure (missing artifacts) and is excluded from the means, pending investigation. Cost is a token-based estimate for self-hosted models.
