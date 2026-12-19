# Tuning LMCache 0.5.9 MP Mode for Multi-Turn Coding Agents on NVIDIA H200

By Spheron Research

Multi-turn coding agents spend much of their wall-clock time paused between inference turns while external shell tools, compilers, and test suites execute.
During those pauses, each idle session holds 12K to 24K tokens of warm KV cache in GPU HBM.
When concurrent agent sessions outgrow GPU HBM capacity, GPU-only serving engines evict those idle blocks and force follow-up turns to recompute the entire repository prefix from scratch.

In a 9,408-request benchmark (30 runs, 0 errors) on 1x NVIDIA H200 SXM5 over PCIe Gen5 x16 serving `Qwen/Qwen3-Coder-30B-A3B-Instruct-FP8`, we compared **LMCache 0.5.9 MP Mode** against **vLLM 0.35.0 Native OffloadingConnector**, **SGLang 1.0.1 HiCache**, and GPU-only baselines under a shared 64 GiB host-RAM KV tier.
We found that out-of-the-box LMCache MP defaults (`--eviction-policy LRU --eviction-trigger-watermark 0.80 --eviction-ratio 0.20`) leave 13 to 15 GiB of a 64 GiB pinned L1 DRAM pool idle under high concurrency.
Changing three flags (`--eviction-policy ARC --eviction-trigger-watermark 0.95 --eviction-ratio 0.05`) raised active L1 utilization to 59.6 GiB, cut L1 chunk re-writes by 39% to 48%, and boosted LMCache MP throughput **+18.6% at C=32 (723.7 output tok/s)** and **+35.7% at C=48 (584.8 output tok/s)**, taking first place overall across all six tested stacks.

All 9,408 per-request latency records, 30 run summaries, Prometheus metric diffs, and 48 paired 10,000-resample bootstrap confidence intervals are published under CC BY 4.0 in [Spheron Research Study 9](https://www.spheron.network/research/host-ram-kv-offload-lmcache-vllm-sglang/) and the [companion engineering analysis](https://www.spheron.network/blog/lmcache-vs-vllm-offload-vs-sglang-hicache-h200-benchmark/).

## Benchmark setup and hardware

All 30 runs executed sequentially on one dedicated NVIDIA H200 SXM5 node (143,771 MiB HBM3e, 700 W power cap, PCIe Gen5 x16 verified via `nvidia-smi`) with an Intel Xeon Platinum 8468 (16 vCPUs, single NUMA node 0) and 196.6 GiB host DRAM.
We pinned `vllm==0.35.0`, `lmcache==0.5.9`, `torch==2.14.0+cu130`, and `flashinfer-python==0.7.6.post1` in one virtual environment and `sglang==1.0.1`, `torch==2.15.0+cu132`, and `flashinfer-python==0.7.7` in a second isolated environment on Ubuntu 24.04.5 LTS (NVIDIA Driver `580.196.07`, CUDA 13.0).

To isolate host-RAM offloading behavior cleanly on one GPU, we set HBM utilization to `0.45` across all arms, yielding 30.43 GiB (318,464 KV tokens) in vLLM 0.35.0 and 33.32 GiB (363,846 KV tokens) in SGLang 1.0.1 for `Qwen/Qwen3-Coder-30B-A3B-Instruct-FP8` (96 KiB per BF16 KV token).
Each offload arm received an equal 64 GiB pinned host-RAM KV budget.

Each synthetic coding-agent session started with a 1,024-token shared system prompt plus an 11,264-token session-unique repository snapshot (~12,288 tokens on Turn 1), appended 1,024 tokens of deterministic tool output on every subsequent turn, generated exactly 128 output tokens (`temperature=0.0`, `ignore_eos=true`), and slept 1.5 to 2.5 seconds between turns to model shell tool execution.
We evaluated three working-set regimes using byte-identical prompts across all six arms (with distinct seeds per `(concurrency, repeat)` cell to prevent cross-cell leakage):

- **C=16** (10 turns, 160 requests/arm): ~346K peak KV tokens (~31.6 GiB), fitting right at the HBM edge.
- **C=32** (10 turns x 2 repeats, 640 requests/arm): ~692K peak KV tokens (~63.2 GiB, 2.2x vLLM HBM), exceeding HBM while fitting inside a 64 GiB host-RAM tier.
- **C=48** (8 turns x 2 repeats, 768 requests/arm): ~938K peak KV tokens (~85.8 GiB, 2.9x vLLM HBM), oversubscribing both HBM and the 64 GiB host-RAM pool.

## The eviction cliff and 3-way offload results

![Aggregate output throughput and effective prefix cache hit rate across C=16, C=32, and C=48 for all six arms on 1x NVIDIA H200 SXM5](images/fig-1-throughput-crossover.png)

At C=16, all three offloading engines added zero overhead and matched or slightly outperformed GPU-only baselines (`500.9` to `506.4` output tok/s, `100%` interactive SLA goodput).
LMCache 0.5.9 MP delivered the lowest decode ITL p50 among vLLM arms (`11.1` to `11.3 ms` vs `11.7 ms` GPU-only) because the MP cache server moves cache indexing and memory management off vLLM's Python GIL.

At C=32, both GPU-only baselines collapsed once active KV exceeded HBM capacity.
vLLM GPU-only dropped from `86.8%` to `7.5%` prefix hit rate (`271.0` output tok/s, `4.82 s` steady TTFT p50, `677 W` average power), while SGLang GPU-only dropped to `23.4%` (`301.2` output tok/s, `4.06 s` steady TTFT p50, `665 W`).

| Arm (C=32, 640 reqs, 2.2x HBM) | Out tok/s | vs vLLM GPU | Steady TTFT p50 | TTFT p95 | ITL p50 | Hit rate | SLA goodput | J/out tok |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| vLLM 0.35.0 GPU-only | 271.0 | 1.00x | 4.82 s | 9.27 s | 15.5 ms | 7.5% | 19.9% | 2.50 |
| vLLM + OffloadingConnector (64G) | 687.7 | 2.54x | 792 ms | 2.53 s | 14.8 ms | 87.6% | 93.3% | 0.83 |
| LMCache 0.5.9 MP Default (LRU 0.80) | 610.0 | 2.25x | 634 ms | 4.49 s | 14.2 ms | 78.7% | 74.7% | 1.03 |
| **LMCache 0.5.9 MP Tuned (ARC 0.95)** | **723.7** | **2.67x** | 683 ms | 2.56 s | **14.1 ms** | 86.3% | 92.0% | 0.85 |
| SGLang 1.0.1 GPU-only | 301.2 | 1.11x | 4.06 s | 11.97 s | 16.3 ms | 23.4% | 32.8% | 2.21 |
| SGLang 1.0.1 + HiCache (64G) | 699.6 | 2.58x | **302 ms** | **2.37 s** | 15.7 ms | 87.6% | 91.4% | 0.88 |

At C=48, active working-set KV (~85.8 GiB) overflowed the 64 GiB host-RAM pool itself, exposing eviction-policy differences cleanly.

| Arm (C=48, 768 reqs, 2.9x HBM) | Out tok/s | vs vLLM GPU | Steady TTFT p50 | TTFT p95 | ITL p50 | Hit rate | SLA goodput | J/out tok |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| vLLM 0.35.0 GPU-only | 293.4 | 1.00x | 10.45 s | 16.63 s | 16.0 ms | 6.4% | 2.6% | 2.30 |
| vLLM + OffloadingConnector (64G) | 394.1 | 1.34x | 3.80 s | 16.22 s | 15.8 ms | 42.8% | 35.4% | 1.66 |
| LMCache 0.5.9 MP Default (LRU 0.80) | 431.0 | 1.47x | 6.14 s | 12.22 s | 15.4 ms | 47.7% | 9.4% | 1.54 |
| **LMCache 0.5.9 MP Tuned (ARC 0.95)** | **584.8** | **1.99x** | **3.31 s** | **8.66 s** | **15.3 ms** | **70.3%** | 25.7% | **1.12** |
| SGLang 1.0.1 GPU-only | 307.9 | 1.05x | 11.90 s | 20.40 s | 16.0 ms | 12.0% | 3.5% | 2.20 |
| SGLang 1.0.1 + HiCache (64G) | 542.1 | 1.85x | 4.34 s | 10.67 s | 15.9 ms | 66.0% | 17.7% | 1.21 |

![Steady-state median TTFT and tail TTFT p95 at C=32 and C=48 across all six arms](images/fig-2-ttft-latency.png)

Across 672 paired steady-state turns at C=48, 10,000-resample paired bootstrap confidence intervals confirm that tuned LMCache MP beats default LMCache MP by `-2,615 ms` mean TTFT (`95% CI [-2,764, -2,466] ms`), beats vLLM OffloadingConnector by `-3,249 ms` (`95% CI [-3,549, -2,955] ms`), and beats SGLang HiCache by `-751 ms` (`95% CI [-911, -599] ms`).
At C=32 (`n=576` paired turns), SGLang HiCache retains the lowest steady-state median TTFT (`302 ms`, beating tuned LMCache MP by `-130 ms` mean TTFT, `95% CI [-180, -81] ms`), while tuned LMCache MP achieves the highest aggregate throughput (`723.7` vs `699.6 tok/s`) and lowest decode ITL (`14.1` vs `15.7 ms`).

## Root cause of default LMCache MP churn and the ARC + 0.95/0.05 fix

Inspecting LMCache's Prometheus metrics on `:8080/metrics` immediately revealed why default LMCache MP dropped to `78.7%` hit rate at C=32 even though it delivered faster median TTFT than vLLM OffloadingConnector (`634 ms` vs `792 ms`).
Under default settings, `lmcache_mp_l1_memory_usage_bytes` plateaued at `51.19 GiB` out of `64.00 GiB` (`79.98%`).

`lmcache server` defaults to `--eviction-policy LRU`, `--eviction-trigger-watermark 0.80`, and `--eviction-ratio 0.20`.
Once L1 utilization reaches `51.2 GiB`, the eviction controller sweeps 20% of the pool (~12.8 GiB), dropping active memory to ~38.4-45.9 GiB even though 64 GiB of pinned DRAM is already allocated.
Because our C=32 active working set peaks at `63.2 GiB`, default LRU + `0.80/0.20` repeatedly evicted live coding-agent sessions and forced redundant L1 re-writes.

![Ablation comparing default LMCache 0.5.9 MP (LRU, watermark 0.80, eviction ratio 0.20) versus tuned LMCache MP (ARC, watermark 0.95, eviction ratio 0.05) across L1 DRAM utilization, throughput, and chunk writes](images/fig-3-lmcache-arc-watermark-ablation.png)

Re-running the exact same 64 GiB L1 pool with `--eviction-policy ARC --eviction-trigger-watermark 0.95 --eviction-ratio 0.05` resolved both effects:

- **Higher effective L1 capacity:** Active L1 usage rose from `48.5-50.7 GiB` to `59.5-59.6 GiB` (~93% of the allocated 64 GiB slab).
- **Less write churn:** Total L1 write chunks (`lmcache_mp_l1_write_chunks_total`) dropped **39%** at C=32 (`4,370` down to `2,686`) and **48%** at C=48 (`12,238` down to `6,318`), while L1 read hits jumped **+50%** at C=48 (`10,607` up to `15,898`).
- **Scan resistance under oversubscription:** At C=48, Adaptive Replacement Cache (ARC) kept frequently reused multi-turn prefixes resident instead of letting cold Turn-1 repository loads evict them, lifting overall hit rate from `47.7%` to `70.3%` and throughput from `431.0` to `584.8 output tok/s` (+35.7%).

## Active GPU energy and PCIe Gen5 x16 transfer efficiency

![Active NVML GPU energy per output token and serving cost per million output tokens at C=32 and C=48](images/fig-4-energy-and-cost.png)

Across C=32 and C=48, NVML telemetry showed PCIe Gen5 x16 peaking at `56.3` to `56.7 GB/s` during LMCache MP CPU-to-GPU KV reloads, retrieving 11,264-token repository prefixes (~1.05 GiB) in 5 to 29 ms.
Avoiding prefix recomputation cut active GPU energy per output token from `2.50 J/out tok` (vLLM GPU-only) down to `0.85 J/out tok` at C=32 (**2.93x lower**) and from `2.30 J/out tok` down to `1.12 J/out tok` at C=48 (**2.06x lower**).

## Reproducible commands and cloud H200 operational notes

Two practical deployment details mattered on our Ubuntu 24.04 H200 node:

1. **Avoid the default port 5555 collision with NVIDIA DCGM:** Cloud H200 instances running `nv-hostengine` bind `127.0.0.1:5555` by default, causing `lmcache server` to fail with a gRPC bind error unless you override `--port` (for example `--host 127.0.0.1 --port 5566`).
2. **Pre-allocate pinned L1 DRAM upfront:** Pass `--no-l1-use-lazy` so the 64 GiB pinned slab is allocated during server startup (~25 seconds on Xeon 8468) instead of incurring `cudaHostAlloc` stalls during the first traffic burst.

```bash
lmcache server \
  --host 127.0.0.1 --port 5566 \
  --http-host 127.0.0.1 --http-port 8080 \
  --l1-size-gb 64 \
  --no-l1-use-lazy \
  --chunk-size 256 \
  --eviction-policy ARC \
  --eviction-trigger-watermark 0.95 \
  --eviction-ratio 0.05

vllm serve Qwen/Qwen3-Coder-30B-A3B-Instruct-FP8 \
  --gpu-memory-utilization 0.45 \
  --block-size 64 \
  --enable-prefix-caching \
  --kv-transfer-config '{"kv_connector":"LMCacheMPConnector","kv_role":"kv_both","kv_connector_extra_config":{"lmcache.mp.host":"127.0.0.1","lmcache.mp.port":5566}}'
```

## Summary

Host-RAM KV cache offloading over PCIe Gen5 x16 rescues multi-turn coding agents from HBM eviction collapse by 2.25x to 2.67x with zero overhead when workloads fit in HBM.
For LMCache 0.5.9 MP Mode operators running high-concurrency multi-turn agents, switching from default `LRU` (`0.80`/`0.20`) to `--eviction-policy ARC --eviction-trigger-watermark 0.95 --eviction-ratio 0.05` is a zero-hardware-cost change that recovers ~10 GiB of usable L1 capacity, cuts L1 write churn nearly in half, and lifts C=48 throughput by +35.7%.
Full CSV datasets and reproduction details are available at [Spheron Research Study 9](https://www.spheron.network/research/host-ram-kv-offload-lmcache-vllm-sglang/).
