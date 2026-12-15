# Valorant Match Outcome Analysis

An applied machine learning project exploring how professional esports match outcomes relate to historical player and team performance statistics.

## Project overview

This project uses Python, SQL, and logistic regression to investigate which performance measures are associated with winning professional Valorant matches. It provides an end-to-end introductory classification workflow, from relational data exploration to feature engineering, model evaluation, and visualization.

## Dataset

The included [SQLite database](data/valorant.sqlite) contains historical professional Valorant match data from approximately 2021–2022, including match outcomes, maps, team round statistics, and player scoreboard statistics.

Key variables include:

- Kills, deaths, and assists
- Average Combat Score (ACS)
- Average Damage per Round (ADR)
- Round wins by economy category and pistol rounds
- Match map and winning team

## Methodology

1. Explore the SQLite database schema and inspect match and scoreboard tables.
2. Load data into Pandas DataFrames using SQL queries.
3. Aggregate player-level statistics by game and team.
4. Handle missing values and encode categorical map features where applicable.
5. Train logistic regression classifiers using scikit-learn.
6. Evaluate classification accuracy using an 80/20 train-test split with a fixed random seed.
7. Examine model coefficients and visualize feature associations.

## Feature analysis

![Logistic regression feature coefficient visualization](graphs/feature_importance_graph.png)

The exploratory models examine the relationship between performance statistics such as kills, deaths, ADR, and ACS and match outcomes. Coefficient magnitudes are sensitive to feature scales and correlations, so this visualization should not be interpreted as a definitive ranking of causal importance.

## Model evaluation and limitations

An earlier experimental run reported **76.7% held-out accuracy**. This is a historical, preliminary result and should not be treated as validated pre-match forecasting performance.

- Several model inputs describe statistics recorded during or after the match. They can help explain completed match outcomes, but would not be available before a match begins.
- The team-feature ordering needs to be explicitly aligned with the match outcome labels before the reported accuracy can be relied upon.
- A random train-test split does not establish performance on future tournaments or unseen teams.

The current project is therefore best understood as an exploratory **match outcome classification** study, rather than a production-ready prediction system. The source code is retained for reproducibility and further improvement.

## Technologies

Python · SQLite · SQL · Pandas · Scikit-learn · Matplotlib · Git

## Getting started

```bash
git clone https://github.com/OwenB64/Valorant-ML-Analysis.git
cd Valorant-ML-Analysis
python -m pip install pandas scikit-learn matplotlib
```

Run the scripts from the repository root:

```bash
python EData.py
python PostGModel.py
python feature_importance.py
python visualize.py
```

## Repository guide

| File | Purpose |
| --- | --- |
| [EData.py](EData.py) | Database exploration and initial feature preparation |
| [PreGModel.py](PreGModel.py) | Early model experiment using aggregated post-match statistics |
| [PostGModel.py](PostGModel.py) | Logistic regression using map and round-level features |
| [feature_importance.py](feature_importance.py) | Team aggregation, model fitting, and coefficient analysis |
| [visualize.py](visualize.py) | Feature visualization |
| [data/](data/) | Historical SQLite dataset |
| [graphs/](graphs/) | Model visualizations |

## Future improvements

- Align team features and outcome labels by game and team identifiers.
- Build genuinely pre-match features using only prior matches and rolling historical statistics.
- Use chronological validation and compare against a simple baseline.
- Evaluate additional metrics, including precision, recall, ROC-AUC, and calibration.
- Compare logistic regression with tree-based models and explore map-specific performance.
- Expand the dataset to include more recent professional matches.

## Learning objectives

This project demonstrates practical experience with relational databases, data preparation, applied machine learning, model evaluation, data visualization, and recognizing limitations such as data leakage.
