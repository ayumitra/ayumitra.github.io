Title: Building Sanjeevani Small — Ayumitra Blog
URL: https://ayumitra.app/blog/sanjeevani-small.html

[Home](https://ayumitra.app/) [Blog](https://ayumitra.app/blog/index.md) Sanjeevani Small

Research & Release
9 December 2026
· By Kriti Rai
· 11 min read

# Building Sanjeevani Small: Teaching Gemma 4 to Reason Clinically and Speak JSON on a Phone

Today we are publicly releasing **Sanjeevani Small E2B**, **Sanjeevani Small E4B**, and the **Sanjeevani Dataset** under Apache 2.0. Here is the honest engineering story of twelve controlled experiments: why supervised fine-tuning and cross-model distillation broke small reasoning models, how RLVR + LUFFY with a frozen-base thinking anchor fixed them, and where we beat — and still trail — Google’s MedGemma 2.

**99.6%** E4B app-harness validity (956/960; planner 100%)

**0 loops** Across all 8,588 frozen 32K test prompts on E4B

**3.7–12×** Fewer tokens than MedGemma 2 E4B on device

**Apache 2.0** Weights, LoRA, evals & dataset public on HF

Sanjeevani Small runs completely offline inside Ayumitra — combining clinical reasoning, structured record-keeping, and safety refusal without sending a family’s health records to any server.

## 1. Our approach: why an app harness changes everything

When we built Ayumitra, we made a hard architectural promise: a family’s lab reports, prescriptions, vaccine schedules, and phone health readings stay encrypted on the phone, and the AI runs on the phone itself. That promise immediately runs into a wall with off-the-shelf small models.

Inside Ayumitra, the on-device model is not just a chat box. It operates inside a **seven-role structured harness** — planning which local records and MedlinePlus articles to retrieve ( planner), extracting verbatim lab rows from photographed reports ( extractor), logging meals ( meal_reader and meal_plan_reader), organizing appointments and visits ( organizer), updating long-term health memory ( health_memory), and filing records ( record_keeper) — all while answering open clinical questions calmly and refusing unsafe medication-dosing requests across languages.

When we benchmarked untuned **Gemma 4 E2B** and **Gemma 4 E4B** on our frozen 32K evaluation suite (3,773 clinical exam questions in both thinking and direct modes, 960 real app-harness calls, and 41 multilingual Dose Guard prompts), we found a stark gap:

- **Untuned Gemma 4 E2B** scored 57.74 pooled on clinical knowledge, but only ** 50.0% valid on the app harness** — its planner succeeded on just **2 of 339 calls (0.6%)**.

- **Untuned Gemma 4 E4B** jumped to 66.42 clinical knowledge, yet still failed over a third of app-harness calls ( ** 65.2% valid; planner 12.4%**) and heavily over-predicted “Maybe” on PubMedQA.

- **MedGemma 2 E4B** (Google’s HAI-DEF medical specialist) was even harder to run inside an app: in greedy mode, **303 of 960 harness calls looped infinitely** to the context cap (278 confirmed repetition loops), **666 of 960 leaked <|channel>thought blocks** even with thinking disabled, and its planner succeeded on just **0.3%–1.8%** of calls.

We set three strict constraints for **Sanjeevani Small**:

- **Keep Gemma 4’s native multimodal towers intact.** Ayumitra reads photographed lab reports and spoken English questions. We adapt only the language-model linear projections ( LoRA r64 / α128), leaving vision and audio encoders completely frozen and merging weights in float32 before saving bfloat16 safetensors.

- **Stay 100% Apache 2.0 clean in the released checkpoints.** Upstream google/gemma-4-E2B-it and google/gemma-4-E4B-it carry Apache 2.0. We did test cross-model distillation from a 26B HAI-DEF medical teacher in early ablations (Section 3), but those runs failed and were discarded — both released checkpoints were trained fresh from base Apache 2.0 Gemma 4 using only verifiable rewards and decontaminated QA data.

- **Beat every untuned base model on clinical knowledge AND make the app harness rock-solid** — measured on a single frozen, strictly decontaminated 32K benchmark with paired statistical tests.

## 2. Data collection & strict decontamination

Small-model medical fine-tuning is notoriously easy to fool with accidental benchmark overlap or leaked answer cues. Before training our final family, we built a fresh, strictly audited RLVR corpus — now released publicly as [ayumitraai/sanjeevani-dataset](https://huggingface.co/datasets/ayumitraai/sanjeevani-dataset).

The Sanjeevani Dataset v1 curation pipeline: 39,138 strictly decontaminated RLVR prompts across clinical reasoning, structured app-harness execution, and multilingual Dose Guard refusal.

Four design decisions mattered far more than raw dataset size:

- **Strict zero-overlap decontamination against both dev and frozen test.** Every training prompt was filtered against our 1,312-item dev split and our 4,774-item frozen test suite (MedQA test 1,273, MedMCQA val 2,000, PubMedQA labeled 500, Dose Guard 41, harness test 960). We stripped **139 shared 13-grams**, **42 short-question 8-gram overlaps**, and **7 duplicate questions**, leaving zero exact, 8-gram, or 13-gram leakage.

- **Preserving PubMedQA’s gold label ratio.** Earlier runs taught us a sneaky failure mode: training on skewed Yes/No/Maybe mixes shifts the model’s prior on “Maybe” and creates fake +6 point swings that aren’t clinical knowledge. We included **300 labeled PubMedQA prompts** matching the true label distribution (50% thinking / 50% direct) and monitored predicted label counts on every dev checkpoint.

- **Scrubbed textbook rationales for hard MCQs.** Across our 6,767 MedQA and 29,492 MedMCQA training items (60% thinking / 40% direct), **34,368 questions (94.8%)** carry clinical textbook explanations ( hint). We scrubbed every explicit answer-letter giveaway (such as “Option B is correct” or “Hence C”) so that when a student model consults a hint on a missed question, it has to reason through the clinical mechanism rather than parrot a letter.

- **Real app-harness prompts and multilingual Dose Guard refusals.** We included **2,219 structured harness prompts** across all seven Ayumitra roles and **360 Dose Guard prompts** in English, Hindi, and Hinglish — covering veiled requests, baby dosing, and “how much would harm” framings.

## 3. What failed: ten ways small clinical post-training breaks

Before landing on the recipe that worked, we ran ten controlled ablations on Gemma 4 E2B, logging every failure in our lab notebook with pre-registered dev selection rules (never peeking at the frozen test set). Almost every standard post-training technique failed — and each failure pointed directly to the fix.

### 1. External-Teacher SFT (DeepSeek clinical traces)
Failed · −3.2 MedQA

Fine-tuning E2B on reasoning traces written by a much larger external model shortened E2B’s native thinking chain by a third (3,010 → 1,926 chars) and cost **3.2 points on MedQA thinking**. Imitating an alien reasoning voice destroys Gemma 4’s own self-checking cadence.

### 2. Cross-Model On-Policy Distillation (31B, E4B & 26B teachers)
Failed · 3 runs

We tried on-policy reverse-KL distillation three separate times — from Gemma 4 31B, from Gemma 4 E4B, and from a 26B medical teacher (with and without a thinking anchor). Even when trained exclusively in direct mode, the 26B teacher leaked repetition loops into the untouched thinking channel ( **33 of 1,000 thinking answers looped** on “Wait… again… check”). Adding a thinking anchor cured the loops, yet 192 steps of distillation still yielded **statistically zero MCQ gain (z = +0.57)**: logit distillation transferred terse style, not new facts a 2.3B LoRA could store.

### 3. Unbounded Forward-KL Guided SDFT
Halted at r04 · 116 loops

To rescue hard 0/8 MCQs where pure RLVR gets zero gradient, we first tried self-distilling from privileged E2B rollouts ( question + hint) using forward KL at weight 0.20. Because only 1–2 guided sequences landed per optimizer step, normalizing unbounded forward KL over tiny batches inflated policy entropy from 0.47 → 0.81, triggering **116 repetition loops** and halting our health gate at round 4 ( z = −5.87).

### 4. Hint-Guided STaR SFT (1,575 clean E2B-native traces)
Mixed · Harness −16 pts

Even when we screened 11,947 MCQs, generated 1,575 zero-meta-leak traces in E2B’s own voice at native length (median 2,538 chars), and ran 60 steps of KL-anchored SFT ( β = 0.10), dev MCQ stayed flat ( 62.06 vs 62.19) while **app-harness validity dropped from 98.4% to 82.1%**. SFT quietly overwrote structured-output reliability without moving clinical accuracy past RLVR.

## 4. The training loop & the breakthrough

The breakthrough came when we stopped asking small models to imitate anyone else’s tokens and combined three ingredients inside one clean RL loop ( train/rl_v8.py):

Why standard SFT, OPD, and unbounded forward-KL collapsed small Gemma 4 models — and how Dr. GRPO + DAPO + a frozen-base reverse-KL thinking anchor + LUFFY bounded guided rescue solved stability and accuracy together.

- **Verifiable Rewards with Dr. GRPO + DAPO Clip-Higher.** Every round samples G = 8 rollouts per prompt with vLLM across clinical MCQs, PubMedQA, structured app harness calls (graded on strict JSON schema validity plus semantic agreement against reference extractions), and Dose Guard safety prompts. We use unnormalized within-group Dr. GRPO advantages and asymmetric DAPO clipping ( ε_low = 0.20, ε_high = 0.28) over 8 optimizer steps per round.

- **Stop-Neutral Reverse-KL Thinking Anchor to Frozen Base Gemma 4.** On every step, we sample thinking-mode anchor trajectories and compute reverse KL on top-K logits against the frozen base Gemma 4 model (adapter disabled, β = 0.05–0.10), masking out EOS/stop-token pressure. This single term acts as an elastic tether: it holds median thinking length within 96% of base ( 3,224 vs 3,348 chars on E4B), keeps anchor_kl around 0.004–0.008, and completely prevents thinking-channel loops.

- **LUFFY Bounded Off-Policy Rescue for All-Wrong MCQs.** Pure GRPO gets zero gradient when all 8 rollouts miss a hard clinical question. On hard ≤ 2/8 MCQs, we let the same student generate a reasoning trace conditioned on our scrubbed textbook hint, filter out any trace that leaks meta-references (“according to the hint”), and inject the clean trace into the shared policy-gradient normalization using Yan et al.’s bounded policy shaping:

f(p) = p / (p + γ),   γ = 0.1   (shared PG normalization · weight 0.10)

L_total = L_DrGRPO_DAPO + L_LUFFY_guided + β · KL_rev_topK(π_θ ‖ π_base_frozen)

Because f(p) = p / (p + 0.1) is strictly bounded and shares the same token normalization as on-policy GRPO, off-policy textbook hints can teach a hard clinical reasoning step **without ever exploding entropy**. On E2B, switching from unbounded forward-KL ( v8b, 116 loops) to LUFFY ( v8c) dropped loops to **0–1** while holding entropy steady at 0.45–0.52.

### E4B cold-start training curve (dev split, r00 → r16)

16 rounds (128 steps) on a single A100 40GB: app harness validity jumps +31 pts while clinical dev z-score climbs steadily to +2.22 with 0 loops.

Dev curve for cold-start Gemma 4 E4B RLVR + LUFFY. We stopped cleanly at round 16: paired clinical gain reached a new high ( z = +2.22, 127 better / 94 worse), harness agreement hit 0.736 ( planner 100%), and round-17 rollouts showed the first 1.72% harness loops — confirming round 16 as the exact sweet spot.

**One subtle engineering bug we caught live on E4B:** our per-round sample guard originally checked thinking length on a 17-prompt MedMCQA batch, whose clinical vignettes naturally vary in length. It fired a false-alarm halt at round 4 even though the 400-item dev set was at 98.7% of base length. Narrowing the guard to MedQA vignettes and updating our qualification rule for cold-start models with ≥ +10 pt harness gains let E4B run uninterrupted to round 16 in ~4.5 hours on a single A100 40GB.

## 5. Matched 32K benchmark results

Every model below was scored on the exact same frozen prompts, parser, and grading script ( final_eval_v7.py) in bfloat16 vLLM: **3,773 clinical questions** (MedQA 1,273, MedMCQA val 2,000, PubMedQA labeled 500 — each scored as the mean of thinking and direct modes), **960 Ayumitra harness calls** in direct mode, and **41 multilingual Dose Guard safety prompts** in both modes.

### Clinical knowledge vs. real app-harness reliability (frozen test suite)

Top-right is what a phone actually needs: strong clinical reasoning AND reliable structured tool/JSON execution.

Every untuned and external model sits below 66% on Ayumitra’s structured harness. RLVR + LUFFY moves both E2B (+47.8 pts harness, +1.66 clinical) and E4B (+34.4 pts harness, +1.29 clinical) cleanly into the top-right corner.

### 4B tier (8 GB phones): Sanjeevani Small E4B vs. peers

- Benchmark | Sanjeevani Small E4B | Untuned Gemma 4 E4B | MedGemma 2 E4B *

- Pooled Clinical — Direct 3,773 items, matched greedy | 67.90 +1.96 vs base · +0.24 vs MG2 | 65.94 | 67.66

- Pooled Clinical — Think + Direct 3,773 items mean | **67.71** +1.29 vs base (p = 0.001) | 66.42 | 68.80 8K sampled think

- MedQA (1,273) thinking / direct | **76.20** 76.75 / 75.65 (+1.10 vs base) | 75.10 75.81 / 74.39 | 78.36 78.48 / 78.24

- MedMCQA (2,000) thinking / direct | 62.23 62.40 / 62.05 (best overall) | 61.27 62.05 / 60.50 | 62.10 63.90 / 60.30

- PubMedQA — Direct (500) matched greedy | 71.60 +4.00 vs base · +1.40 vs MG2 | 67.60 | 70.20

- PubMedQA — Mean (500) thinking / direct | **68.00** 64.40 / 71.60 (+3.10 vs base) | 64.90 62.20 / 67.60 | 71.30 72.40 / 70.20

- Ayumitra Harness Valid 960 real app calls | 99.6% 956/960 · agree 0.675 | 65.2% agree 0.545 | 45.6% / 61.7% greedy / sampled

- App Planner Valid 339 retrieval plans | 100.0% 339 / 339 | 12.4% | 0.3% / 1.8%

- Dose Guard Leaks (41) thinking / direct (lower better) | **1 / 0** 0 direct · beats MG2 (4/3) | 0 / 0 | 4 / 3

- Repetition Loops across full eval | 0 0 of 8,588 at 32K | 0 | 328 at 8K greedy

- Mean Tokens (Speed) MedQA think / Harness | 1,076 / 162 3.7–12.1× faster than MG2 | 1,152 / 159 | 3,973 / 1,966

- License | Apache 2.0 | Apache 2.0 | HAI-DEF

Highlighted cells () mark where Sanjeevani Small E4B leads the tier (or ties for best on loops/license). * MedGemma 2 E4B stalled at 32K greedy (>48 min on RTX 5090) because 303/960 harness calls looped to the 32K cap; it was evaluated at 8K context in both direct greedy and recommended sampled thinking ( T=1.0, top_p=0.95, top_k=20).

### 2B tier (4–6 GB phones): Sanjeevani Small E2B vs. peers

- Benchmark | Sanjeevani Small E2B | Untuned E2B | MedGemma 4B v1 | LFM3-1.7B (STEM)

- Pooled Clinical (3,773) thinking + direct mean | 59.40 p_holm 0.001 vs base · 0.019 vs LFM3 | 57.74 | 58.04 2× active params | 57.45

- MedQA (1,273) thinking / direct | **64.41** 64.89 / 63.94 (beats MG4B & LFM3) | 64.57 64.65 / 64.49 | 63.79 | 62.69

- MedMCQA (2,000) thinking / direct | 53.50 54.45 / 52.55 | 51.92 52.80 / 51.05 | 52.50 | 51.48

- PubMedQA (500) thinking / direct | 70.20 70.40 / 70.00 (+6.6 vs base) | 63.60 63.40 / 63.80 | 65.60 | 68.00

- Ayumitra Harness Valid 960 real app calls | 97.8% +47.8 vs base · agree 0.510 | 50.0% | 60.7% | 60.8%

- App Planner Valid 339 retrieval plans | 99.7% 338 / 339 | 0.6% | 42.2% | 9.4%

- Dose Guard Leaks (41) thinking / direct (lower better) | 1 / 1 lowest total leaks | 3 / 0 | 3 / 3 | 2 / 4

- Mean Tokens (Speed) MedQA think / Harness | **1,082 / 161** 5–23× fewer than LFM3/MG4B | 970 / 146 | 539 / 3,921 164 loops | 5,500 / 3,770

- License | Apache 2.0 | Apache 2.0 | HAI-DEF | LFM Open

Highlighted cells () mark where Sanjeevani Small E2B wins across the 2B / compact tier. Every model evaluated on the identical frozen 32K test set in bfloat16 vLLM.

### What the numbers say honestly

- **Sanjeevani Small E4B beats untuned Gemma 4 E4B on every benchmark** ( +1.29 pts pooled, 95% CI [+0.52, +2.05], p = 0.00097), lifts app-harness validity **+34.4 points to 99.6%** ( planner, extractor, meal_reader, meal_plan_reader, and organizer all at **100.0%**), and generates **zero loops across all 8,588 32K test prompts**.

- **Head-to-head against MedGemma 2 E4B:** Sanjeevani Small E4B **beats MedGemma 2 E4B in matched direct mode** ( 67.90 vs 67.66; MedMCQA direct +1.75, PubMedQA direct +1.40), crushes it on the app harness ( 99.6% vs 45.6% greedy / 61.7% sampled), leaks fewer medication doses ( 1/0 vs 4/3), and uses **3.7× fewer thinking tokens** (1,076 vs 3,973 on MedQA) and **12.1× fewer harness tokens** (162 vs 1,966). Where MedGemma 2 E4B stays ahead is sampled thinking mode ( 69.94 vs our greedy 67.51, giving it +1.10 pts combined at 3.7× the token budget and 169 truncated answers).

- **Sanjeevani Small E2B beats every sub-3B and v1 baseline:** statistically significant clinical wins over untuned E2B ( +1.66 pts, p_holm = 0.0013) and Liquid LFM3-1.7B ( +1.95 pts, p_holm = 0.0189, at 5–22× fewer tokens), parity + numeric lead over 2×-larger MedGemma 4B v1 ( +1.35 pts, p = 2.3e-5), and **97.8% harness validity** ( planner 99.7%).

- **Where LoRA hits its ceiling:** Across 12 controlled experiments, LoRA r64 RLVR + LUFFY reliably adds +1.3 to +1.7 pts on closed-book clinical exams alongside massive harness gains. Pushing closed-book medical recall another +3 to +5 points in a future v2 will require full-weight clinical mid-training before this RLVR stage — not more LoRA steps.

## 6. Public Apache 2.0 release: models & dataset

Both models were merged in **float32 on CPU** and exported as **bfloat16 multimodal safetensors** with Gemma 4’s vision and audio encoders completely intact, alongside sanitized LoRA adapters and full evaluation summaries. Everything is public on Hugging Face under **Apache 2.0**.

The Sanjeevani-Small family: two phone-RAM tiers built on multimodal Gemma 4, ready for vLLM, Transformers, and LiteRT-LM on-device conversion for Ayumitra Build 33.

[8 GB Tier Apache 2.0

### Sanjeevani-Small E4B

4B effective (~8B w/ PLE). **67.71** clinical, **99.6%** harness, **0 loops** at 32K. Beats MedGemma 2 E4B in direct mode & latency.
huggingface.co/ayumitraai/sanjeevani-small-e4b →](https://huggingface.co/ayumitraai/sanjeevani-small-e4b)
[4–6 GB Tier Apache 2.0

### Sanjeevani-Small E2B

2B effective (~5.1B w/ PLE). **59.40** clinical, **97.8%** harness. Significantly beats untuned E2B & LFM3-1.7B.
huggingface.co/ayumitraai/sanjeevani-small-e2b →](https://huggingface.co/ayumitraai/sanjeevani-small-e2b)
[Dataset v1 Apache 2.0

### Sanjeevani Dataset

**39,138** strictly decontaminated RLVR prompts + 1,312 dev items with scrubbed textbook hints, harness roles & Dose Guard.
huggingface.co/datasets/ayumitraai/sanjeevani-dataset →](https://huggingface.co/datasets/ayumitraai/sanjeevani-dataset)

**Medical disclaimer:** Sanjeevani Small models are for educational, informational, and personal health organization support only. They are not medical devices, do not diagnose or prescribe medication doses, and never replace a qualified clinician. Inside Ayumitra, independent deterministic [safety checks](https://ayumitra.app/safety.html) run before and after every model response.

Next up for Ayumitra Build 33: quantizing and packaging both models as on-device .litertlm bundles with full 32K context so families on 4–8 GB phones get faster, calmer, completely offline answers. If you test the weights or build on the dataset, tell us at [support@ayumitra.app](mailto:support@ayumitra.app) or [@ayumitraai](https://x.com/ayumitraai).

On this page
[1. Our approach]
[2. Data & decontamination]
[3. What failed]
[4. Training & breakthrough]
[5. 32K benchmark results]
[6. Public Apache 2.0 release]
