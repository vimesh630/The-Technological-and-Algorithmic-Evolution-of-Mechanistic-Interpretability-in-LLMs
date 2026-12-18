# Prototype 2b (recent): circuit tracing in Gemma-2-2B

Part of *Opening the Black Box* (CM4604 Research Trends, Group 23).
Notebook: `Prototype2b.ipynb`

## What it does

Reproduces **circuit tracing** (Ameisen et al., 2025) and the two-hop reasoning case study from
**On the Biology of a Large Language Model** (Lindsey et al., 2025), using the open
`circuit-tracer` library (Hanna et al., 2025) with Gemma Scope transcoders on Gemma-2-2B.

| Section | What it does | Papers reproduced |
|---|---|---|
| 1. Attribution graph | Builds the graph for "Fact: the capital of the state containing Dallas is" and scores how much of it features explain (replacement and completeness scores) | Ameisen et al. 2025 |
| 2. Graph viewer | Opens the interactive viewer to find the hidden "Texas" step between " Dallas" and " Austin" | Lindsey et al. 2025 |
| 3. Interventions | Suppresses the Texas features, swaps in California features, and compares with a size-matched random control | Lindsey et al. 2025 |
| 4. E3 (reduced) | Repeats the swap on 20 prompts and reports the flip rate and the change in logit difference, with 95% intervals | Proposal experiment E3 |

Based on the library's official notebooks `demos/attribute_demo.ipynb` and
`demos/circuit_tracing_tutorial.ipynb`.

## How to run

1. Accept the Gemma licence at https://huggingface.co/google/gemma-2-2b and have a Hugging Face read token ready.
2. Open the notebook in Google Colab.
3. Runtime > Change runtime type > **T4 GPU**.
4. Runtime > **Run all**, and log in to Hugging Face when the first cell asks.
5. Results are written to `outputs_p2b/`. That folder is not committed; Run all makes it again.

Run all takes about 12 to 15 minutes on a free T4: loading the model about 3 to 5 minutes, the
attribution graph about 5 minutes, and the E3 cell about 1 to 3 minutes. If time is short, cells 4
and 6 (the graph) can be skipped; sections 3 and 4 do not need them.

The interactive viewer (cell 6) is not saved in the notebook, because it made the file 78 MB. To get
a graph picture for the report, take a screenshot of the viewer and save it as
`outputs_p2b/2_attribution_graph.png`, or use the static figure cell 11 draws.

## Results (Colab T4 run)

**1. Attribution graph.** The Dallas prompt (11 tokens) has 9,160 active features, about 833 per
token; 8,192 were kept in the graph. Replacement score **0.717**, completeness score **0.925**
(`1_graph_scores.csv`).

**3. Interventions on the Dallas prompt** (`3_interventions.*`):

| Experiment | Top answer | P(Austin) | P(Sacramento) |
|---|---|---|---|
| Baseline | Austin | 0.423 | 0.005 |
| Texas features x 0 (ablate) | Austin | 0.169 | 0.038 |
| Texas features x -2 | "the" | 0.000 | 0.032 |
| Texas x -2, California x +2 (swap) | **Sacramento** | 0.000 | 0.366 |
| Control: size-matched features x -2 | Austin | 0.414 | 0.002 |

Suppressing the Texas features removes " Austin", and swapping in California features makes the
model answer " Sacramento". The size-matched control barely changes the answer, so the effect is
specific to the Texas features.

**4. E3, reduced** (`4_E3_*`): 20 prompts kept (2 Lubbock prompts dropped because the model did not
answer " Austin").

| Condition | Flips to Sacramento | Flip rate (exact 95% CI) |
|---|---|---|
| Swap (Texas x -2, California x +2) | 20/20 | 1.00 (0.83 to 1.00) |
| Control (size-matched x -2) | 0/20 | 0.00 (0.00 to 0.17) |

The proposal's metric, the change in logit(Austin) - logit(Sacramento): mean -10.33 for the Texas
features against +0.13 for the control, a paired difference of -10.46 (bootstrap 95% CI -12.42 to
-8.71). The Texas features gave the bigger drop on 20/20 prompts (Wilcoxon p < 0.001). The fall in
P(Austin) was 0.325 for the swap and 0.007 for the control (paired Wilcoxon p = 1.9e-06).

## Versions and memory fixes

- circuit-tracer: `https://github.com/decoderesearch/circuit-tracer`, pinned to commit
  `61bb62fea3e1af47cb1a723a12057199ab1e7063`
- Model: `google/gemma-2-2b` in bfloat16, with Gemma Scope transcoders
- PyTorch, transformers and transformer-lens: the Colab defaults at run time

Free Colab has about 12 GB of system RAM and a 15 GB T4, which the first version of the notebook ran
out of. Two fixes (15 Dec) make it fit:

1. The Hugging Face weights are loaded once, the TransformerLens model is built from them, and the
   Hugging Face copy is deleted before the model moves to the GPU. Peak system RAM is about 6 GB.
2. transformer-lens 3.x copies every weight to float32 while loading (about 10.5 GB). The notebook
   skips that copy when no weight processing is asked for, which leaves the weights unchanged. Peak
   GPU use is about 6.5 GB while loading, and about 8.5 GB while running.

bfloat16 is kept on purpose: float16 uses the same memory, and Gemma-2 can overflow in float16.

## Output files (`outputs_p2b/`)

| File | Contents |
|---|---|
| `dallas_austin_graph.pt` | The full attribution graph |
| `1_graph_scores.csv` | Active features, features per token, replacement and completeness scores |
| `2_attribution_graph_static.png` | Static picture of the pruned graph, Texas features in red |
| `3_interventions.*` | Intervention table and bar chart for the Dallas prompt |
| `4_E3_logit_difference.csv` | The proposal's E3 metric with bootstrap CI and Wilcoxon test |
| `4_E3_summary.csv`, `4_E3_prompts.csv`, `4_E3_flip_rate.png` | Flip rates, per-prompt results and figure |

## Limitations

- **Smaller E3 than planned.** The proposal planned 80 prompts, each with its own graph. One graph
  takes about 5 minutes on a free T4, so this version uses 20 prompts and reuses the Dallas and
  Oakland features, moved to each prompt's city position.
- **Borrowed labels.** The Texas and California feature groups come from Neuronpedia's annotated
  graphs (the library's official tutorial), not from our own labelling.
- **Narrow test.** The prompts are close rewordings of one fact, interventions freeze attention by
  default, and Gemma-2-2B is one small model.
