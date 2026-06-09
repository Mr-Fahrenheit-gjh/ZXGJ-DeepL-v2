# ZXGJ-DeepL-v2

This is a clean restart of the 688981 A-share 5-minute machine-learning signal project.

## Project Goal

The first version became too broad: feature engineering, label design, neural networks, ensemble models, threshold rules, and T+0 backtesting were all changing at the same time.

This version keeps the scope narrow:

1. Reuse the existing feature engineering.
2. Rebuild labels in a controlled way.
3. Train simple baselines before neural networks.
4. Prove whether a signal exists before optimizing trading rules.

## Current Files

- `feature_engineering.py`: copied from the previous project.
- `project_paths.py`: copied from the previous project for stable path handling.
- `requirements.txt`: copied from the previous project.
- `data/`: place market data here or keep using the old parquet path during early experiments.
- `outputs/`: new experimental outputs only.
- `notebooks/`: exploratory notebooks.
- `docs/`: research notes and experiment records.

## New Main Line

The new project should answer these questions in order:

1. Can the label definition produce a meaningful and tradeable target?
2. Can logistic regression or random forest predict the label above random?
3. Does LSTM improve over simple baselines?
4. Do high-probability buckets show better net return?
5. Only after the signal is stable, does T+0 backtesting add value?

## Rules

- Do not tune thresholds on the test set.
- Do not add complex models before baseline diagnostics pass.
- Do not judge the model only by backtest return.
- Keep buy and sell signals separate until both are proven stable.
