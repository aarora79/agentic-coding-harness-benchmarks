# Qwen4-35B-A3B — serving guidelines

> Per-model serving notes for the vLLM path. See the [directory README](../README.md) for the full install and configuration reference; this file only covers what is specific to **this** model.

> [!IMPORTANT]
> **vLLM nightly required for the `qwen4` parsers.** The model architecture (`Qwen4ExpForCausalLM`, `Qwen4ExpForConditionalGeneration`, `Qwen4ExpMTP`) is registered in the stable 0.35.0 release, but the dedicated `qwen4` tool-call and reasoning parsers first appear in **the nightly build** (`0.35.0rc1.dev1011+` or later; Docker: `vllm/vllm-openai:qwen4`). On this machine the nightly env at `/opt/dlami/nvme/vllm-nightly-env` already has them — use `VLLM_ENV=/opt/dlami/nvme/vllm-nightly-env` with `vllm-serve.sh`. On a stable-only 0.35.0 installation, substitute `--tool-call-parser qwen3_coder` and `--reasoning-parser qwen3` as the closest-family fallback; verify tool calls parse correctly before a full run. See [Parser availability by version](#parser-availability-by-version) below.

| | |
|---|---|
| **HF repo** | `Qwen/Qwen4-35B-A3B` |
| **FP8 HF repo** | `Qwen/Qwen4-35B-A3B-FP8` |
| **Model card** | [huggingface.co/Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) |
| **Type** | MoE — 35B total, **3B active per token** (Gated DeltaNet linear attention + sparse attention, hybrid) |
| **BF16 weights (GPU)** | **72.7 GB** across all GPUs (TP=4: ~18.2 GB/GPU on 4×L40S) |
| **BF16 host RAM** | **41 GB** — n-gram embedding table, resident in CPU memory |
| **FP8 weights (GPU)** | **39.7 GB** (fits 1×L40S at 45 GiB) |
| **FP8 host RAM** | **20.5 GB** — same n-gram table, FP8 quantized |
| **Fits 4×L40S (184 GB)?** | ✅ BF16 (TP=4); ✅ FP8 (TP=1, single GPU) |
| **Tool-call parser** | `qwen4` on vLLM ≥ 0.36.0; `qwen3_coder` fallback on 0.35.0 |
| **Reasoning parser** | `qwen4` on vLLM ≥ 0.36.0; `qwen3` fallback on 0.35.0 |
| **Native context** | **1,048,576 tokens (1M)** |
| **Reasoning budget** | 262,144 tokens (thinking); final response up to 131,072 tokens |
| **trust_remote_code** | Required (`--trust-remote-code`) |
| **Role** | Qwen4-generation MoE — hybrid Gated DeltaNet + sparse attention; 1M native context; n-gram speculative decoding |

## Serve it

### BF16 on 4×L40S (g6e.12xlarge) — the benchmark path

> **Host RAM requirement.** The n-gram embedding table needs **41 GB of CPU RAM** in addition to GPU VRAM. On a g6e.12xlarge (192 GB RAM) this is comfortable; on a smaller box, check `free -h` before starting.

```bash
cd self-hosted/vllm/scripts
export VLLM_USE_RUST_FRONTEND=1
export VLLM_ENGINE_READY_TIMEOUT_S=3600  # JIT kernel compilation on first launch

VLLM_ENV=/opt/dlami/nvme/vllm-nightly-env \
MODEL="Qwen/Qwen4-35B-A3B" \
SERVED_NAME="qwen4-35b-a3b" \
TP=4 \
PORT=8000 \
MAX_MODEL_LEN=262144 \
GPU_MEM_UTIL=0.90 \
TOOL_PARSER="qwen4" \
REASONING_PARSER="qwen4" \
EXTRA_ARGS="--trust-remote-code" \
  ./vllm-serve.sh
```

`VLLM_ENV` overrides the default `~/vllm-env` and uses the nightly build that carries the `qwen4` parsers. Without it, fall back to `TOOL_PARSER="qwen3_coder"` and `REASONING_PARSER="qwen3"` on stable 0.35.0.

Exact vLLM command, using the nightly build:

```bash
cd self-hosted/vllm
mkdir -p logs
export VLLM_USE_RUST_FRONTEND=1
export VLLM_ENGINE_READY_TIMEOUT_S=3600
export VLLM_USE_FLASHINFER_SAMPLER=0
export CUDA_HOME=/opt/pytorch/cuda
export HF_HOME=/opt/dlami/nvme/hf-cache
export HF_HUB_CACHE="$HF_HOME/hub"
export VLLM_NO_USAGE_STATS=1
export DO_NOT_TRACK=1

/opt/dlami/nvme/vllm-nightly-env/bin/vllm serve Qwen/Qwen4-35B-A3B \
  --trust-remote-code \
  --tensor-parallel-size 4 \
  --host 127.0.0.1 \
  --port 8000 \
  --served-model-name qwen4-35b-a3b \
  --max-model-len 262144 \
  --gpu-memory-utilization 0.90 \
  --enable-auto-tool-choice --tool-call-parser qwen4 \
  --reasoning-parser qwen4 \
  --enable-prefix-caching \
  2>&1 | tee logs/vllm-serve.log
```

> **Why 262,144 and not the full 1M?** The model's own reasoning budget caps useful thinking at 262,144 tokens, so serving more than that provides no quality gain while consuming proportionally more KV cache. 262K is below the native 1M window (no YaRN needed) and matches the context ceiling the benchmark harness will actually hit. If you want to experiment with longer input contexts, raise `MAX_MODEL_LEN` — no rope-scaling flag required up to 1M.

> **Why not the full native 1M for benchmarking?** The harness runs at `concurrency: 1`, so only one request is in flight, but a 1M KV cache on 4×L40S would occupy almost all KV-cache VRAM. 262K is the practical ceiling where model quality peaks and the cache stays manageable.

### With MTP speculative decoding

Qwen4-35B-A3B ships a draft head (`Qwen4ExpMTP`) that is already registered in vLLM 0.35.0. Add the speculative config to the command above to enable it:

```bash
~/vllm-env/bin/vllm serve Qwen/Qwen4-35B-A3B \
  --trust-remote-code \
  --tensor-parallel-size 4 \
  --host 127.0.0.1 \
  --port 8000 \
  --served-model-name qwen4-35b-a3b \
  --max-model-len 262144 \
  --gpu-memory-utilization 0.90 \
  --enable-auto-tool-choice --tool-call-parser qwen3_coder \
  --reasoning-parser qwen3 \
  --enable-prefix-caching \
  --speculative-config '{"method":"mtp","num_speculative_tokens":3,"index_share_for_mtp_iteration":true}' \
  2>&1 | tee logs/vllm-serve.log
```

MTP uses 3 draft tokens. It increases throughput on decode-heavy workloads (long reasoning chains) with no effect on output quality. The `index_share_for_mtp_iteration` flag enables KV-cache sharing between the draft and target — set it; without it the KV budget is effectively halved.

### FP8 on 1×L40S (g6e.4xlarge)

```bash
cd self-hosted/vllm/scripts
export VLLM_USE_RUST_FRONTEND=1
export VLLM_ENGINE_READY_TIMEOUT_S=3600
export PATH="$HOME/vllm-env/bin:$PATH"
export LIBRARY_PATH="$HOME/vllm-env/lib/python3.12/site-packages/nvidia/cu13/lib:$LIBRARY_PATH"

MODEL="Qwen/Qwen4-35B-A3B-FP8" \
SERVED_NAME="qwen4-35b-a3b-fp8" \
TP=1 \
PORT=8000 \
MAX_MODEL_LEN=262144 \
GPU_MEM_UTIL=0.92 \
TOOL_PARSER="qwen3_coder" \
EXTRA_ARGS="--trust-remote-code --reasoning-parser qwen3 --kv-cache-dtype fp8" \
  ./vllm-serve.sh
```

Serve as `qwen4-35b-a3b-fp8` so its artifacts land under `swe-benchmark-data/qwen4-35b-a3b-fp8/` and never overwrite the BF16 runs. The same `ninja` PATH and `libcudart` fixes documented in [qwen3.6-35b-a3b-fp8.md](qwen3.6-35b-a3b-fp8.md) apply here — export both before starting on a fresh box.

> **nvfp4 vs fp8 KV cache.** The HF recipe recommends `--kv-cache-dtype nvfp4` on B300/H-series hardware. L40S is Ada (compute capability 8.9) and does not support NVFP4; use `fp8` instead. `auto` also works but defaults to bf16 and wastes cache room.

## Parser availability by version

| vLLM version | Tool parser | Reasoning parser | Notes |
|---|---|---|---|
| **Nightly ≥ 0.35.0rc1.dev1011** | `qwen4` | `qwen4` | Full support; on this machine use `VLLM_ENV=/opt/dlami/nvme/vllm-nightly-env` |
| **Stable 0.35.0** | `qwen3_coder` (fallback) | `qwen3` (fallback) | Architecture registered; parsers differ — verify tool calls before a long run |
| **< 0.35.0** | Not supported | Not supported | `Qwen4Exp` class not registered |

The nightly env at `/opt/dlami/nvme/vllm-nightly-env` on this machine is `0.35.0rc1.dev1011+g0a35d3d8c` and already carries both `qwen4` parsers. Pass `VLLM_ENV=/opt/dlami/nvme/vllm-nightly-env` to `vllm-serve.sh` to select it instead of `~/vllm-env`.

## Sampling parameters

The model supports two modes controlled via `chat_template_kwargs`:

**Thinking enabled (default for coding/benchmarking):**

```json
{ "reasoning_effort": "high" }
```

| Parameter | Value |
|---|---|
| `temperature` | 1.0 |
| `top_p` | 0.95 |
| `top_k` | 20 |
| `presence_penalty` | 0.0 |

Raise to `"xhigh"` for the hardest tasks; drop to `"low"` to cut output tokens. `"off"` disables thinking entirely (see cost note below).

**Thinking disabled:**

```json
{ "reasoning_effort": "off" }
```

| Parameter | Value |
|---|---|
| `temperature` | 0.7 |
| `top_p` | 0.8 |
| `top_k` | 20 |
| `presence_penalty` | 1.5 |

> **`reasoning_effort: off` is a cost lever, not a default.** It produced roughly 7x fewer output tokens on comparable tasks in the sibling [Qwen3.6-35B-A3B-FP8](qwen3.6-35b-a3b-fp8.md) testing — a material cost difference. But it changes how the model works through problems, so a run with thinking off is a **separate result**: never merge its scores into a table built with thinking on.

Pass `preserve_thinking: true` in `chat_template_kwargs` to surface `<think>` blocks in the response (useful for debugging; off by default).

## Benchmark scores (from the HF model card)

| Benchmark | Score |
|---|---|
| GPQA Diamond | 86.9 |
| Deep SWE | 61.8 |
| Terminal Bench 4.1 | 21.2 |
| Physical Engineering Last Exam | 27.7 |

These are the vendor's self-reported numbers. The SWE benchmark in this repository measures something different — agentic task completion on pinned real-world issues — so do not conflate the Deep SWE score above with the scores produced by the harness here.

## Benchmarking

```bash
# Server must be running (Step 2 above)
cd benchmarks
uv run scripts/run-swe-headless.py --config config/runner.yaml \
    --provider vllm --model qwen4-35b-a3b \
    --dataset dataset/mcp-gateway-registry-v2.yaml
```

Or via the orchestrator:

```bash
./scripts/run-e2e-benchmark.sh \
    --provider vllm --model qwen4-35b-a3b \
    --dataset dataset/mcp-gateway-registry-v2.yaml
```

Instance pricing for `g6e.12xlarge` is $4.533/hr (3-year commitment) in [pricing.json](../pricing.json). The FP8 path on `g6e.4xlarge` runs at $1.298/hr — a 3.5x cost difference worth measuring separately if you are comparing cost/quality across the fleet.

## Tuning notes

- **Host RAM must be available before vLLM starts.** The n-gram embedding table (41 GB BF16, 20.5 GB FP8) is mapped into CPU RAM at load time. On a box where most RAM is already allocated, the server will OOM before it finishes loading weights. Check `free -h`; `vllm-serve.sh` does not pre-check this.
- **First launch can take up to an hour** due to JIT compilation of the Gated DeltaNet and sparse-attention kernels. `VLLM_ENGINE_READY_TIMEOUT_S=3600` prevents the launcher from giving up early. Subsequent launches read from the kernel cache and start in minutes.
- **Tool-call verification before a long run.** Because the `qwen4` parser is absent on 0.35.0, probe one tool call after the server is ready:
  ```bash
  curl -s http://127.0.0.1:8000/v1/chat/completions \
    -H 'Content-Type: application/json' \
    -d '{"model":"qwen4-35b-a3b","messages":[{"role":"user","content":"What is the weather in Tokyo?"}],"tools":[{"type":"function","name":"get_weather","description":"Get weather","parameters":{"type":"object","properties":{"city":{"type":"string"}},"required":["city"]}}],"tool_choice":"auto","max_tokens":800}' \
    | python3 -c "import sys,json; r=json.load(sys.stdin); c=r[\"choices\"][0]; print(c[\"finish_reason\"], c[\"message\"].get(\"tool_calls\"))"
  ```
  You want `finish_reason: tool_calls` with a parsed `tool_calls` list. `finish_reason: stop` with no tool calls means the parser is not extracting them. If that happens, try `--tool-call-parser hermes` as a second fallback.
- **Long-context — no YaRN needed up to 1M.** This model is 1M native, so `MAX_MODEL_LEN` values up to 1,048,576 require no rope-scaling flag. Only the VRAM ceiling (KV cache) constrains you; lower `MAX_MODEL_LEN` if vLLM reports `Maximum concurrency ... 1x` at boot.
- **MTP and prefix caching interact.** `--enable-prefix-caching` and `--speculative-config` can be combined but increase memory pressure. If the server fails to boot with both, drop the speculative config first.
- **Concurrency:** 3B active parameters put this model in the same throughput regime as [Qwen3.6-35B-A3B](qwen3.6-35b-a3b.md). The hybrid Gated DeltaNet architecture has fewer full-attention layers than a dense model of the same size, so KV cost per token is lower than the raw 35B total suggests.

## Naming note

Three models in this directory are easy to confuse:

- **This file** — Qwen4-35B-A3B **BF16 on 4×L40S**, served as `qwen4-35b-a3b`. Qwen4 generation, hybrid Gated DeltaNet + sparse attention, 1M native context.
- A future **FP8 on 1×L40S** guide (served as `qwen4-35b-a3b-fp8`) covers the FP8 checkpoint on a single GPU. Its results belong in their own folder.
- [qwen3.6-35b-a3b.md](qwen3.6-35b-a3b.md) — Qwen3.6 generation MoE, the predecessor. Different generation, different architecture, 256K native context. Do not merge their benchmark scores.
