# Predicting Premier League Match Outcomes

Simulating Premier League seasons using historical match data.

We estimate pre-match expected goal rates (λ) from an eight-season panel (2016/17–2023/24) combining match results, player-level data, and team statistics. Four models are compared — Poisson regression, log-ridge regression, Random Forest, and Histogram-based Gradient Boosting — evaluated with forward-chaining cross-validation. The fitted λ values feed a Monte Carlo simulation that plays out the 2024/25 season to produce probabilistic forecasts of the final league table.

## Pipeline

1. Data prep and feature engineering
2. λ estimation (4 models, forward-chaining CV)
3. Monte Carlo season simulation
4. Results and calibration analysis
