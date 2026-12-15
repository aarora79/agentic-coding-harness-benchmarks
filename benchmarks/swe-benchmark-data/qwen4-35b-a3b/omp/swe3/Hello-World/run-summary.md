# Benchmark run summary: qwen4-35b-a3b on Hello-World

- Model: qwen4-35b-a3b
- Agent (harness): omp
- Skill: swe3
- Provider: endpoint
- Dataset scope: Hello-World (1 tasks, ref master)
- Serving: instance_type=g6e.12xlarge, context_window=262144
- Run date: 2026-12-15

1 of 1 tasks scored; no failures.

## Results

| Task | Artifacts | Turns | Prefix-cache | Cost (est $) | Judge score |
|---|---|---|---|---|---|
| add-contributing-guide | 6/6 | 18 | 94.4% | -- | 84.8 |

Mean over the 1 completed tasks: 84.8 (mean cost $None). A 0-score task is a model failure (missing artifacts) and is excluded from the means, pending investigation. Cost is a token-based estimate for self-hosted models.

