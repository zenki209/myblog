---
layout: post
title: "Understanding LLM Latency: TTFT, TPOT, and Decode Time"
date: 2026-12-29
categories: [artificial-intelligence, llm]
tags: [llm, ttft, tpot, inference, latency]
---

An LLM has two main phases: it reads the prompt first, then generates the response one token at a time. When a response is slow, separate those two phases before looking for the cause.

## The metrics

| Metric | Meaning | Phase |
|---|---|---|
| TTFT | Time until the first token arrives | Prefill |
| TPOT | Average time for each token after the first | Decode |
| Decode tok/s | Number of tokens generated per second | Decode |
| DecodeSec | Time spent generating the response after the first token | Decode |

TTFT includes prompt processing, queueing, and network time. TPOT measures decode speed.

## A candy machine example

Suppose a child asks a machine for five candies. The machine reads the request, then releases one candy at a time.

| Event | Metric | Example |
|---|---|---|
| Wait for the first candy | TTFT | 3 seconds |
| Wait for each later candy | TPOT | 2 seconds per candy |
| Candies produced per second | Decode tok/s | 1 / 2 = 0.5 candies per second |
| Wait from the first candy to the last | DecodeSec | 2 × 4 = 8 seconds |
| Total wait | Total | 3 + 8 = 11 seconds |

The formula uses 4, not 5. The first candy is already covered by TTFT.

- A longer prompt gives the machine more text to read, so TTFT increases.
- A longer answer requires more candy releases, so DecodeSec increases. The machine's TPOT stays the same.
- Repeating the same prompt prefix lets the machine reuse its cached prompt work, so TTFT can decrease.

## TPOT and decode tokens per second

TPOT and decode tokens per second are inverse measurements:

```text
Decode tok/s = 1 / TPOT
1 / 0.02 seconds = 50 tokens per second
```

Convert milliseconds to seconds before dividing. A TPOT of 20 ms is 0.02 seconds.

On `myter`, a measured generation rate of 31 tokens per second corresponds to a TPOT of approximately 32 ms.

| Metric | Lower is better | Higher is better |
|---|---|---|
| TPOT | Yes | No |
| Decode tok/s | No | Yes |

## The formula

```text
Total = TTFT + TPOT × (output tokens - 1)
TPOT = DecodeSec / (output tokens - 1)
```

For example, TTFT is 0.5 seconds, TPOT is 40 ms, and the response has 501 tokens:

```text
0.5 + 0.04 × (501 - 1) = 20.5 seconds
```

## What to remember

1. A longer prompt increases TTFT. A longer answer increases DecodeSec, not TPOT.
2. Compare TPOT, not DecodeSec, when comparing two machines or models.
3. TTFT has more effect on short answers. TPOT has more effect on long answers.
4. Streaming displays text sooner, but it does not change the total generation time.
5. Repeating a prompt prefix can reduce TTFT because the inference engine reuses cached prompt work, known as the KV cache.

## Diagnosis

| Symptom | Check |
|---|---|
| High TTFT | Prompt length, cold model start, queueing, gateway, or network |
| Slow decoding | CPU fallback, an oversized model, or too many concurrent users |
