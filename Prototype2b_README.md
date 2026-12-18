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
