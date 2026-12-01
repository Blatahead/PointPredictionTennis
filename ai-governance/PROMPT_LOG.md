# PROMPT_LOG.md: high-stakes interactions with the AI assistant

**Tool.** Claude (Anthropic) through Claude Code, session of 25-26 November 2026.
**Rule followed.** Prompts are quoted **verbatim** from the session (original language kept, English translation
in brackets where needed). Only interactions that decided something about data, leakage, statistics or model choice
are logged; routine requests (formatting, plotting library, re-runs) are not.

**Who wrote the prompts.** P1-P5 were typed by RINGOT Tom, P6 was written by the AI assistant itself to a
sub-agent, P7 was typed by BIRON Antonin (separate session, 28 November 2026).P8 was submitted by LARTIGUE Alexandre
on 29 November 2026
The governance policy requires at least one entry per student: the other members
must add an entry for a prompt **they actually used** (see the template at the end). Entries must not be
attributed to a member who did not write them.

---

### P1 · Project kick-off: constraints, honesty rules and stop points (RINGOT Tom)
**Stake.** Scope of the whole pipeline; prevent invented results and silent methodological changes.
**Prompt (excerpts, verbatim).**
> "Do not invent results. If a number cannot be computed, say so."
> "The AI_AUDIT.md must record real errors that occurred in this session or in the code, not invented ones."
> "Download the dataset from the mirror (git clone --depth 1), and write a data-check script that prints row counts,
> missing values and class balance."
> "Build each notebook in order. After each step, show me the key numbers and ask before moving on if a choice is open
> (for example which feature set to keep)."
> "Stop and ask me before: changing the task or the split, dropping a column that might carry information, or choosing
> the final model."
> "Report uncertainty (confidence intervals, for example bootstrap over matches)"

**What the constraints did.** The data check looked at values outside {1, 2}, not only NaN, and found 11,239 unusable
rows instead of the 640 in the specification (AI_AUDIT S1). The stop points forced three explicit human decisions
(P3, P4, P5). The uncertainty requirement produced the bootstrap over matches (Week 4).
**Missing constraint (lesson).** The prompt did not ask for interpretation to be written only from computed outputs;
the assistant wrote three false claims before reading the numbers (AI_AUDIT A4).

### P2 · Feature engineering and data schema: draws and rankings (RINGOT Tom)
**Stake.** Which population and which external information enter the model, without leakage.
**Context.** The assistant reported that the server wins 63.9% (men) vs 57.0% (women) and asked whether to keep both
draws, then whether to add player strength from the ATP/WTA files (name-based join).
**Prompts (verbatim).**
> "Both, add a draw feature"
> "Yes, add rankings"

**Constraint added in the implementation.** Only the ranking and ranking points recorded **at the start of the
tournament** are used, never a result or match statistic; the name join is accepted only when unique and is
validated on known players (13,554/13,554 correct).
**Outcome.** The ranking gap became one of the two strongest features (standardised coefficient 0.106 in the final
model).

### P3 · Research question: focus on break points (RINGOT Tom)
**Stake.** Change of the research question (a "change of task" stop point of P1).
**Prompts (verbatim).**
> "serait il pas mieux de travailler sur une action ou quelques actions precises ?"
> [would it not be better to work on one or a few precise actions?]

After the assistant listed three interpretations (1: switch to stock prices, 2: focus on a game situation such as
break points, 3: a smaller Week 3), the user pasted option 2 and wrote:
> "oui avvec le 3 car la on travaille sur tout len= jeu mais quel interet"
> [yes (option 2) together with option 3, because here we work on the whole game, but what is the point?]

> "que conseilles tu de faire je veux quan dmeme un projet qui remplisse les conisgnes demande mais le plus simple a
> presneter a l oral aussi"
> [what do you advise? I still want a project that meets the requirements but is the simplest to present orally]

**Outcome.** Global model kept; break points added as a separate evaluation and as a statistical test, with the
warning (stated by the assistant before any modelling) that the raw drop could be a selection effect. Split and
data unchanged.

### P4 · Feature selection decision (RINGOT Tom)
**Stake.** Which features enter all later models (a P1 stop point).
**Context.** L1 path: 12 features give the same CV log-loss as 26 (0.66208 vs 0.66203); stability over 50 bootstrap
resamples of matches; `break_point` kept in only 8% of resamples.
**Prompt (verbatim).**
> "Stable 11 + break_point"

**Outcome.** 11 features selected in at least 90% of resamples, plus `break_point` added back by a human decision
because it is the variable of the research question (Week 3, section B4).

### P5 · Final model choice before the test set (RINGOT Tom)
**Stake.** Final model (a P1 stop point); must be chosen on validation only, to avoid test-set selection.
**Context.** All learned models within noise on validation 2022 (largest gap 0.0007, CV standard deviation about
0.0013); the assistant recommended the simplest model and stated that choosing after seeing the test set would be
leakage.
**Prompt (verbatim).**
> "Logistic regression"

**Outcome.** Tuned logistic regression (C = 0.001, 12 features) evaluated once on 2023-2024; B0 and B1 reported as
references only.

### P6 · Checking a reference instead of trusting memory (written by the AI assistant to a sub-agent)
**Stake.** The brief requires citing arXiv 2506.05866; an unchecked citation risks a hallucinated summary.
**Prompt (verbatim).**
> "Fetch https://arxiv.org/abs/2506.05866 and report: exact title, authors, submission date, and a factual summary
> (8-12 lines) of what the paper does: the task, the dataset(s) (in particular whether it uses Jeff Sackmann tennis /
> Grand Slam point-by-point data), the models/methods used [...], the evaluation metrics and the main reported results
> with numbers if given in the abstract. [...] Do not guess; say clearly if something is not stated."

**Outcome.** The paper turned out to be a state-of-the-art **benchmark** on the same data (men, Wimbledon and US Open
2016-2020; best test ROC-AUC 0.569 / 0.535), not an out-of-course algorithm. It was therefore used for the
comparison in Week 3 (section F), and a separate paper (Grinsztajn et al., 2022) was used to justify the MLP.

### P7 · Audit of the baseline protocol: leakage, CV grouping, break-point test (BIRON Antonin)
**Stake.** Leakage check of the B1 features, validity of the cross-validation scheme, and choice of a statistical
test for the break-point drop (module M2, Week 2 sections 8-10).
**Prompt (verbatim).**
> "Audit my Week 2 sections 8-10 (M2) without modifying the notebook: (1) check that every B1 feature is known
> before the point, especially break_point and game_point; (2) is GroupKFold by match enough, or are points of the
> same player dependent across matches?; (3) which test would show the break-point drop is not noise (e.g. bootstrap
> over matches), with its assumptions and what to do if they fail. Give me options; I decide."

**What the constraints did.** Read-only audit first, decision kept by the owner; for the test, the prompt required
the assumptions and a fallback, not just a p-value.
**What the AI produced and what was checked.**
* (1) No leakage: break_point and game_point recomputed from the pre-point score match the stored values on 100% of
  training points; correlation with the target -0.021. Their near-zero B1 coefficient is explained by redundancy
  with srv_pts / ret_pts, not by a bug.
* (2) B1 CV log-loss with three groupings: by match 0.66190, by tournament 0.66191, leave-one-year-out 0.66198. Same
  mean, but the standard deviation grows (0.00034 / 0.00104 / 0.00226): grouping by match does not bias the mean but
  understates the uncertainty. Note: these three runs used an older scikit-learn (1.8), which assigns matches to
  folds differently; the notebook itself (scikit-learn 1.9) prints +-0.00076 for the by-match scheme, with the same
  mean. The conclusion (same mean, larger spread with stricter grouping) holds with either value.
* (3) Options: bootstrap over matches (assumes independent matches; fallback: bootstrap over tournaments, only 44
  clusters), chi-square / z-test (rejected: assumes independent points), or relying on the clustered logistic
  regression of Week 3 G1. The AI also pointed out that a bootstrap proves the raw drop, not a pressure effect.

**Decision (BIRON Antonin).** Keep GroupKFold by match and state the limitation in section 9; add a bootstrap over
matches (1,000 resamples) for the raw break-point drop in section 8 and refer to Week 3 G1 for the interpretation.
Result: the drop is not noise in any group (men -3.4 points [-3.7, -3.0], women -2.3 [-2.7, -2.0]).


### P8 · Audit of Week 3 (M3 and M4): leakage, grouping, metrics, assumptions, library usage (LARTIGUE Alexandre)
**Stake.** Whether the Week 3 notebook (sections A-H) contains leakage, a wrong CV grouping, an inappropriate metric,
unchecked statistical assumptions, misused library parameters, or written claims that its outputs do not support.

**Prompt**
> Role: you are a reviewer, not an author. Do NOT modify any code or file. Read-only audit.
>
> Context
> - Project: predict whether the server wins a point in Grand Slam singles (target: server_won) from the pre-point match state. Tabular data, 26 candidate features (14 match state, 6 in-match history, 6 rankings), ~1.63M training points.
> - Protocol: train 2011-2021, validation 2022, test 2023-2024 (must stay untouched until Week 4). CV = GroupKFold by match_id. Main metric = log-loss (also ROC-AUC, calibration). Baselines: B0 (server rule), B1 (logistic on Week 2 features).
> - Scope of the audit: Week 3 notebook, sections A to H (decision tree, logistic regression, random forest, gradient boosting, L1 feature selection, tuning, class imbalance, soft voting, MLP, bagging, stacking, break-point test, error analysis).
>
> What to check (one numbered finding per item, in this order)
> 1. Data leakage: any scaler, imputer, feature selector, SMOTE or target-derived statistic fitted before the train/validation split or outside the CV pipeline; any feature that describes the current point (so unknown before it is played); any use of the 2022 validation set or the 2023-2024 test set to choose a hyperparameter, a feature set or the final model.
> 2. Grouping: any place where points of the same match can end up on both sides of a split or fold (including the MLP internal early stopping and the stacking meta-model).
> 3. Metrics: any metric inappropriate for a 61/39 target or for probability quality; any claim of "better model" that is smaller than the CV standard deviation.
> 4. Statistical assumptions: for each test or model (logistic regression with clustered standard errors, bootstrap over matches, L1 stability selection), list the assumptions, say whether the code verifies them, and give a fallback if they fail.
> 5. Library usage: deprecated or non-existent APIs, parameters that silently do nothing, wrong defaults (e.g. solver, penalty, l1_ratio, random_state).
> 6. Claims vs outputs: every written interpretation that is not supported by a number actually printed in the notebook.
>
> Output format (strict)
> For each finding: ID | location (section + cell) | severity (high/medium/low) | evidence (quote the exact line of code or the exact number) | why it is a problem | what you would check to confirm | two fix options with their trade-offs.
> If you find nothing for an item, write "no issue found" and say exactly what you inspected. Do not invent findings to look thorough; if you are unsure, mark the finding "uncertain" and say what would settle it.
> At the end, list what you could NOT verify without running the code.
>
> Constraints
> - Do not give me one recommended fix: give options, I decide.
> - Do not assume the code runs correctly; reason from the code text and the stored outputs only, and say when an output is missing.
> - Do not cite papers or API behaviour you are not sure about; say "unverified" instead.

**What the constraints did.** Read-only audit with options instead of a single fix, so the decision stays with the
owner. The ban on invented findings and the "uncertain" label made the AI separate what it had checked from what it
had only read. Deviation to disclose: the prompt asked to reason from code and stored outputs only, but only 3 of 29
code cells of the Week 3 notebook have a stored output, so the AI re-ran targeted checks on the repository data
(same scikit-learn 1.9.1 and pandas 3.0.6 as `requirements.txt`, Python 3.12 instead of 3.14) and marked them as executed.

**What the AI produced and what was checked.** No high-severity problem. Findings that held after execution:
* *Early stopping of the MLP* (A13): its internal validation metric is accuracy, which stays at the majority-class
  level (0.6087-0.6105 vs 0.6104).
* *"Within noise" argument* (A14): the unpaired fold standard deviation (about 0.0013) was used as yardstick for
  differences between models evaluated on the same folds; paired differences have a standard deviation of 0.00005-0.0001.
* *Feature selection fitted on the whole CV subsample* (A15): real in principle, measured effect nil.
* *Text not tied to the code* (A16).

Reproduced exactly from the repository data: the 365,590-point CV subsample, the 12 selected features, the
break-point coefficient (0.0007, 95% CI [-0.0123, 0.0137], p = 0.914, 8,979 match clusters, converged), and the CV
log-loss of logistic regression (0.66204), gradient boosting (0.66208), soft voting (0.66198) and MLP (0.66270).
Checked with no issue: no match in two splits (0 of 10,493), in-match history features use prior points only
(`srv_serve_n` and `points_played` equal the count of prior points on 300 sampled training matches), the test set is
not loaded in Week 3, `l1_ratio=1.0` with `solver="liblinear"` gives sparse coefficients in scikit-learn 1.9.1.
**Rejected after checking:** a suspected copy-paste of the value 0.66208 (used for "12 features vs 26" and for
gradient boosting) is a coincidence: L1 at C = 0.003 keeps 12 features with CV log-loss 0.66208, the 26-feature
logistic regression has 0.66203, gradient boosting has 0.66208.
**Not verified:** the break-point test with the score as a categorical variable (the run did not finish), SMOTE and
`class_weight` behaviour, the raw-data cell 42, and the stored numbers of the summary cell 50 other than those above.

**Decision (LARTIGUE Alexandre).** Kept fixes for **A14** and **A16** before Week 4; deferred **A13** and **A15** as non-blocking:
- **A14 (paired CV comparison — implemented):** replaced the unpaired fold std (~0.0013) with paired fold-by-fold differences (std ~0.00005–0.0001) and a paired *t*-test / Wilcoxon check to support model-selection claims rigorously.
- **A16 (claims vs. outputs — implemented):** updated the markdown cells so every reported metric, feature count, and conclusion explicitly matches a printed notebook output (and stored all cell outputs cleanly).
- **A13 (MLP early stopping — documented only):** left `early_stopping=True` unchanged because the MLP (0.66270) is not selected over soft voting (0.66198) or logistic regression (0.66204); noted the majority-class accuracy plateau as a limitation rather than refactoring the training loop.
- **A15 (L1 selection outside CV — documented only):** kept the 12-feature set as-is since re-running L1 inside each fold produced zero measurable difference on CV log-loss; flagged the theoretical leakage in the methodology section without changing the pipeline.

---

### Template for the other members (to fill with a prompt you actually used)
```
### P8 · <topic> (<name>)
Stake: <data / leakage / statistical test / metric / model choice>
Prompt (verbatim): > "<your exact prompt>"
What it constrained (schema, leakage boundary, assumption, fallback): <...>
What the AI produced and what you checked or corrected: <...>
```
