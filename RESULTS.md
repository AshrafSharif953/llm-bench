# Measured results

Every number below was produced by the `llm-bench` workflow on GitHub's `ubuntu-latest` runner: **4 vCPU, 15 GiB RAM, no GPU**. llama.cpp prebuilt CPU build `b13385`. Nothing is estimated.

Prompt (fixed): `Write a Python function that reverses a string and add a docstring.`
Generation: `-n 200 --temp 0 -s 42 -c 2048 -t 4`, single turn.

Runs 2 and 3 also ran `llama-bench -p 512 -n 200 -r 3` (three repetitions each) for a controlled figure with a standard deviation. Each run is a separate runner machine, so the spread between runs is real host-to-host variance, not measurement noise inside a run.

## Qwen2.5-Coder-7B-Instruct, Q4_K_M (4.68 GB)

| run | model download | load only (no generation) | prompt (44 tokens) | generation | tokens/s | llama-bench pp512 | llama-bench tg200 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 100.0 s (46.8 MB/s) | - | - | hit the 200-token cap, 20.6 s wall | 6.9 | - | - |
| 2 | 18.4 s (255 MB/s) | 7.4 s | 1.04 s (42.5 t/s) | 110 tokens / 13.2 s | 8.25 | 46.7 t/s (sd 0.5) | 8.23 t/s (sd 0.12) |
| 3 | 15.4 s (305 MB/s) | 11.2 s | 2.02 s (21.8 t/s) | 110 tokens / 15.5 s | 7.03 | 24.9 t/s (sd 0.02) | 7.12 t/s (sd 0.01) |

The model answered the prompt correctly in every run (function + docstring, `s[::-1]`).

## Qwen2.5-Coder-1.5B-Instruct, Q4_K_M (1.12 GB)

| run | model download | load only (no generation) | prompt (44 tokens) | generation | tokens/s | llama-bench pp512 | llama-bench tg200 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 30.2 s (37.1 MB/s) | - | - | 5.2 s wall | 32.0 | - | - |
| 2 | 2.8 s (393 MB/s) | 1.03 s | 0.23 s (191.8 t/s) | 111 tokens / 5.36 s | 20.51 | 263.0 t/s (sd 1.0) | 20.62 t/s (sd 0.53) |
| 3 | 19.9 s (56.1 MB/s) | 1.03 s | 0.23 s (192.9 t/s) | 111 tokens / 5.51 s | 19.97 | 253.9 t/s (sd 1.3) | 20.33 t/s (sd 0.48) |

Correct answer in every run. Run 1 landed on a faster host (32 t/s); runs 2 and 3 agree at ~20 t/s, which is the number to trust.

## Reading the numbers

- **Generation speed is the wall for a coding bot.** 7B writes roughly 7-8 tokens/s, so a 200-token function takes ~25-30 s including prefill. 1.5B writes ~20 tokens/s, so the same answer lands in ~5-6 s.
- **Prompt processing is the hidden cost.** A real bot pastes files into the prompt. 7B prefill ran at 25-47 t/s in these runs, so a 4,000-token context costs 85-160 s before the first output token. 1.5B prefill ran at ~250-260 t/s, so the same context costs ~15 s.
- **Per-job startup is not free.** Downloading the weights took 15-100 s for the 7B (CDN speed varies a lot between runners) and 3-20 s for the 1.5B, plus 7-11 s to load the 7B into RAM and ~1 s for the 1.5B. Caching the GGUF between runs would remove the download.
- **Memory is not a problem.** A 4.68 GB Q4_K_M model runs fine in 15 GiB of RAM with room for a 2K context.
- **Cost.** GitHub Actions minutes are free for public repositories, so none of this touches the private-repo quota.

Raw evidence per run is in the `bench-<model>.json` artifacts, next to the full llama.cpp output and the generated text.
