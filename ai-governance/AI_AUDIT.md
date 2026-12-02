# AI_AUDIT.md: flaws caught in AI outputs

**Tool audited.** Claude (Anthropic), used through Claude Code to draft notebook code, run experiments and draft
text. Session of 25-26 November 2026.

**Scope.** Every entry below happened in this project and is reproducible from the notebooks or from the session
history. Nothing is invented. Entries A1-A18 are flaws produced by the AI assistant. Entries S1-S2 were found in the
Week 1 specification draft; whether that draft was written with an AI tool must be confirmed by the team before
submission.

**Module owners (proposed, to confirm by the team, see `CONTRIBUTIONS.md`).**
M1 data and leakage · M2 baseline and protocol · M3 models, selection, tuning · M4 out-of-course model, break
points, final evaluation (M3 and M4 owned jointly by LARTIGUE Alexandre and HALMAERT Loïs). The brief requires at least one entry per student: each owner must check, and if needed
rewrite, the entries of their module.

---

## Summary

| # | Module | Flaw | Severity | Verified fix |
|---|---|---|---|---|
| S2 | M1 | Post-point score used as "pre-point" feature (target leakage) | critical | pre-point state rebuilt; leak test 99.27% |
| A1 | M1 | Missing game/set counters silently filled with 0 in 8 files | high | rebuild from point sequence; 99.994% agreement |
| A2 | M1 | Data-quality filter deleted 8,437 of 10,508 matches | high | filter restricted to the same set; 15 matches removed |
| A3 | M1 | Rankings join: read-only array crash and unverified name rule | medium | copy fixed; rule replayed on 13,554 known players |
| A4 | M2 | Interpretation written before the numbers: three false claims | high | text rewritten from computed tables |
| A5 | M2 | Misleading figures (numeric axis on categories, bar axis from 50%) | medium | categorical axis; dot plot |
| A6 | M3 | L1 feature selection written with a deprecated API (risk of silent L2) | high | behaviour checked, new syntax |
| A7 | M3 | Solver choice made a run last 14+ hours with nothing saved | medium | `liblinear`, cell-by-cell saving |
| A8 | M3 | Tiebreak consistency check gave a false alarm (21,145 rows) | low | check corrected |
| A9 | M4 | Figure labels truncated in all horizontal charts | low | automatic margins |
| A10 | M4 | Refactor into notebooks broke execution order (`NameError`) | low | cell order fixed |
| A11 | M4 | Tooling: encoding crash, ineffective fix | low | UTF-8 output files |
| A12 | M2 | Week 2 figures hard to read without the notebook (missing legends, unclear text labels) | low | legends added, labels rewritten (human review) |
| A13 | M4 | MLP early stopping monitors accuracy, which stays at the trivial level; stopping epoch set by noise | medium | measured on the same folds: CV log-loss 0.66270 vs 0.66235 (fixed 5-10 epochs); notebook cell to update |
| A14 | M3 / M4 | "Gaps within one CV standard deviation" uses the unpaired SD; paired SD is 13-26 times smaller | medium | paired differences computed; wording to correct |
| A15 | M3 | Features selected on the whole CV subsample, then used inside CV | low | measured effect nil (0.66204 vs 0.66203) |
| A16 | M3 / M4 | Text not tied to the code (RF "default leaves", hard-coded model descriptions, error analysis on a non-final model) | low | wording to correct |
| A17 | M4 | False claim in the Week 4 summary and the report: "two largest coefficients" ignored the draw coefficient (-0.112) | medium | text rewritten from the printed coefficients |
| A18 | M4 | Legend drawn over the title of the Wimbledon 2023 figure (section never executed before) | low | legend moved below the plot; figure re-exported and checked |
| S1 | M1 | Rows without target under-counted (640 vs 11,239) | medium | count of values outside {1,2} |

Leakage check required by the governance policy: no scaler, imputer, feature selector or SMOTE is fitted before
the train/validation split. All of them are inside scikit-learn / imbalanced-learn `Pipeline`s fitted on training
folds only (Week 2 section 9, Week 3 sections A-E). The one deliberate "selection before CV" in Week 3 B3 is the
Lab 4 demonstration of the leakage trap, labelled as such.

---

## Detailed entries

### S2 (M1) · Target leakage: post-point score treated as pre-point information
* **Flaw.** The specification draft lists "score before the point (sets, games, points)" as features, taken from
  the raw columns `P1Score`, `P2Score`, `P1GamesWon`, `SetWinner`, `P1PointsWon`...
* **Root cause.** The data dictionary does not say when these columns are updated. They are updated **after** the
  point: on the first point of match 2019-wimbledon-1101, won by player 2, the same row already shows 0-15.
* **How it was caught.** Inspection of one match, then a test over all data: the change of the points-won counter
  on the point's own row identifies the winner in **99.27%** of points.
* **Fix.** Pre-point state rebuilt from the previous point of the same match, reset at each game and set (Week 2,
  helper functions). All score, counter and shot columns excluded (Week 1, section 2).
* **Verification.** No feature has a correlation above 0.10 with the target (Week 2, check c); the best model's
  AUC is 0.56, consistent with a hard, noisy task rather than a leak.

### A1 (M1) · Missing counters silently replaced by zeros
* **Flaw.** The first version of the feature code read games and sets from `P1GamesWon`, `P2GamesWon`,
  `SetWinner`. These columns are 100% empty in the Australian Open and Roland Garros files of 2018-2021 (8 of 49
  files). The code filled the gaps with 0, so every point of those matches looked like 0-0 in games and sets.
* **Root cause.** The AI assumed the columns were complete and used `fillna(0)` without checking missingness per file.
* **How it was caught.** Consistency check: the rebuilt game number agreed with the raw `GameNo` on only **81.3%** of
  rows; a breakdown by file showed 3% agreement in exactly those 8 files.
* **Fix.** Games and sets rebuilt for all files from the winner of the last point of each game and set.
* **Verification.** Agreement with the raw game number 99.994%; with the raw counters, where they exist, 99.977%.

### A2 (M1) · Cleaning filter that deleted 80% of the data
* **Flaw.** A filter meant to drop out-of-order matches flagged any decrease of `GameNo` between two points.
* **Root cause.** In most files `GameNo` restarts at 1 in every set, so a normal set change was treated as an error.
* **How it was caught.** The cleaning log showed 371,297 points left (instead of about 1.9 million) and only 5
  validation and 8 test matches.
* **Fix.** A decrease of `GameNo` is an error only inside the same set; a decrease of `SetNo` always is.
* **Verification.** 15 corrupted matches (2,516 points) removed; set counts become plausible (max 3 sets won).

### A3 (M1) · Rankings join: crash and unverified matching rule
* **Flaw.** (a) The first surname-matching code wrote into an array returned by `DataFrame.to_numpy()`, read-only
  under pandas 3 (`ValueError: assignment destination is read-only`); it also contained two dead placeholder lines.
  (b) A surname-only rule could silently link the wrong player (two Makarovas, two Pliskovas).
* **Root cause.** (a) API behaviour changed in pandas 3 (copy-on-write). (b) Name matching without a uniqueness check.
* **Fix.** (a) explicit `copy=True`, dead lines removed. (b) surname match accepted only if unique within the same
  tournament and draw; ambiguous names left unmatched.
* **Verification.** The surname rule replayed on 13,554 players with a known exact match: 100% correct, 526
  ambiguous names left out. Both players linked in 97.38% of matches.

### A4 (M2) · Interpretation written before looking at the numbers
* **Flaw.** Commentary drafted by the AI in the notebooks stated: "server rate stable, no visible drift" (false: the
  women's rate rises about 2 points, 55.8% in 2013 to 58.1% in 2022 and 2024); "the server wins about 60-64% at most
  scores" (false: 55.9% to 65.9%); "ranking effect about +-8 points" (false: 12.7 points men, 11.5 women).
* **Root cause.** Text generated from expectations, not from the computed tables.
* **How it was caught.** Each claim checked against the printed table or figure.
* **Fix.** Text rewritten from measured values. The drift became a stated risk, then a confirmed failure mode on the
  test set (women 2024 under-predicted by 1.04 points).
* **Lesson.** Interpretation cells are now written only after reading the executed outputs.

### A5 (M2) · Misleading figures
* **Flaw.** (a) Heatmap of win rate by game score: Plotly read "0", "15", "30", "40", "AD" as numbers, drew a numeric
  axis from -5 to 35 and dropped the 40 and AD rows and columns. (b) Break-point chart drawn as bars with the axis
  starting at 50%, exaggerating a 2-3 point gap; its caption said 54.8% for a value of 0.54746 (54.7%).
* **How it was caught.** Every PNG inspected before use in the report.
* **Fix.** Categorical axes; dot plot instead of bars (a zoomed axis is acceptable for dots, not for bar lengths);
  caption corrected.

### A6 (M3) · Deprecated API with a risk of silently wrong feature selection
* **Flaw.** L1 logistic regression written as `LogisticRegression(penalty="l1", ...)`. In scikit-learn 1.9.1 this
  raised, on every fit, "Inconsistent values: penalty=l1 with l1_ratio=0.0". If the library had followed
  `l1_ratio=0.0`, the model would be L2 and the "selection" meaningless.
* **How it was caught.** The warning was read instead of ignored.
* **Verification.** The number of non-zero coefficients falls from 25 to 3 as the penalty grows, which an L2 penalty
  cannot produce; the old and new syntax give the same coefficients on the same data (up to solver tolerance).
* **Fix.** `LogisticRegression(l1_ratio=1.0, solver="liblinear")`.

### A7 (M3) · A run that lasted more than 14 hours
* **Flaw.** The L1 path and its 50 bootstrap refits used `solver="saga"` on about 360,000 points; the notebook was
  executed in one block, so nothing was saved until the end. After 14 hours the L1 figure had just been written and
  the bootstrap was still to run.
* **Fix.** `liblinear` (suited to L1 with few features); a runner that saves the notebook after each cell and logs the
  time of each cell. The full Week 3 notebook then ran in 56 minutes.

### A8 (M3 / M1) · False alarm in a consistency check
* **Flaw.** The tiebreak check counted the end-of-game marker `GAME` (used in AO/RG 2020-2021) as a tiebreak score and
  reported 21,145 "missed tiebreaks".
* **Fix.** `GAME` treated as a normal score: 141 unexplained rows remain, documented.

### A9 (M4) · Truncated labels in figures
* **Flaw.** Fixed 60 px left margin in the shared style: labels cut off in every horizontal chart
  ("erve_Direction", "ree (tuned)"); the log axis of the depth curve showed 0.7 as "7".
* **Fix.** Automatic margins on both axes in all notebooks; explicit tick values on the log axis.

### A10 (M4) · Execution order broken by a refactor
* **Flaw.** When all helper code was moved into the notebooks, the Week 1 setup cell called the style function before
  the cell defining it (`NameError`).
* **Fix.** Call moved after the helper cells; all notebooks re-executed from a fresh kernel.

### A11 (M4) · Tooling error and ineffective first fix
* **Flaw.** Text extraction from the course PDFs crashed with `UnicodeEncodeError` (Windows console); the first fix
  (`PYTHONIOENCODING`) had no effect because `python -I` ignores `PYTHON*` variables.
* **Fix.** Output written to UTF-8 files.

### A12 (M2) · Figures not readable on their own (human review by BIRON Antonin)
* **Flaw.** The Plotly figures generated by the AI for Week 2 sections 8-10 were numerically correct but some
  lacked legends and some text labels were unclear, so a reader of the report could not interpret them without the
  notebook code.
* **How it was caught.** Review of each figure of sections 8-10 by the module owner, who had not used Plotly before
  and checked every trace, axis and annotation against the printed tables of the same cells.
* **Fix.** Legends added and text labels corrected by hand; the numbers and the plotted data were validated as
  correct and left unchanged.
* **Lesson.** An AI-generated figure that is numerically right can still fail its purpose; each figure must be
  readable without the code (course rule: "check axes labels, scale, units").


### A13 (M4) · MLP early stopping monitors accuracy, not log-loss
* **Flaw.** The AI wrote `MLPClassifier(..., early_stopping=True, n_iter_no_change=5, ...)` for the out-of-course
  model. In scikit-learn the internal validation score of this classifier is its accuracy, but the project metric is
  log-loss on a 61/39 target.
* **How it was caught.** Audit prompt P8, item 5. Checked by execution on the 2,000-match CV subsample: the validation
  scores stay between 0.6087 and 0.6105 while the majority-class accuracy is 0.6104, so training stopped at epoch 19
  on differences of about 0.0005 (tolerance 0.0001). The internal validation split is also random by point, not
  grouped by match (documented in the notebook, but unaddressed).
* **Root cause.** Default behaviour of the library accepted without checking which metric drives the stopping rule.
* **Fix (measured, not yet applied in the notebook).** Same folds, same architecture (64, 32), alpha 0.01: CV
  log-loss 0.66270 (sd 0.00149) with early stopping on accuracy vs 0.66236 (sd 0.00131) with `early_stopping=False`
  and 5 epochs, 0.66235 with 10, 0.66243 with 20 and 40. The MLP stays behind logistic regression (0.66204), so the
  conclusion "the MLP does not beat gradient boosting" is unchanged. The notebook cells and the report numbers must be
  updated after re-running with a fixed number of epochs chosen by grouped CV.
* **Lesson.** A library default can optimise a different metric from the one the project reports.

### A14 (M3 / M4) · Wrong yardstick for "within noise"
* **Flaw.** The summary cell and report 7.1 state that the gaps between models (at most 0.0007) are smaller than one
  CV standard deviation (about 0.0013), and the final model is chosen as "the simplest within noise".
* **How it was caught.** Audit prompt P8, item 3. The models are evaluated on the same five folds, so the right
  yardstick is the standard deviation of the paired differences.
* **Root cause.** The AI compared a difference between models with the spread of one model's fold scores.
* **Check (executed).** Fold log-loss on the same folds: logistic regression 0.66204, gradient boosting 0.66208, soft
  voting 0.66198 (these reproduce the report). Paired differences: boosting - logistic mean +0.00004, sd 0.00010;
  voting - logistic mean -0.00006, sd 0.00005; voting - boosting mean -0.00009, sd 0.00005 with all five folds
  negative. The unpaired sd is 13-26 times larger than the paired sd.
* **Consequence.** The differences are tiny (at most 0.0001) but not pure noise: voting beats boosting in every fold.
  The choice of logistic regression for interpretability stays defensible, because the gain is of order 10^-4 in
  log-loss, but the sentence must say so instead of claiming equivalence "within one standard deviation". Five folds
  are not independent samples, so no p-value is claimed. The wording is to be corrected in notebook cell 12/50 and in
  report 7.1.
* **Lesson.** Compare models with paired differences on identical folds.

### A15 (M3) · Feature selection fitted on the same subsample as the CV that follows
* **Flaw.** The 12 features were selected by L1 stability selection on the whole 2,000-match subsample, then the
  tuning and the CV tables of Week 3 reuse that same subsample. Section B3 of the notebook teaches this exact trap, yet
  the later CV scores are conditional on a selection that saw the labels of every fold.
* **How it was caught.** Audit prompt P8, item 1. The validation set is not affected because the subsample comes from
  training years only.
* **Check (executed).** Logistic regression CV log-loss with the 12 features fixed beforehand: 0.66204 (sd 0.00129);
  with an L1 selection (C = 0.003) refitted inside each fold: 0.66203 (sd 0.00128). Difference 0.00001.
* **Consequence.** No measurable optimism in this project (n much larger than d). It is logged because it was a real
  deviation from the project's own rule. The report should state that the CV scores are conditional on the selection.

### A16 (M3 / M4) · Text not tied to the code
* **Flaw.** (1) The summary cell says "Random forest with default leaves" while cell 11 sets `min_samples_leaf=50`
  (the default is 1); the report says "Untuned", which is correct. (2) The model descriptions of cell 48 ("depth 8",
  "200 sequential trees") are typed by hand instead of read from the tuned parameters. (3) Cell 38 and the calibration
  figure use gradient boosting as `CANDIDATE`, while the report names logistic regression as the final model, so the
  failure modes described are those of a model that is not the final one.
* **How it was caught.** Audit prompt P8, item 6, then checked against the code of cells 11, 38 and 48.
* **Fix (not yet applied).** Replace "default leaves" by "untuned"; build the descriptions from `dt_best` and
  `hgb_best`; state in section G and in the report that the error analysis is for the best model on validation, or
  re-run it with the final model.

### A17 (M4) · False claim on the largest coefficients of the final model
* **Flaw.** The Week 4 summary and the report (section 7.3), both drafted by the AI, said that "the two largest
  standardised coefficients are the ranking gap (0.106) and the in-match serve rate (0.104)". The coefficients printed
  in section 5 of the notebook show that `draw_women` (-0.112) is larger in absolute value.
* **How it was caught.** Audit prompt P9, item 5 (claims vs printed outputs), checked against the output of section 5.
* **Fix.** Text rewritten in the notebook summary and in the report: the largest coefficient in absolute value is the
  draw, followed by the ranking gap and the in-match serve rate.
* **Lesson.** A ranking of coefficients must say whether it is by value or by absolute value, and be read from the
  printed table.

### A18 (M4) · Legend drawn over the title of the Wimbledon 2023 figure
* **Flaw.** Section 7 of Week 4 placed the legend above the plot (`legend=dict(y=1.08)`), where it was drawn over the
  figure title. The section had never been executed in the stored notebook, so the figure had never been looked at.
* **How it was caught.** Full re-run of the notebook on 1 December 2026 and inspection of the exported figure
  (`report/figures/w4_match_timeline_wimbledon2023.png`).
* **Fix.** Legend moved below the plot (horizontal, centred); figure re-exported and checked.
* **Lesson.** A figure is checked once it is exported, not from its code.

### S1 (M1) · Rows without a target under-counted
* **Flaw.** The specification draft states that 640 rows (0.03%) lack the point winner or server.
* **Root cause.** Only NaN values were counted; 10,599 placeholder rows are coded 0.
* **Fix.** Rows kept only if `PointWinner` and `PointServer` are in {1, 2}: 11,239 rows (0.58%) removed.
