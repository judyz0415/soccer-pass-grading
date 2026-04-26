# Soccer Pass Grading

> Building a 0–100 pass-grading metric on Bundesliga 2023-24 StatsBomb data — turning 556,000 raw passes into a single value-creation score per attempt.

[![Python](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-2.0+-019733.svg)](https://xgboost.readthedocs.io/)
[![SHAP](https://img.shields.io/badge/SHAP-interpretable-orange.svg)](https://shap.readthedocs.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![StatsBomb](https://img.shields.io/badge/data-StatsBomb-FF1493.svg)](https://statsbomb.com/)

## TL;DR

Completion percentage flatters players who recycle the ball sideways. This
project builds a two-stage system on **34 Bundesliga 2023-24 matches
(~556,000 passing events)** that:

1. **Predicts pass-completion probability** from contextual features
   (location, defender pressure within 6 ft, passing-line congestion).
2. **Grades each pass** on a 0-100 scale that rewards passes which advance the
   ball under pressure — separating "safe but useless" from "attack-creating."

The grading metric is directly applicable to player evaluation, opposition
scouting, recruitment archetyping, and tactical review — the same use cases
that drive valuation metrics in any team-sport front office.

## Headline results

| Stage | Approach | Result |
| --- | --- | --- |
| Pass-completion probability | Logistic regression *(Trey)* | 74.0% test acc · log-prob -0.301 |
| Pass-completion probability | **XGBoost** *(Judy)* | **88.3% test acc · log-prob -0.276** |
| Pass-grading system | Credit-weighted heuristic *(Trey)* | Cleanest separation of completed / incomplete passes |
| Pass-grading system | **Logistic-coefficient weighted** *(Judy)* | Continuous 0-1 score using model coefficients |

## Why this is portable

Although built on soccer event data, the methodology transfers directly to
other team-sport tracking domains:

- **Action-value modeling** — the same "predict expected outcome, then grade
  the actual decision against it" pipeline underlies xG in soccer, expected
  points per shot in basketball, and EPA in football.
- **Defender-pressure features** — the perpendicular-distance-to-line geometry
  that flags congested passing lanes is the same primitive used to compute
  defender proximity in NBA SportVU/Second Spectrum data.
- **SHAP-driven interpretation** — turning a black-box gradient-boosted model
  into directional, soccer-intuitive explanations is exactly how front offices
  communicate model output to coaches and decision-makers.

## What's in this repo

```
soccer-pass-grading/
├── notebooks/
│   ├── pass_grading.ipynb         # Cleaned, presentation-ready walk-through
│   └── _original_smgt432.ipynb    # Original course submission (preserved)
├── reports/
│   ├── pass_grading_paper.pdf     # 15-page paper with full methodology
│   └── pass_grading_presentation.pdf  # Slide deck
├── figures/                       # (reserved for exported plots)
├── requirements.txt
├── LICENSE
├── .gitignore
└── README.md
```

## Notebook walk-through

`notebooks/pass_grading.ipynb` is organized into nine sections, each with a
markdown header and narration so it reads top-to-bottom in ~10 minutes:

1. **Setup** — imports
2. **Data** — pulling Bundesliga 23-24 events + 360-frame data via `statsbombpy`
3. **Feature engineering** — defender-proximity, passing-line geometry, field thirds
4. **Pass-completion probability — Logistic Regression** *(Trey)*
5. **Pass-completion probability — XGBoost** *(Judy)* — including SHAP interpretation
6. **Spatial analysis** — predicted-vs-actual heatmaps on a StatsBomb pitch
7. **Pass grading — Credit-weighted heuristic** *(Trey)*
8. **Pass grading — Model-informed (logistic coefficients)** *(Judy)*
9. **Discussion & impact** — use cases, limitations, next steps

All cell outputs (SHAP plot, feature-importance bar chart, hexbin pitch
heatmaps, grade distribution histograms) are cached so reviewers can read the
notebook without running it.

## Reproducing

```bash
git clone https://github.com/judyz0415/soccer-pass-grading.git
cd soccer-pass-grading

python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

jupyter notebook notebooks/pass_grading.ipynb
```

StatsBomb's open-data subset is fetched live by `statsbombpy` — no separate
data download is required.

## Author contributions

This was the SMGT 432 (Sports Analytics) final project, co-authored with
Trey McCray.

| Author | Primary contribution |
| --- | --- |
| Trey McCray | Logistic-regression model · credit-system grading · paper |
| **Judy Zhu** | **XGBoost model + SHAP interpretation · model-informed grading · paper** |

The data pipeline, feature engineering, and visualization work were shared.

## References

- Babatunde, A. *Implementing Passing Lane Availability in Soccer.* Research Gate, 2022. — inspiration for the perpendicular-distance-to-passing-line feature.
- Yam, D. *Modeling Passing Uniqueness.* StatsBomb, 2019. — inspiration for the angle/length/height pass-feature taxonomy.

## License

Released under the [MIT License](LICENSE).

## Contact

Judy Zhu — judy.zhu6052@gmail.com — [@judyz0415](https://github.com/judyz0415)
