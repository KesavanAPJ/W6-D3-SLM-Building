# W6-D3 — SLM Building

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KesavanAPJ/W6-D3-SLM-Building/blob/main/slm_building.ipynb)

Build a smaller language model from GPT-2 (124M parameters) that keeps most of its skill.

## Step 1: load the big model

`slm_building.ipynb` loads `gpt2` from Hugging Face and prints its layer count, parameter count and fp32 size.

## How to run

Open the notebook in Google Colab with the badge above and run the cells. Colab already has `transformers` and `torch` installed, and the model downloads inside the Colab session, not to your computer.
