# Predicting Spotify Track Popularity

Using recursive feature elimination and regression modeling to identify which audio features most strongly predict a song's popularity on Spotify.

## Overview

Which audio characteristics of a song — energy, danceability, loudness, genre — actually predict popularity, and how well can they? This project applies supervised regression to ~100,000 tracks from a public Spotify features dataset to answer that question, and to test whether a simpler feature set can match a full-feature model.

## Methodology

- Cleaned and deduplicated ~200K tracks down to a sampled working set of 100,000
- Used Recursive Feature Elimination (RFE) with linear regression across every possible feature count, selecting the optimal count via an elbow-point analysis of RMSE
- Compared the reduced-feature model against a full-feature baseline model
- Extended the comparison with a Random Forest regression model to test whether nonlinear relationships improved prediction

## Key Findings

- The optimal reduced model needed only **23 features** — nearly all of them genre indicators — to reach performance within 0.14 RMSE points of the full 45-feature model
- **Genre was the dominant predictor** of popularity; raw audio features (energy, danceability, tempo, etc.) added little independent predictive value
- Random Forest regression performed comparably to linear regression (R² ≈ 0.68), suggesting the relationship between these features and popularity is close to linear
- Conclusion: simpler, more interpretable models are preferable here — added model complexity doesn't buy meaningfully better predictions

## Stack
Python, pandas, scikit-learn (RFE, LinearRegression, RandomForestRegressor), Plotly

## Data Source
Spotify audio features dataset (~200K tracks), sourced via a public Kaggle export of Spotify's Web API features.

## Team
Completed as a team project for a data science coursework requirement at UT Austin, with one teammate.

## Note
This was originally an academic project; code has been reviewed and cleaned up for public presentation. The original dataset file is not included in this repo.
