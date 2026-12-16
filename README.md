# llm-bench

How fast does a local coding LLM actually run on a free GitHub Actions runner (CPU only, no GPU)?

This repo runs one fixed prompt through [llama.cpp](https://github.com/ggml-org/llama.cpp) with two GGUF models and records the real numbers: download time, model load time, prompt eval, generated tokens and **tokens per second**. Nothing here is estimated. Every number comes from the workflow log and the `bench-*.json` artifact of the run itself.

## Setup

- `runs-on: ubuntu-latest` (4 vCPU, 16 GB RAM, no GPU)
- llama.cpp prebuilt CPU build `b13385`
- prompt: `Write a Python function that reverses a string and add a docstring.`
- generation: `-n 200 --temp 0 -s 42 -c 2048 -t $(nproc)`, single turn
- timings parsed from llama.cpp's own `llama_perf_context_print` output

## Models

| model | quant | size |
| --- | --- | --- |
| Qwen2.5-Coder-7B-Instruct | Q4_K_M | 4.68 GB |
| Qwen2.5-Coder-1.5B-Instruct | Q4_K_M | 1.12 GB |

## What the workflow measures

1. runner specs (`nproc`, `lscpu`, `free -h`)
2. llama.cpp download time
3. model download time, bytes and MB/s from Hugging Face
4. model load time
5. prompt eval (tokens, ms)
6. generation: tokens generated, ms, ms/token, tokens per second
7. wall clock for generation, and end to end including both downloads

## Results

See the log of the latest `llm-bench` run (Actions tab) and its `bench-<model>.json` artifacts. The generated text is saved too, so the output quality can be judged next to the speed.

## Reproduce

Actions -> llm-bench -> Run workflow.
