# PROMPT_LOG.md: high-stakes interactions with the AI assistant

**Tool.** Claude (Anthropic) through Claude Code, session of 25-26 November 2026.
**Rule followed.** Prompts are quoted **verbatim** from the session (original language kept, English translation
in brackets where needed). Only interactions that decided something about data, leakage, statistics or model choice
are logged; routine requests (formatting, plotting library, re-runs) are not.

**Who wrote the prompts.** P1-P5 were typed by RINGOT Tom, P6 was written by the AI assistant itself to a
sub-agent, P7 was typed by BIRON Antonin (separate session, 28 November 2026). The governance policy requires at least one entry per student: the other members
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

---

### Template for the other members (to fill with a prompt you actually used)
```
### P8 · <topic> (<name>)
Stake: <data / leakage / statistical test / metric / model choice>
Prompt (verbatim): > "<your exact prompt>"
What it constrained (schema, leakage boundary, assumption, fallback): <...>
What the AI produced and what you checked or corrected: <...>
```
