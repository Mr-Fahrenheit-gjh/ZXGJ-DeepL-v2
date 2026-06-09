# Project Restart Plan

## Phase 1: Signal Definition

Freeze one label definition at a time and generate diagnostics:

- positive rate
- average future return by label
- buy/sell label balance
- intraday distribution
- sensitivity to horizon, take-profit, stop-loss, and cost

## Phase 2: Baseline Models

Train simple models first:

- logistic regression
- random forest

Required outputs:

- valid/test AUC
- probability bucket table
- top 5% and top 2% signal diagnostics
- feature importance

## Phase 3: LSTM Reproduction

Only after baselines are stable, reproduce the best previous LSTM setting.

Start from the old high-AUC experiment:

- `sequence_mode_compare/lb32_h3_intraday_only`

The goal is not to maximize AUC once, but to reproduce the result under a clean pipeline.

## Phase 4: Trading Rule Check

Backtesting is only a downstream check.

Run:

- buy only
- sell only
- both

Use validation-set thresholds only. Report test-set results without retuning.
