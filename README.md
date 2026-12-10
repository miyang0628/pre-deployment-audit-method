# A reusable pre-deployment audit for risk-stratification AI

Reproducible code for an auditable, **pre-deployment** informatics pipeline that
composes established clinical-prediction standards (calibration, discrimination,
decision-curve analysis, out-of-time validation) with a feasibility-constrained
counterfactual-recourse step and inter-model stability checks, turning model
development into an inspectable audit a deploying organisation can run before
authorising a model. The method is demonstrated on sex-stratified diabetes-risk
classification using the Korea National Health and Nutrition Examination Survey
(KNHANES, 2020–2024).

> **Anonymised for review.** Author, affiliation, and target-journal identifiers
> have been removed. A full citation (authors, venue, year, DOI) will be added on
> acceptance.

---

## What this repository does

Starting from the raw KNHANES survey waves, the notebooks build a sex-stratified
diabetes-risk classifier and subject it to a pre-deployment audit: calibration,
decision-curve and lift analysis, feasibility-constrained counterfactual recourse,
and inter-model boundary and consistency checks. Each stage produces documentation
that a governance process can inspect before a model is authorised for use.

## Repository layout

```
notebooks/
  01_data_preparation.ipynb            Build the analysis table from KNHANES waves
  02_eda_sample_characteristics.ipynb  Sample description and prevalence
  03_model_training_and_selection.ipynb  Seven-algorithm comparison; XGBoost selection
  04_calibration.ipynb                 Platt scaling; reliability curves; ECE
  05_decision_curve_and_lift.ipynb     Decision-curve analysis; lift; priority segment
  06_counterfactual_dice.ipynb         DiCE counterfactuals; feasibility caps
  07_shap_vs_dice.ipynb                Attribution vs recourse comparison
  08_robustness_inter_model_consistency.ipynb  Boundary stability; cross-model agreement
models/                                Trained XGBoost and Platt calibrators
results/figures/                       Audit figures (PNG/PDF)
results/tables/                        Audit result tables (CSV)
manuscript/                            LaTeX source and compiled PDF of the paper
```

The `manuscript/` directory contains the full LaTeX source (`manuscript.tex`,
`refs_ihsc.bib`, and the Taylor & Francis `interact` class and style files) and the
compiled `manuscript.pdf`. It compiles with `pdflatex -> bibtex -> pdflatex ->
pdflatex`.

## Data

The KNHANES microdata are **not** redistributed here. They are publicly available
from the Korea Disease Control and Prevention Agency. Place the survey waves under
a local `data/` directory (not tracked) before running `01_data_preparation.ipynb`.

## Reproducing

```bash
pip install -r requirements.txt
# then run notebooks 01–08 in order; a fixed seed (random_state = 42) is used throughout
```

## License

See `LICENSE`.
