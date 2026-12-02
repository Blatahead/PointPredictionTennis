# CONTRIBUTIONS.md: module ownership

**Status: proposal to be confirmed by the team before submission.** Owners are taken from the work plan of the
Week 1 specification, except that M3 and M4 (Weeks 3 and 4) are now owned jointly by LARTIGUE Alexandre and
HALMAERT Loïs. Each owner must be able to explain every function, hyperparameter and library call of their
module in the oral defence, and must author at least one entry in `PROMPT_LOG.md` and one in `AI_AUDIT.md`.

## Ownership matrix

| Module | Content | Notebook sections | Owner |
|---|---|---|---|
| M1 · Data and leakage | data check, exploration, cleaning, rebuild of the pre-point state, rankings join, split | Week 1 (all); Week 2 sections 1-7 | RINGOT Tom |
| M2 · Baseline and evaluation protocol | feature exploration, break-point exploration, B0 / B1 baselines, grouped CV, metrics, calibration | Week 2 sections 8-10 | BIRON Antonin |
| M3 · Standard models | decision tree depth study, logistic regression, random forest, gradient boosting, L1 feature selection and stability, leakage demonstration, tuning, class imbalance | Week 3 sections A-D | LARTIGUE Alexandre, HALMAERT Loïs (joint) |
| M4 · Advanced model and final evaluation | MLP (out-of-course), soft voting, comparison with arXiv 2506.05866, break-point test, error analysis, test set with bootstrap CIs | Week 3 sections E-G; Week 4 | LARTIGUE Alexandre, HALMAERT Loïs (joint) |
| Report and oral | report, figures, governance files | `report/`, `ai-governance/` | all members |

## Use of AI tools (disclosure)

* **Tool.** Claude (Anthropic) through Claude Code, in a session driven by RINGOT Tom on 25-26 November 2026.
* **What the AI did.** Drafted the notebook code and the figure code, executed the notebooks, drafted the
  interpretation text, the report text and these governance files, and read the course material and the reference
  paper (through a sub-agent).
* **What the team decided.** Topic and dataset (Week 1 specification), keeping both draws, adding rankings, the
  break-point research question, the selected feature set, the final model (see `PROMPT_LOG.md`, P2-P5).
* **How AI output was checked.** Consistency checks inside the notebooks (rebuilt score vs raw data, name join
  replayed on known players, leakage test), inspection of every figure, and comparison of every written claim with
  the executed outputs. 13 flaws found and fixed are listed in `AI_AUDIT.md` (11 in AI outputs, 2 in the Week 1
  specification draft).
* **Not yet done (to complete before submission).** Each owner reviews their module, records what they changed or
  verified themselves, and adds their own entries to `PROMPT_LOG.md` and `AI_AUDIT.md`.

## Per-member review record (to be completed by each member)

| Member | Module | What I verified or changed myself | PROMPT_LOG entry | AI_AUDIT entry |
|---|---|---|---|---|
| RINGOT Tom | M1 | Reviewed the Week 1 notebook and the Week 2 cleaning steps (sections 1-7). Checked the 11,239 removed rows, the 15 corrupted matches, and the pre-point score rebuild on sample matches. | P1-P5 | S1, S2, A1, A2, A3 |
| BIRON Antonin | M2 | Reviewed Week 2 sections 8-10 with the AI explaining each step (exploration, baselines B0/B0b/B1, GroupKFold, metric choice, calibration). Checked and validated the Plotly figures of these sections. Added the missing legends and corrected text labels so the figures can be read on their own. Asked the AI for an audit of my sections (P7) and decided to keep GroupKFold by match with a stated limitation, and add a bootstrap over matches showing the break-point drop is not noise (section 8). | P7 | A12 |
| LARTIGUE Alexandre | M3 + M4 (joint) | Audited Week 3 sections A-H with a constrained prompt. The AI re-ran targeted checks that reproduced the 12 selected features, the break-point test and the CV scores of logistic regression, boosting, voting and the MLP. Logged four flaws (A13-A16) | P8 | A13-A16 |
| HALMAERT Loïs | M4 (Week 4) | Re-ran the Week 4 notebook from a clean kernel with the versions of requirements.txt and stored all outputs: every number of the summary and of the report test section (7.2-7.4) is reproduced. Asked for a read-only audit of Week 4 (P9) and applied my decision: corrected the false claim on the largest coefficients (A17) and the other wording points, added section 8 (Bonferroni correction, resampling by server player, two variants of the break-point test) so that every number quoted in the text is printed, and fixed the legend of the Wimbledon 2023 figure (A18). I used Claude in a separate session (1-2 December 2026): the AI helped me build and re-run the Week 4 code, explained each step so I could understand it, and reviewed my work, including a read-only audit of the notebook (P9). | P9 | A17, A18 |
