# Results: Strands Agents harness (swe3)

Benchmark results for every model run under the **Strands Agents** coding agent with the **swe3** skill on `mcp-gateway-registry-v2`, generated from the committed `run-summary.json` files. Regenerate with `uv run scripts/gen_agent_report.py --harness strands --skill swe3 --repo mcp-gateway-registry-v2`. See [Strands setup](strands-setup.md) for install and configuration. Companion to the cross-harness comparison [agentic-coding-swe-comparison-swe3.md](agentic-coding-swe-comparison-swe3.md).

## Results by model

| Model | Mean score | Completed | Input | Output | Cache read | Cache write | Tokens processed† | Wall-clock | Run cost | Cost basis* |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| claude-opus-5-5 | 81.21 | 21/21 | 1,660 | 980,873 | 74,748,022 | 2,483,522 | 78,214,077 | 184.8m | $51.69 | metered (Bedrock) |
| ergo-1.0 | 78.20 | 21/21 | 8,544 | 2,124,483 | 426,336,345 | 5,319,642 | 433,789,014 | 241.4m | $28.40 | metered (Bedrock) |
| claude-sonnet-5-5 | 76.73 | 21/21 | 1,122 | 681,675 | 43,052,826 | 1,933,669 | 45,669,292 | 74.1m | $20.26 | metered (Bedrock) |
| claude-haiku-4-5 | 51.20 | 20/21 | 46,996 | 687,756 | 68,911,255 | 1,935,109 | 71,581,116 | 136.3m | $14.08 | metered (Bedrock) |
| minicpm5-2b | 45.28 | 21/21 | 3,245,301 | 689,816 | 156,682,768 | 0 | 160,617,885 | 167.4m | $6.93 | hardware-derived (g6e.4xlarge) |

\* **Cost basis differs by row and the dollars are NOT directly comparable.** _hardware-derived (throughput)_ (self-hosted vLLM): a rented GPU has no per-token bill, so cost is the model's blended cost-per-token -- the cheapest concurrency level of ITS OWN throughput sweep -- times the tokens this run processed. Each row is priced at the rate of the instance that model was actually served on, named in this column, at that instance's rate in self-hosted/vllm/pricing.json. **The instance differs by row, so a self-hosted dollar figure is the cost of that model's work on ITS OWN hardware, not a common basis**; comparing two self-hosted rows compares two model-plus-hardware pairings rather than the models alone. This prices the real work done, unlike a wall-clock estimate that would also charge idle agent-thinking time. _metered (Bedrock)_: a hosted API's real per-token bill, summed over the run. It is a metered invoice, not a hardware estimate, and (unlike the self-hosted rows) it benefits from Bedrock prompt caching. See [cost-per-task-methodology.md](cost-per-task-methodology.md).

† **Tokens processed** counts input + output + cache-read + cache-write -- all tokens the model actually processed, not just fresh input+output. On the Bedrock path a task often reports only ~2 fresh input tokens with the rest served from prompt cache, so counting input+output alone would understate the real work ~100x. (Self-hosted rows report their cache reuse via server-side Prometheus counters, folded in here where present.)

A task scoring 0 (missing/empty artifacts) is a model failure, excluded from the mean but counted in `Completed`. A model with 0 scored tasks did not complete any task under this harness.

## Charts

### Cost vs. quality (Pareto frontier)

![Cost vs quality, Strands Agents harness](images/cost-quality-strands-swe3.png)

### Quality by dimension (radar)

![Quality radar, Strands Agents harness](images/quality-radar-strands-swe3.png)

### Cost vs. accuracy (bubble area = tokens)

x = cost per task, y = mean score, bubble area = total tokens processed, color = hosting basis (metered Bedrock vs hardware-derived self-hosted -- NOT directly comparable as raw dollars; see the cost note above).

![Cost vs accuracy, Strands Agents harness](images/cost-accuracy-bubble-strands-swe3.png)

## Notes on these runs

This section is written by hand, below the generated part, and a regenerate does not keep it. Add it back after running the generator.

The rows used different versions of the Strands runner.

| Model | Run date | Path | Runner |
|---|---|---|---|
| claude-opus-5-5 | 2026-10-02 ([#195](https://github.com/aarora79/agentic-coding-harness-benchmarks/pull/195)) | Amazon Bedrock | Strands as first added in [#194](https://github.com/aarora79/agentic-coding-harness-benchmarks/pull/194): skill loaded through the `AgentSkills` plugin, no tool-output cap, no tool-name map |
| claude-haiku-4-5 | 2026-10-04 ([#206](https://github.com/aarora79/agentic-coding-harness-benchmarks/pull/206)) | Amazon Bedrock | the same runner as Opus 5.5 |
| claude-sonnet-5-5 | 2026-10-04 ([#203](https://github.com/aarora79/agentic-coding-harness-benchmarks/pull/203)) | Amazon Bedrock, `global.` cross-region profile | the same runner as Opus 5.5 |
| minicpm5-2b | 2026-10-04 ([#196](https://github.com/aarora79/agentic-coding-harness-benchmarks/issues/196)) | self-hosted vLLM, 131,072-token window | the runner after [#204](https://github.com/aarora79/agentic-coding-harness-benchmarks/pull/204), with the five changes listed in [strands-setup.md](strands-setup.md#where-the-runner-departs-from-strands-as-it-ships) |
| ergo-1.0 | 2026-12-01 ([#234](https://github.com/aarora79/agentic-coding-harness-benchmarks/pull/234)); two tasks re-run 2026-12-02 | Amazon Bedrock, `us.` profile | the current runner; Ergo does not support automatic prompt caching, so the runner's cache setting is a no-op |

Opus 5.5 scored 81.21 under Strands and 81.16 under omp on the same 21 tasks, and cost $2.46 a task under Strands against $4.44 under omp (`benchmarks/swe-benchmark-data/claude-opus-5-5/{strands,omp}/swe3/mcp-gateway-registry-v2/run-summary.json`). A strong model on Bedrock did not need the changes in #204.

MiniCPM5-2B did. Before #204, Strands lost task attempts on this model to rejected summaries, single large tool results, skipped skill loads and Claude Code tool names. The [model guide](../self-hosted/vllm/models/minicpm5-2b.md#measured-results-strands-swe3-mcp-gateway-registry-v2) compares the run with omp's on the same model: 45.28 over 21 tasks against 42.59 over 19.

Haiku 4.5 scored 51.20 over 20 of 21 tasks under Strands, against 56.18 over 21 under omp, at $0.70 a task against $0.76. Its one failure, `honor-cloud-provider-override-in-ui`, ran 973 turns and then crashed with `RecursionError: maximum recursion depth exceeded`, close to Python's default limit of 1,000 frames, with no artifacts written (`benchmarks/swe-benchmark-data/claude-haiku-4-5/strands/swe3/mcp-gateway-registry-v2/honor-cloud-provider-override-in-ui/metrics.json`). None of the changes in #204 address this. [#208](https://github.com/aarora79/agentic-coding-harness-benchmarks/issues/208) raises the recursion limit so the runner allows up to 1,000 tool turns.

Sonnet 5.5 has no omp run to compare against. Its results first landed in a folder named after the full profile id, `global.anthropic.claude-sonnet-5-5`, because the folder-name rule did not strip the `global.` prefix; [#205](https://github.com/aarora79/agentic-coding-harness-benchmarks/issues/205) fixed the rule and moved the folder to `claude-sonnet-5-5`.

Ergo 1.0 scored 78.20 over all 21 tasks under Strands, against 79.31 over 20 under omp, at $1.35 a task against $2.66 (`benchmarks/swe-benchmark-data/ergo-1.0/{strands,omp}/swe3/mcp-gateway-registry-v2/run-summary.json`). On the 18 tasks both runs first scored, the two harnesses split 9 wins each. Two tasks, `cli-custom-egress-oauth-provider-flags` and `consistent-csrf-across-toggle-endpoints`, produced all six artifacts in #234 but the judge failed on both (a validation error and a JSON parse error), and the artifacts were not kept. They were run again on 2026-12-02 and scored 79.2 and 85.8; the other 19 rows are the #234 runs. Their cost was null in #234 because the Ergo rates were not yet in the price table, and is now priced from the recorded tokens.

Two sanity runs on the one-task `hello-world` dataset (`benchmarks/dataset/hello-world.yaml`) checked the harness when it was added in #194. They use a different dataset, so they stay out of the table: `claude-opus-4-8` scored 78.2, and `claude-haiku-4-5` wrote all six artifacts but was not judged.
