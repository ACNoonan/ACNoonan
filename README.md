# Adam Noonan

I work on calibrated uncertainty: when a model says 85%, does 85% happen?

## Research

**[The Exceedance Design Effect](https://arxiv.org/abs/2608.21262)** · [code and Lean proofs](https://github.com/ACNoonan/exceedance-design-effect)\
A dataset does not have one effective sample size. In our document experiment, the same 1,000 rows carried about 217 independent observations' worth of information at the median, and about 621 at the 95th percentile. The number of rows is a property of the dataset. The effective sample size belongs to the analysis.

**[Task-Conditional Skill Attribution](https://doi.org/10.5281/zenodo.25642555)** · [code and rollouts](https://github.com/ACNoonan/task-conditional-skill-attribution)\
Agent skills are task-conditional, so averaging across tasks breaks both noise bounds and skill rankings. Across 36,480 rollouts and four model families, real diagnostic skills beat token-matched irrelevant rules by 22–31 points, while irrelevant text shifts abstention in opposite directions across labs. A free per-task noise plug-in removes the 2–4× over-subtraction in ASSAY's bound and recovers cross-lab skill transfer.

**[SureStop](https://github.com/ACNoonan/surestop)** · `pip install surestop`\
Stop bad training runs early, with a conformal bound on how often you stop a good one. Measured on 400 LoRA fine-tuning runs under a pre-registered protocol. Ships as an Optuna pruner in OptunaHub.

**[Mondrian Decomp 1](https://github.com/ACNoonan/mondrian-decomp-1)** · [series](https://adamnoonan.xyz/art/mondrian-decomp/) · [weights](https://huggingface.co/adamcnoonan/mondrian-decomp-1-lora)\
75 paintings, each a p5.js sketch written by an open model and chosen by hand from thousands of generations. Every sketch re-renders its painting pixel for pixel.

**[Soothsayer](https://github.com/ACNoonan/soothsayer)**\
You pick the coverage level, and the oracle returns the price band that empirically delivers it. Validated on 12 years of weekend gaps across 10 tickers.

## Systems

- **[scryer](https://github.com/ACNoonan/scryer)** · Rust data platform that writes versioned, deduplicated Parquet for market research.
- **[solana-dlmm-meteora](https://github.com/ACNoonan/solana-dlmm-meteora)** · Pure-Rust swap math for Meteora's DLMM, with no RPC.
- **[restate-elixir](https://github.com/ACNoonan/restate-elixir)** · Elixir SDK for Restate. Passes all 202 official conformance tests.

Director of Data & AI at Digital Locke · [adamnoonan.xyz](https://adamnoonan.xyz) · [ORCID](https://orcid.org/0009-0000-7506-6395) · [LinkedIn](https://linkedin.com/in/adam-noonan/)
