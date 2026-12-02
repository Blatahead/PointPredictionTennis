# Lartigue_Ringot_Halmaert_Biron · Why do servers lose break points?

Predicting point outcomes in Grand Slam singles from the pre-point match state (ESILV A4, Machine Learning 2026-2027).

## Contents
```
requirements.txt                 pinned versions (Python 3.14.7)
notebooks/
  Week1_definition_and_exploration.ipynb
  Week2_preparation_and_baseline.ipynb   (writes data/processed/points_features.parquet)
  Week3_models_and_experiments.ipynb
  Week4_final_evaluation.ipynb
report/
  Report_Lartigue_Ringot_Halmaert_Biron.pdf
  figures/                       PNG (report) and interactive HTML versions of every figure
ai-governance/
  CONTRIBUTIONS.md  PROMPT_LOG.md  AI_AUDIT.md
```

## Reproduce
1. `pip install -r requirements.txt`
2. Get the data (not included: about 900 MB, licence CC BY-NC-SA 4.0), from the project folder:
   `git clone --depth 1 https://github.com/Aneeshers/tennis-sackmann-archive.git data/raw/tennis-sackmann-archive`
   (results in the report were produced with commit 8373358).
3. Run the notebooks in order (Week 1 to Week 4) from the `notebooks/` folder. All paths are relative and all random
   seeds are fixed (42). Week 3 takes about one hour on a 6-core laptop; the others take a few minutes each.

## Use of AI
An AI coding assistant (Claude, Anthropic) was used to draft parts of texts and code; see `ai-governance/`.
