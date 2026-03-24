# Claude Code Prompt: SWE-Bench Frontier Model Complementarity Analysis

## Project Goal

Analyze per-instance SWE-Bench Verified results across multiple frontier LLMs to compute oracle selection upper bounds, complementarity matrices, and marginal value curves. This analysis will form the core of an academic paper demonstrating that heterogeneous frontier model ensembles can substantially outperform any single model on real-world software engineering tasks.

## Background

The SWE-bench experiments repository (https://github.com/SWE-bench/experiments) contains per-instance evaluation results for dozens of leaderboard submissions on SWE-Bench Verified (500 instances). Each submission folder under `evaluation/verified/` contains:

- `all_preds.jsonl` — model predictions (patches) per instance
- `logs/<instance_id>/report.json` — pass/fail evaluation results per instance
- `metadata.yaml` — model info, scaffold info, submission metadata
- `trajs/` — reasoning traces

The SWE-bench bash-only leaderboard (https://www.swebench.com/verified.html) uses mini-SWE-agent with an identical scaffold across all models, providing the cleanest apples-to-apples comparison. The mini-SWE-agent team also publishes results at https://github.com/SWE-agent/mini-swe-agent.

Additionally, Epoch AI runs standardized evaluations at https://epoch.ai/benchmarks/swe-bench-verified using their own scaffold across multiple frontier models.

## Phase 1: Data Collection

### Step 1: Clone and explore the experiments repo

```bash
git clone https://github.com/SWE-bench/experiments.git
cd experiments
```

List all submission folders under `evaluation/verified/`. For each folder, extract from `metadata.yaml`:
- The model(s) used
- The scaffold/agent framework used
- Whether it's pass@1 or best@k
- The submission date

### Step 2: Identify target submissions

We need submissions that meet ALL of these criteria:
- Evaluated on SWE-Bench **Verified** (500 instances)
- Use a **single frontier model** as the core LLM (not a multi-model system)
- Ideally use the **same scaffold** (mini-SWE-agent preferred, but also collect SWE-agent, OpenHands, Agentless)
- Are **pass@1** submissions (single attempt per instance)

Priority frontier models to find data for:
1. **Anthropic**: Claude Opus 4.5, Claude Opus 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude 3.7 Sonnet
2. **OpenAI**: GPT-5, GPT-5 Mini, GPT-5.2 Codex, GPT-4.1, o3, o4-mini, o1
3. **Google**: Gemini 3 Pro, Gemini 3 Flash, Gemini 2.5 Pro, Gemini 2.5 Flash
4. **Open-source frontier**: DeepSeek-V3, Qwen3-Coder, Llama 4

Also check:
- The mini-SWE-agent repo for bash-only results with per-instance data
- Epoch AI's published evaluation data
- The swebench.com viewer page data (may be accessible via API or JSON)

### Step 3: Extract per-instance solve vectors

For each identified submission, parse the `logs/` directory. Each `<instance_id>/report.json` should contain whether that instance was resolved (tests passed). Build a DataFrame where:

- Rows = instance_ids (e.g., `astropy__astropy-1234`)
- Columns = model submissions (e.g., `claude_opus_4.5_minisweagent`, `gpt5_minisweagent`, etc.)
- Values = boolean (True = resolved, False = not resolved)

If `report.json` is not directly available locally (some logs are on S3), check if `all_preds.jsonl` contains resolution status, or if there's a summary results file.

Handle edge cases:
- Some submissions may skip certain instances (record as NaN, not False)
- Some may use 484 instead of 500 instances
- Normalize to the intersection of instances that ALL target submissions attempted

### Step 4: Supplement with bash-only leaderboard data

The bash-only leaderboard at swebench.com loads data dynamically. Check if:
- There's a JSON API or data file backing the leaderboard
- The mini-SWE-agent repo contains results files
- Epoch AI publishes per-instance data

The bash-only results are the highest-priority dataset because they isolate model capability from scaffold quality.

## Phase 2: Core Analysis

### Analysis 1: Oracle Selection Upper Bound

For every combination of 2, 3, ..., N models:
- Compute the **oracle score** = fraction of instances solved by ANY model in the combination
- Compute the **best single model score** in that combination
- Compute the **oracle lift** = (oracle - best_single) / best_single

Present:
- The oracle upper bound across ALL frontier models
- The oracle for the "big three" (best Claude + best GPT + best Gemini)
- The marginal value curve: how much does adding a 2nd, 3rd, 4th, 5th model improve the oracle?

### Analysis 2: Pairwise Complementarity Matrix

For each pair of models (A, B), compute:
- **A solves, B fails**: count and percentage of instances
- **B solves, A fails**: count and percentage  
- **Both solve**: count
- **Neither solves**: count
- **Jaccard distance**: 1 - (intersection / union) of solved sets
- **Maximum Performance Improvement (MPI)**: following FrugalGPT methodology — percent of A's failures that B solves, and vice versa

Visualize as:
- A heatmap of pairwise MPI values
- A Venn diagram (or UpSet plot) showing overlap for top 3-5 models

### Analysis 3: Problem Characterization

For instances where models disagree (one solves, another fails), characterize:
- Which **repository** the instance comes from (astropy, django, flask, etc.)
- The **difficulty tier** (what fraction of models solve it)
- The **instance creation date** (proxy for whether it's in training data)

Questions to answer:
- Do Claude/GPT/Gemini have complementary strengths by repository?
- Are there "easy for Claude, hard for GPT" problem categories and vice versa?
- Does model diversity help more on hard problems or easy problems?

### Analysis 4: Selection Strategy Comparison

Compare practical selection strategies against the oracle:
- **Random selection**: pick a random model per instance
- **Majority voting**: if we had multiple attempts, what would majority vote achieve? (estimate from the solve matrix)
- **Best-model-always**: always use whichever single model has highest overall score
- **Repository-aware routing**: per-repository, use whichever model performs best on that repo
- **Oracle**: perfect selection

### Analysis 5: Cost-Benefit Analysis

Estimate costs:
- Per-instance API cost for each model (from published pricing or metadata)
- Total cost of running all models on all 500 instances
- Cost of oracle strategy vs. single-model strategy
- Cost per additional problem solved

Frame in terms of engineering economics:
- If an engineer costs $X/hour and each unsolved SWE-bench instance represents Y hours of work, what's the ROI of running multiple models?

### Analysis 6: Scaffold Confound Analysis

If we have results from the same model with different scaffolds:
- Quantify how much variance comes from scaffold vs. model
- Determine whether model complementarity persists when scaffold is held constant vs. when it varies

## Phase 3: Outputs

### Output 1: Data files

Save all intermediate data as:
- `solve_matrix.csv` — the full instance × model boolean matrix
- `model_metadata.csv` — model name, provider, scaffold, date, overall score
- `oracle_analysis.json` — all computed oracle bounds and marginal values
- `complementarity_matrix.csv` — pairwise MPI/Jaccard values

### Output 2: Visualizations

Generate publication-quality plots (matplotlib/seaborn, 300 DPI, PDF format):

1. **Oracle ceiling chart**: Bar chart showing best-single-model score, best-pair oracle, best-triple oracle, all-models oracle. Include error bars if applicable.

2. **Marginal value curve**: Line plot of oracle score vs. number of models (ordered by greedy marginal contribution). Annotate which model is added at each step.

3. **Complementarity heatmap**: Heatmap of pairwise MPI values, clustered by model provider. Use a diverging colormap.

4. **UpSet plot**: For the top 5 models, show the intersection sizes (how many instances are solved by each specific combination). Use the UpSetPlot library.

5. **Per-repository breakdown**: Stacked bar chart showing solve rates by repository for each frontier model family (Anthropic, OpenAI, Google).

6. **Selection strategy comparison**: Bar chart comparing Random, Best-Single, Repo-Routing, Oracle strategies.

7. **Cost-performance Pareto frontier**: Scatter plot of total cost vs. solve rate for various model combinations.

### Output 3: Paper-ready statistics

Compute and format for direct inclusion in a paper:
- "Oracle selection across Claude Opus 4.5, GPT-5, and Gemini 3 Pro achieves X.X%, a Y.Y percentage point improvement over the best individual model (Z.Z%)"
- "Each model uniquely solves N.N% of instances that the other two fail on"
- "The marginal value of a second model is X.X pp; a third model adds Y.Y pp"
- "Repository-aware routing captures Z.Z% of the oracle potential"

### Output 4: Summary report

Generate a markdown report with:
- Executive summary of findings
- All tables and figures
- Methodology description suitable for a paper's methods section
- Limitations (scaffold confounds, pass@1 stochasticity, temporal contamination concerns)

## Technical Notes

- Use Python 3.10+ with pandas, numpy, matplotlib, seaborn
- Install `upsetplot` for UpSet plots: `pip install upsetplot`
- For the experiments repo, logs may be on S3 — check if local report.json files exist first, if not use `python -m analysis.download_logs` with AWS credentials
- The analysis scripts in `experiments/analysis/` may have useful utilities — check `get_results.py` and `download_logs.py`
- SWE-Bench instance IDs follow the format `owner__repo-number` (double underscore)

## What Success Looks Like

The key finding should be a concrete number: "The oracle upper bound across N frontier models on SWE-Bench Verified is X%, which is Y percentage points above the best single model." If Y is large (>5pp), this is a strong result. If Y is small (<2pp), that's also a finding worth reporting — it would mean model complementarity is lower than expected for frontier models.

Either way, this is the first systematic measurement of its kind and fills a gap called out by multiple recent papers.

## Stretch Goals (if core analysis goes smoothly)

1. **Temporal analysis**: Do newer model generations show less complementarity with each other? (Are they converging?)
2. **Difficulty stratification**: Plot oracle lift as a function of problem difficulty (measured by fraction of models that solve it)
3. **Cross-provider vs. within-provider diversity**: Is Claude+GPT+Gemini more complementary than Claude Opus+Sonnet+Haiku?
4. **Comparison to best-of-N from same model**: How does running 3 different models compare to running the best model 3 times? (This requires pass@k data if available)
