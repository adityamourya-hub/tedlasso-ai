# SwarmLLM reference results

These measurements and test counts come from [SwarmLLM at fdb628ea5](https://github.com/enapt/SwarmLLM/tree/fdb628ea5). They describe the upstream build. TedLasso AI has a different dependency lockfile and has not been benchmarked separately.

The upstream project reported 5337 lib tests + 80 integration tests.

<!-- headline:begin. Every number here must appear in the speed section's visible text below: the_readme_headline_figures_come_from_its_speed_section -->
- **1.4× the speed of llama.cpp.** On an 8 GB laptop graphics card it writes
  89–91 tokens a second to llama.cpp's 64; on the processor alone it reads a
  document 2× as fast. ([The numbers](#how-fast-is-it))
- **3× faster together.** A 14B model shared between a laptop in Thailand and a
  volunteer's computer in Australia writes code 3–3.5× as fast as the laptop
  can alone.
- **Models bigger than your computer.** Computers that each hold part of a
  model run it together, up to 70B.
<!-- headline:end -->

## How fast is it?

<!-- speeds:begin, reviewed for 0.3.346-alpha. Refreshed at every release: .claude/rules/completeness.md § "README speeds" -->
Speed is in **tokens a second**: a token is a word or part of one, and most
people read about 5 a second. The figures are from the project's test laptop,
with an 8 GB NVIDIA RTX 3070 graphics card and an 8-core AMD Ryzen 7 5800H
processor, on its own or teamed up with volunteers' computers.

<!-- release-check:begin -->
<!-- from the v0.3.345 release check's speed step, timed again on the published release with the machine idle, the check's own figures set aside -->
**On one computer.** Each model reads a 1,800-token document and writes 128
tokens about it.

| Model | Runs on | Writing (tokens a second) | Reading (tokens a second) |
|---|---|---|---|
| Qwen2.5 Coder 7B | the graphics card | 85–93 | 2,140–2,170 |
| Qwen2.5 14B | card and processor (too big for the card) | 14.3–15.3 | 730–750 |
| Qwen3 30B-A3B (2-bit) | card and processor (a mixture of experts, too big for the card) | 32–33 | 250 |
| Llama 3.2 3B | the processor only | 19.5–19.7 | 140 |
<!-- release-check:end -->

**Across computers.** The same laptop, in Thailand, asking a volunteer's
computer in Australia with a 12 GB RTX 3060 card, about 115-135 ms there and back.
When a model is split, a small helper guesses the next few words and the big
model checks them all at once, so each trip across the long link brings back
several words.

| Model, and how it is shared | Writing code | Writing prose |
|---|---|---|
| Qwen2.5 14B, about a sixth on this laptop and the rest in Australia | 50.8–60.3 | 19.8–26.9 |
| Qwen2.5 14B, half on each, set to "Start and finish on this computer" | 34.8–36.2 | 12.1–12.2 |
| Qwen3.5 9B, about half on this laptop and half in Australia, a smaller Qwen 3.5 guessing on this laptop's card | 27.6–31.5 | 18.8–19.9 |
| Qwen3.8 27B, the whole model on the computer in Australia, 33 of its 64 layers on its card and the rest on its processor | 16.0–17.1 | 7.1–7.4 |
<!-- measured on: every across-computer row the published v0.3.343 on both computers (this laptop's deployed CUDA build; the far computer aa3d1e66 in Australia, v0.3.343 too; 127-130 ms minimum round trip as each arm measured it), 12-13 17:34-18:33Z, ~/swarmllm-gate/field343/readme343.sh + ~/swarmllm-gate/night1213/chain{,2}.sh, ~/swarmllm-gate/deep/fr/real_link.sh (real_link9b.sh for the 9B), 160-token greedy replies after a warm-up, the client's decode_tok_s: the 14B sixth-and-rest row TAG=readme343f2 arms flowwide 1-2 (18:06-18:17Z, the owner's reply store off, the 1.5B helper on this card, every reply flowed: code 50.80-60.27 (6 replies), prose 19.79-26.94 (18); a first sitting 17:36-17:47Z set aside, a build shared the machine); the laptop-alone 14B figures TAG=readme343 arms locald 1, 3 and 5 (17:47-17:57Z: code 15.82 / 17.22 / 16.21, prose 13.44 / 12.42 / 12.80), interleaved with the "start and finish" row's arms dsdwfit 2 and 4 (this laptop [0, 12) and the end, the far computer the middle on its card, the 0.5B helper on this card: code 36.22 / 34.81, prose 12.11 / 12.24); its processor-helper figures TAG=readme343h arms dsdwfit 1-4 (to 18:03:59Z, SWARMLLM_PROCESSOR_MODELS=qwen2.5-0.5b-instruct-q8-0, drafter_on_card=false in every reply: code 22.83 / 22.97 / 22.75 / 23.53, prose 10.14 / 9.87 / 10.12 / 10.14); the Qwen3.5 9B row TAG=readme343_9b2 arms flowc 1-2 (18:29-18:33Z; parts 0-4 [0, 17) here with Qwen3.5-2B Q8_0 guessing on this card, 5-9 and the head [17, 32) on the far computer's card, every reply flowed: code 31.54 / 27.59, prose 18.84 / 19.87); the 27B row the live node's own route (~/swarmllm-gate/field343/readme343.sh, 17:34-17:35:38Z: the whole model to aa3d1e66, 33 of its 64 layers on its card, the rest on its processor; ask_tier.py, 160 tokens, thinking off, code and prose twice each after a warm-up: code 17.06 / 15.96, prose 7.07 / 7.43) -->

These replies always take the model's likeliest next word. Many chat apps ask
for some randomness instead (a "temperature" of 0.7 to 1.0): on the 14B split
such replies ran a tenth to a quarter slower, since a random pick is harder to
guess.

On its own this laptop writes the 14B's code at 15.8–17.2 tokens a second and
its prose at 12.4–13.4, so the two continents together write code 3–3.5×
as fast, and prose one and a half to two times as fast. Code is easier to
guess, and the guesses keep the long link busy ([how](plans/faster_than_local.md)).
"Start and finish on this computer" is that fast only while its small helper
model fits on this laptop's card beside the 14B: with other programs holding a
gigabyte of the card, the helper runs on the processor and the split writes
about 23 tokens a second of code and 10 of prose.

**Against llama.cpp.** The same laptop and the same 1,800-token document, the
two programs run one after the other, llama.cpp on its best settings and, on
the graphics card, asked the same way as SwarmLLM, through its own server:

| Model, and where it runs | Writing: SwarmLLM | Writing: llama.cpp | Reading: SwarmLLM | Reading: llama.cpp |
|---|---|---|---|---|
| Qwen2.5 Coder 7B, the graphics card | 89–91 | 64 | 2,250–2,330 | 2,120–2,130 |
| Llama 3.2 3B, the processor only | 19–22 | 15–16 | 148–152 | 76–77 |

On the card SwarmLLM writes about 1.4× as fast and reads the document a
little faster. On the processor it writes about 1.3× as fast and reads the
document about 2× as fast.
<!-- measured on: both programs in one sitting, 12-12 20:30-20:43Z (~/swarmllm-gate-common/vs_llamacpp.sh, ~/swarmllm-gate/deep/vsllama-1212-2030/), the card idle at 518 MiB with the live node stopped: SwarmLLM the published v0.3.341 as the release check runs it (its own 1,812-token document, 128 tokens written, the reply store off, two runs of two replies, range across all four; its runs before and after llama.cpp: card writing 88.7 / 90.0-90.9, processor 19.1-19.9 / 19.0-22.5); on the card llama.cpp 4b1a27f's llama-server (-ngl 99, flash attention on, no prompt cache) asked by the SAME client, nonces and warm-up (reading 2,116-2,128, writing 63.5-64.2) — llama-bench reads back to back and never meets the card's clock drop after ~2 s idle (flash attention on: it read 2,367-2,379 and wrote 64.9-65.1; off: read 1,973-1,978, one sample of 884 set aside, and wrote 59.7-60.7); on the processor llama.cpp's CPU-only build in llama-bench, 8 threads (4: reading 51.5-52.2, writing 12.4-14.3). 0 driver events. -->

**Deep into a conversation.** With about 8,000 tokens of conversation already
read, on the processor only, each program timed by its own benchmark tool:

| Model | Writing: SwarmLLM | Writing: llama.cpp | Reading: SwarmLLM | Reading: llama.cpp |
|---|---|---|---|---|
| Llama 3.2 3B | 13.0–13.1 | 7.4–8.1 | 105–106 | 65 |
| Qwen2.5 Coder 7B | 7.9–8.0 | 5.2 | 52–53 | 34 |

That far into a conversation SwarmLLM writes about two-thirds faster than
llama.cpp on the 3B and half as fast again on the 7B, and reads the
conversation about half as fast again.
<!-- measured on: v0.3.340 — timed on main `83fbc78a1` (the code it ships; its processor code is v0.3.339's) in one sitting 2026-12-11 22:33-22:58Z, live node stopped, 10 threads, no card, arms llama.cpp/ours/ours/llama.cpp per model (~/swarmllm-gate/pv546/depth.sh, out depth_340.out): ours `prefill_bench` PROMPT=8000 DECODE=32 (decode 76.9/76.4 and 126.7/125.1 ms a token at ~8,016 positions; prefill 105.6/105.1 and 52.6/51.9 tok/s), llama.cpp `llama-batched-bench` 4b1a27f `-c 8200 -npp 8000 -ntg 32 -npl 1 -t 10 -ngl 0` (S_TG 8.10/7.41 and 5.18/5.24, S_PP 65.37/65.41 and 33.80/33.84). Reading rose from the 12-04 sitting (69-70 and 33-34) with the processor prompt work released between the two; llama.cpp level with it. Evidence: docs/invariants/inference.md § #179 (#546 paragraph). -->
<!-- speeds:end -->
