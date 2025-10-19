# Synthetic E‑Commerce Transactions (Berlin Area)

This repository contains the working notebook and documentation for a synthetic e‑commerce transactions dataset used for modeling and analysis.

## What’s inside

- `notebooks/AI_FAS.ipynb` — starter notebook to explore the dataset and validate rules.
- `../data/..` — dataset is provided in this path

## Quick start

1. Create a virtual environment and install dependencies:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
   pip install -U pip
   pip install pandas pyarrow jupyter matplotlib
   ```
2. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
3. Open `notebooks/AI_FAS.ipynb` and run the cells.

## Data files

- Preferred working file: `data/synthetic_transactions.csv`
- Optional presentation file: `data/synthetic_transactions.xlsx`

> The dataset spans 2024‑10‑01 to 2025‑09‑30, includes basket structure (`order_id`, `basket_size`), campaign flags, discounts, and aligns with the documented rules in the project appendix.

## Repo usage

- Keep source notebooks under `notebooks/`.
- Keep raw/generated data under `data/` (excluded from commits in larger projects).
- For collaboration, consider converting notebooks to `.py` (e.g., with Jupytext) and pinning packages with `requirements.txt`.
