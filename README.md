# Adam Noonan

Basically, I figure out what data is actually worth. It's usually less than the row count.

## Research

**[The Exceedance Design Effect](https://arxiv.org/abs/2608.21262)** · [Zenodo v12](https://doi.org/10.5281/zenodo.21595640) · [code and Lean proofs](https://github.com/ACNoonan/exceedance-design-effect) · 3 citations\
A dataset does not have one effective sample size. In our document experiment, the same 1,000 rows carried about 217 independent observations' worth of information at the median, and about 621 at the 95th percentile. The number of rows is a property of the dataset. The effective sample size belongs to the analysis.

**[Task-Conditional Skill Attribution](https://doi.org/10.5281/zenodo.25642555)** · [code and rollouts](https://github.com/ACNoonan/task-conditional-skill-attribution)\
Agent skills are task-conditional, so averaging across tasks breaks both noise bounds and skill rankings. Across 36,480 rollouts and four model families, real diagnostic skills beat token-matched irrelevant rules by 22–31 points, while irrelevant text shifts abstention in opposite directions across labs. A free per-task noise plug-in removes the 2–4× over-subtraction in ASSAY's bound and recovers cross-lab skill transfer.

**[Clustered Batches Cost Training Steps](https://doi.org/10.5281/zenodo.25130593)** · [verification package](https://github.com/ACNoonan/clustered-batches)\
Measures the Kish design effect directly on language-model SGD gradients across correlated chunks, documents, and rollouts. Clustered 8×8 and 4×16 batches cost 16% and 35% more steps in a 16M GPT and land inside pre-registered bands (23–28% and 49–60%) in a 124M model; GRPO prompt rollouts show near-zero gradient correlation (DEFF 1.005), whereas on-policy distillation restores it (1.213–2.00).

**[Clustered batches cost training steps](https://doi.org/10.5281/zenodo.25130593)** · [code and run outputs](https://github.com/ACNoonan/clustered-batches)\
A batch's gradient noise shrinks like 1/B only if its examples are independent, and chunks of one document are not. Measured on the gradients themselves, two chunks of a Wikipedia article correlate at about 0.055 late in training of a 16M GPT. A batch of 64 built as 8 articles × 8 chunks then needs 16% more steps to a target loss than a shuffled batch, and in a 124M model the cost landed inside bands written before the run (23–28% more steps). In GRPO on one 0.5B model the effect is absent, and on-policy distillation brings it back.

## Systems

- **[surestop](https://github.com/ACNoonan/surestop)** (`pip install surestop`) · Conformal early-stopping guard for training runs, measured on 400 LoRA runs and shipped as an OptunaHub pruner.
- **[scryer](https://github.com/ACNoonan/scryer)** · Rust data platform that writes versioned, deduplicated Parquet for market research.
- **[solana-dlmm-meteora](https://github.com/ACNoonan/solana-dlmm-meteora)** · Pure-Rust swap math for Meteora's DLMM, with no RPC.
- **[restate-elixir](https://github.com/ACNoonan/restate-elixir)** · Elixir SDK for Restate. Passes all 202 official conformance tests.

## Art

**[Mondrian Decomp 1](https://github.com/ACNoonan/mondrian-decomp-1)** · [series](https://adamnoonan.xyz/art/mondrian-decomp/) · [weights](https://huggingface.co/adamcnoonan/mondrian-decomp-1-lora)\
75 paintings, each a p5.js sketch written by an open model and chosen by hand from thousands of generations. Every sketch re-renders its painting pixel for pixel.

Director of Data & AI at Digital Locke · [adamnoonan.xyz](https://adamnoonan.xyz) · [ORCID](https://orcid.org/0009-0000-7506-6395) · [LinkedIn](https://linkedin.com/in/adam-noonan/)
