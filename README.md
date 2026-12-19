<div align="center">

# 🔍 Opening the Black Box
### The Technological and Algorithmic Evolution of Mechanistic Interpretability, from Feature Visualisation to Circuit Tracing in Large Language Models (2009–2026)

**CM4604 Research Trends · Group 23 · Robert Gordon University**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Captum](https://img.shields.io/badge/Captum-0.9-812CE5)
![Gemma](https://img.shields.io/badge/Gemma--2--2B-4285F4?logo=google&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-6.34-F97316?logo=gradio&logoColor=white)
![Colab](https://img.shields.io/badge/Runs%20on-Free%20Colab%20T4-F9AB00?logo=googlecolab&logoColor=white)

*How did we get from pictures of what a single neuron "sees" (2009) to tracing the hidden reasoning steps inside a large language model (2025)? We reproduce the first and the latest methods, test whether they really explain the model, and compare them.*

</div>

---

## ✨ About the project

Mechanistic interpretability tries to open up a neural network and explain *how* it reaches an answer, not only *what* it answers. Our group studied how the field grew over three eras and rebuilt the key methods from the first and the most recent work.

| Era | Years | Key idea | Landmark work |
|---|---|---|---|
| 1. Seeing what a unit detects | 2009–2018 | Picture what a neuron responds to; saliency and attribution maps | Erhan et al. 2009 · Zeiler & Fergus 2014 · Olah et al. 2017 · Adebayo et al. 2018 |
| 2. From units to circuits | 2018–2022 | Causal tools that find which parts cause a behaviour | Distill circuits 2020 · transformer circuits 2021 · induction heads, superposition 2022 |
| 3. Features and circuit tracing | 2023–2026 | Split an LLM into readable features and trace how they connect | Templeton et al. 2024 · Gemma Scope 2024 · Ameisen et al. 2025 · Lindsey et al. 2025 |

```mermaid
flowchart LR
    A[2009<br/>Activation maximisation] --> B[2014–17<br/>Attribution maps]
    B --> C[2018<br/>Sanity checks]
    C --> D[2020–22<br/>Circuits]
    D --> E[2024<br/>Sparse autoencoders]
    E --> F[2025<br/>Circuit tracing]
```

## 🧪 Prototypes

| | Era | Model | Question | Notebook |
|---|---|---|---|---|
| 🖼️ **Prototype 1** | Historic (2009–2018) | InceptionV1 · AlexNet | Which units and pixels does a vision model use, and can we trust the maps? | [`prototype1/…ipynb`](https://github.com/vimesh630/The-Technological-and-Algorithmic-Evolution-of-Mechanistic-Interpretability-in-LLMs/blob/historical/prototype1/Prototype1_historic_feature_vis_and_attribution.ipynb) on `historical` · [Colab](https://colab.research.google.com/github/vimesh630/The-Technological-and-Algorithmic-Evolution-of-Mechanistic-Interpretability-in-LLMs/blob/historical/prototype1/Prototype1_historic_feature_vis_and_attribution.ipynb) |
| 🧩 **Prototype 2a** | Recent (2024) | Gemma-2-2B + Gemma Scope SAE | Do sparse-autoencoder features mean something, and can they steer the model? | [`Prototype_2a.ipynb`](Prototype_2a.ipynb) · [Colab](https://colab.research.google.com/github/vimesh630/The-Technological-and-Algorithmic-Evolution-of-Mechanistic-Interpretability-in-LLMs/blob/main/Prototype_2a.ipynb) |
| 🔗 **Prototype 2b** | Recent (2025) | Gemma-2-2B + transcoders | Can we trace and edit a hidden reasoning step inside an LLM? | [`Prototype2b.ipynb`](Prototype2b.ipynb) · [README](Prototype2b_README.md) · [Colab](https://colab.research.google.com/github/vimesh630/The-Technological-and-Algorithmic-Evolution-of-Mechanistic-Interpretability-in-LLMs/blob/main/Prototype2b.ipynb) |
| 📊 **Prototype 3 (E4)** | Both | none (reads results) | What can the old and the new methods each answer? | [`Prototype3_E4_comparison.ipynb`](Prototype3_E4_comparison.ipynb) |
| 🚀 **App demo** | Both | All of the above | One Gradio app that runs the methods live | [`App_demo.ipynb`](App_demo.ipynb) · [Colab](https://colab.research.google.com/github/vimesh630/The-Technological-and-Algorithmic-Evolution-of-Mechanistic-Interpretability-in-LLMs/blob/main/App_demo.ipynb) |

<details>
<summary><b>🖼️ Prototype 1: historic methods on vision</b></summary>

- **Part A:** activation maximisation on InceptionV1 (Erhan 2009 → Olah 2017), and why image priors matter (Nguyen 2015)
- **Part B:** saliency, deconvnet, guided backprop, Integrated Gradients and occlusion on AlexNet with Captum
- **Part C:** model-randomisation sanity check (Adebayo et al., 2018), scored with Spearman and SSIM
- **Part D:** on 50 Imagenette images, **E1** deletion test (coarse and fine) and **E2** randomisation check with 95% intervals
- Attribution runs on AlexNet, not InceptionV1, because Captum's deconvnet and guided backprop need `nn.ReLU` modules.
</details>

<details>
<summary><b>🧩 Prototype 2a: sparse-autoencoder features</b> (Templeton et al., 2024; Lieberum et al., 2024)</summary>

- SAE quality: L0, variance explained and loss recovered
- Top features per prompt, labelled with Neuronpedia, with always-on features filtered out
- Steering: add one feature's direction and watch the generated text change
</details>

<details>
<summary><b>🔗 Prototype 2b: circuit tracing</b> (Ameisen et al., 2025; Lindsey et al., 2025)</summary>

- Attribution graph for *"Fact: the capital of the state containing Dallas is"*, with replacement and completeness scores
- Find the hidden **Texas** step, then swap in **California**: *Austin* becomes *Sacramento*
- Size-matched random control, plus a reduced **E3** over 20 prompts
</details>

<details>
<summary><b>📊 Prototype 3: E4 capability comparison</b></summary>

- Builds the comparison table the proposal planned for **E4**, from the results of E1 to E3
- Runs no model and needs no GPU: it reads the numbers printed in the executed notebooks
- Needs the executed notebooks in a Google Drive folder (`MyDrive/RT_final` by default; change `RESULTS_DIR` if yours differs)
- Saved results are in [`outputs_e4/`](outputs_e4)
</details>

<details>
<summary><b>🚀 App demo: six tabs</b></summary>

| Tab | Demo |
|---|---|
| 1 | Attribution maps for any image |
| 2 | Sanity check: randomise layers and see which maps break |
| 3 | Deletion test on one image |
| 4 | Feature visualisation: 2009 style vs 2017 style |
| 5 | Circuit swap on Gemma-2-2B |
| 6 | Saved figures and tables from the executed notebooks |
</details>

## 🌿 Branches

| Branch | What is on it |
|---|---|
| `main` | Everything merged: Prototypes 2a, 2b, 3 and the app |
| `historical` | Prototype 1 (`prototype1/`) with its own README |
| `recent` | Prototypes 2a and 2b |
| `comparison` | Prototype 3 (E4) and its outputs |
| `demo` | The Gradio app |

The commit history of each branch shows how each prototype was built, step by step.

## ⚡ Quick start

1. Open a notebook in **Google Colab** (use the Colab links above)
2. `Runtime → Change runtime type → T4 GPU`
3. `Runtime → Run all`

Each notebook takes about 10 to 15 minutes on a free T4. Figures and tables are written to an `outputs_*` folder, which is not committed because Run all makes it again.

> [!NOTE]
> **Gemma notebooks (2a, 2b, app tab 5):** accept the licence at [huggingface.co/google/gemma-2-2b](https://huggingface.co/google/gemma-2-2b) first. Prototypes 2a and 2b ask you to log in to Hugging Face in the first cells. The app reads a Colab secret called `HF_TOKEN`. Never paste a token into a notebook cell or commit it.
> **App:** set `LOAD_GEMMA = False` to skip tab 5 and save about 8 minutes.

## 🛠️ Built with

[PyTorch](https://pytorch.org) · [Captum](https://captum.ai) · [Lucent](https://github.com/greentfrapp/lucent) · [SAELens](https://github.com/decoderesearch/SAELens) · [circuit-tracer](https://github.com/decoderesearch/circuit-tracer) · [Gemma Scope](https://huggingface.co/google/gemma-scope) · [Neuronpedia](https://www.neuronpedia.org) · [Gradio](https://gradio.app)

## ⚠️ Limitations

- One vision model (AlexNet) for attribution, and Imagenette is only 10 easy classes
- E3 is reduced: 20 prompts that reuse the features traced on the Dallas prompt, not 80 prompts each with its own graph (about 5 minutes per graph on a free T4)
- Prototype 2b borrows its Texas and California feature groups from Neuronpedia's annotated graphs, not our own labelling

## 📚 Key references

Erhan et al. (2009) · Zeiler & Fergus (2014) · Simonyan et al. (2014) · Springenberg et al. (2015) · Nguyen et al. (2015) · Sundararajan et al. (2017) · Olah et al. (2017) · Adebayo et al. (2018) · Petsiuk et al. (2018) · Templeton et al. (2024) · Lieberum et al. (2024) · Hanna et al. (2025) · Ameisen et al. (2025) · Lindsey et al. (2025)

<div align="center">
<sub>Group 23 · CM4604 Research Trends · Robert Gordon University</sub>
</div>
