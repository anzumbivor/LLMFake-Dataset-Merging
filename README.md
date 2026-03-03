# LLMFake – Dataset Merging Script

This repository provides a simple Python script and Colab workflow to merge all CSV files from the LLMFake data folders into a single, analysis-ready CSV with consistent metadata.

First, download the LLMFake repositories (e.g., from `(https://github.com/llm-misinformation/llm-misinformation)`) and store them in Google Drive.

## Folder structure

The code expects a directory layout like:

```text
LLMFake/
├── chatgpt_3.5_generation/
│   ├── coaid/
│   │   ├── *.csv
│   ├── gossipcop/
│   │   ├── *.csv
│   ├── politifact/
│       ├── *.csv
├── llama2_7b_generation/
│   ├── coaid/
│   ├── gossipcop/
│   ├── politifact/
├── llama2_13b_generation/
│   ├── coaid/
│   ├── gossipcop/
│   ├── politifact/
├── llama2_70b_generation/
│   ├── coaid/
│   ├── gossipcop/
│   ├── politifact/
└── ...
```

All `.csv` files under these subfolders are loaded and concatenated.

## What the script does

- Recursively finds all CSV files under the `LLMFake` root.
- Infers the **source dataset** from the path (`coaid`, `gossipcop`, `politifact`).
- Tracks the **generation model folder** (e.g., `chatgpt_3.5_generation`, `llama2_7b_generation`).
- Merges all CSVs into a single DataFrame.
- Adds a `human_label` column derived from the numeric `label` column:
  - `label == 0` → `Human_Real`
  - `label == 1` → `Human_Fake`
- Keeps only the relevant columns:
  - `news_text`
  - `human_label`
  - `label`
  - `source`
  - `synthetic_misinformation`
  - `model_folder`
- Saves the final merged dataset as a single CSV.
