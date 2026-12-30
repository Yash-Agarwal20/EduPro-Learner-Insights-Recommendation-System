# EduPro — Learner Insights & Recommendation System

**Live demo:** [Open the Streamlit application](https://edupro-learner-insights-recommendation-system-9ms39eh8epdnkbyg.streamlit.app/)

A Data Science project completed during my **Unified Mentor internship**, combining behavioral learner segmentation with personalized course recommendations. The Streamlit application presents learner profiles, segment insights and course rankings using prepared datasets.

## Problem statement

An education platform needs to understand different types of learners and surface relevant courses without showing the same recommendations to everyone. EduPro uses behavioral segments and learner-level preferences to make the recommendation process interpretable.

## Dataset and segment results

The included prepared cluster profiles describe **3,000 learners in five segments**:

| Segment | Learners | Share |
| --- | ---: | ---: |
| Advanced Single-Shot Learners | 841 | 28.0% |
| Power Learners | 771 | 25.7% |
| Beginner Explorers | 613 | 20.4% |
| Intermediate Value Seekers | 549 | 18.3% |
| Premium Explorers | 226 | 7.5% |

Shares are rounded independently. Power Learners average 9.18 enrollments across 6.33 categories in the saved profile, whereas Advanced Single-Shot Learners have an average advanced-course share of 86%. These summarize the supplied segments, not causal relationships.

## Methodology

The application uses precomputed behavioral features, segment profiles and cluster-course popularity. Features in the saved data include engagement and recency, category mix, level preferences, enrollment behavior, spending and course ratings.

For a selected learner, previously enrolled courses are excluded. The recommendation engine ranks remaining candidates using the following default weighted score:

```text
score = 0.50 × cluster popularity
      + 0.15 × normalized course rating
      + 0.35 × content match
```

Course rating is normalized from the 1–5 scale; content match averages the learner's category and level shares. These weights are adjustable in the application. Recommendations can be filtered by course level and category.

## Dashboard

- Overview: learner, course and enrollment summaries.
- Learner Profile: explore individual behavior.
- Cluster Dashboard: inspect segment profiles.
- Recommendations: rank courses for a selected learner.
- Segment Comparison: compare learner groups.

## Run locally

```bash
python -m venv .venv
# Activate the environment for your operating system.
pip install -r requirements.txt
streamlit run app.py
```

## Structure

```text
app.py                      Main Streamlit application
pages/                      Dashboard views
utils/data_loader.py        Cached loading of prepared data
utils/scoring.py            Recommendation ranking
utils/theme.py              Shared styling
data/                       Prepared features, segment profiles, course catalog,
                            enrollments and cluster popularity scores
requirements.txt            Runtime dependencies
```

## Reproducibility and limitations

The public repository contains the prepared datasets and recommendation engine. The original clustering notebook, source-data provenance, training procedure, cluster-selection criteria and clustering evaluation are not currently included. Therefore the saved five-segment solution is described as an observed result, not independently verified as the optimal segmentation.

The weighted recommender is an interpretable ranking heuristic; no holdout ranking metrics or measured improvement over a popularity baseline are currently reported. Future work includes restoring the original notebook, validating preprocessing and cluster quality, and evaluating recommendation relevance using an appropriate held-out split. The application's current deployment configuration is preserved.
