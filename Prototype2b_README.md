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
