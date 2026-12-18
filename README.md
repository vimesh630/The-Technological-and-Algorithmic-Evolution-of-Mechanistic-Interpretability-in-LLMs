<div align="center">

# 🔍 Opening the Black Box
### Interpretability from 2009 to 2025: from pixel attributions to circuit tracing

**CM4604 Research Trends · Group 23**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Captum](https://img.shields.io/badge/Captum-0.9-812CE5)
![Gemma](https://img.shields.io/badge/Gemma--2--2B-4285F4?logo=google&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-6.34-F97316?logo=gradio&logoColor=white)
![Colab](https://img.shields.io/badge/Runs%20on-Free%20Colab%20T4-F9AB00?logo=googlecolab&logoColor=white)

*We reproduce key interpretability methods from 15 years of research, test whether they actually explain the model, and put them all in one live demo app.*

</div>

---

## ✨ Overview

| | Era | Model | Question |
|---|---|---|---|
| 🖼️ **Prototype 1** | Historic (2009–2018) | AlexNet · InceptionV1 | Which pixels and units does a vision model use, and can we trust the maps? |
| 🧩 **Prototype 2a** | Recent (2024) | Gemma-2-2B + Gemma Scope SAE | Do sparse-autoencoder features mean something, and can they steer the model? |
| 🔗 **Prototype 2b** | Recent (2025) | Gemma-2-2B + transcoders | Can we trace and edit the hidden reasoning step inside an LLM? |
| 🚀 **App demo** | Both | All of the above | One Gradio app that runs everything live |

```mermaid
flowchart LR
    A[2009<br/>Activation maximisation] --> B[2014–17<br/>Attribution maps]
    B --> C[2018<br/>Sanity checks]
    C --> D[2024<br/>Sparse autoencoders]
    D --> E[2025<br/>Circuit tracing]
```

## 📂 Repository

```
├── Prototype1_final_v2.ipynb    # Activation max · attribution · sanity check · E1 & E2
├── Prototype2a_final.ipynb      # SAE quality · feature labels · steering
├── Prototype2b_final_v2.ipynb   # Attribution graph · Texas→California swap · E3
└── App_demo.ipynb               # Gradio app joining all prototypes
```

## 🧪 What's inside

<details>
<summary><b>🖼️ Prototype 1: Historic methods on vision</b></summary>

- **Part A:** Activation maximisation on InceptionV1 (Erhan 2009 → Olah 2017), and why image priors matter
- **Part B:** Saliency, Deconvnet, Guided Backprop, Integrated Gradients and Occlusion on AlexNet (Captum)
- **Part C:** Model-randomisation sanity check (Adebayo et al., 2018), using Spearman and SSIM
- **Part D:** **E1** deletion test and **E2** SSIM sanity check on Imagenette images
</details>

<details>
<summary><b>🧩 Prototype 2a: Sparse-autoencoder features</b></summary>

- SAE quality: L0, variance explained, loss recovered
- Top features per token, labelled with Neuronpedia
- "Golden Gate"-style steering with a single feature
</details>

<details>
<summary><b>🔗 Prototype 2b: Circuit tracing</b></summary>

- Attribution graph for *"Fact: the capital of the state containing Dallas is"*
- Find the hidden **Texas** step, then swap in **California** → *Austin* becomes *Sacramento*
- Size-matched random control, plus a reduced **E3** across about 20 prompts
</details>

## 🚀 Live demo app

| Tab | Demo |
|---|---|
| 1 | Attribution maps for any image (upload, webcam or examples) |
| 2 | Sanity check: randomise layers and watch which maps break |
| 3 | Deletion test on one image |
| 4 | Feature visualisation: 2009-style vs 2017-style |
| 5 | Circuit swap on Gemma-2-2B |
| 6 | Saved figures and tables from the executed notebooks |

## ⚡ Quick start

1. Open any notebook in **Google Colab**
2. `Runtime → Change runtime type → T4 GPU`
3. `Runtime → Run all`

> [!NOTE]
> **Gemma notebooks:** accept the licence at [huggingface.co/google/gemma-2-2b](https://huggingface.co/google/gemma-2-2b) and add a Colab secret called `HF_TOKEN`.
> **App:** takes about 3 min without Gemma and 8–12 min with it. Set `LOAD_GEMMA = False` to skip tab 5.

## 🛠️ Built with

[PyTorch](https://pytorch.org) · [Captum](https://captum.ai) · [Lucent](https://github.com/greentfrapp/lucent) · [SAELens](https://github.com/jbloomAus/SAELens) · [circuit-tracer](https://github.com/decoderesearch/circuit-tracer) · [Gemma Scope](https://huggingface.co/google/gemma-scope) · [Neuronpedia](https://www.neuronpedia.org) · [Gradio](https://gradio.app)

## 👥 Team

| Member | Contribution |
|---|---|
| **Member 1** | Prototype 1: setup, activation maximisation, attribution maps |
| **Member 2** | Prototype 1: sanity check (Part C), E2 and write-up |
| **Member 3** | Prototype 1: Imagenette pipeline and E1 deletion test |
| **Member 4** | Prototype 2a (SAE features) and the Gradio demo app |
| **Member 5** | Prototype 2b: circuit tracing and E3 swap test |

## 📚 Key references

Erhan et al. (2009) · Zeiler & Fergus (2014) · Simonyan et al. (2014) · Springenberg et al. (2015) · Sundararajan et al. (2017) · Olah et al. (2017) · Adebayo et al. (2018) · Petsiuk et al. (2018) · Templeton et al. (2024) · Lieberum et al. (2024) · Ameisen et al. (2025) · Lindsey et al. (2025)

<div align="center">
<sub>Made with ☕ by Group 23 · CM4604 Research Trends</sub>
</div>
