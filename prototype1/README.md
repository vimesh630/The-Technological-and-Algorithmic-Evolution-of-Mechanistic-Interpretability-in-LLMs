# Prototype 1 (historic): feature visualisation and attribution, 2009 to 2018

Part of *Opening the Black Box* (CM4604 Research Trends, Group 23).
Notebook: `Prototype1_historic_feature_vis_and_attribution.ipynb`

## What it does

| Part | Papers reproduced | Model and library |
|---|---|---|
| A. Activation maximisation, early to late layers, and why image priors matter | Erhan et al. 2009; Nguyen et al. 2015; Olah et al. 2017 | InceptionV1, Lucent (git `dev` branch) |
| B. Attribution maps: deconvnet, saliency, guided backprop, Integrated Gradients, occlusion | Zeiler and Fergus 2014; Simonyan et al. 2014; Springenberg et al. 2015; Sundararajan et al. 2017 | AlexNet (torchvision), Captum 0.9.0 |
| C. Model-randomisation sanity check, Spearman and SSIM | Adebayo et al. 2018 | AlexNet, Captum |
| D. Proposal experiments on 50 Imagenette images: E1 deletion test (coarse and fine), E2 randomisation with 95% bootstrap intervals | Petsiuk et al. 2018; Adebayo et al. 2018 | AlexNet, Captum |

Attribution runs on AlexNet, not InceptionV1 as the proposal first said, because Captum's deconvnet and guided backprop need `nn.ReLU` modules.

## How to run

1. Open the notebook in Google Colab.
2. Runtime > Change runtime type > **T4 GPU**.
3. Runtime > **Run all**. It takes about 12 to 15 minutes, including a 330 MB Imagenette download.
4. Figures (300 dpi PNG) and CSV tables are written to `outputs_p1/`. That folder is not committed; Run all makes it again.

No Hugging Face login or API key is needed for this prototype.

## Versions

- Lucent: `git+https://github.com/greentfrapp/lucent.git@dev` (fixes the InceptionV1 LRN parameters)
- Captum 0.9.0
- PyTorch and torchvision: the Colab defaults at run time

## History of this notebook

The commit history on this branch follows the real versions of the notebook:
original (15 Dec), fixed (16 Dec, swan image note), final (17 Dec, SSIM and Part D), final v2 (17 Dec, finer E1 test). The executed copy with outputs (Colab T4 run) is added in a later commit.
