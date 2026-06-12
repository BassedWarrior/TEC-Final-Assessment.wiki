# ML Model & Simulator

The simulation engine is the core of the platform. It uses a LightGBM model trained on MLB Statcast data to predict the outcome of each at-bat. The simulator then chains these predictions to play complete games and calculates win probabilities via Monte Carlo methods.

## Core Concept
Instead of directly predicting which team will win a game, the model predicts the probability distribution of the outcome of each individual at-bat, given the context (who is batting, who is pitching, inning, outs, runners, score). The simulator samples from these distributions for each plate appearance and runs thousands of Monte Carlo iterations to obtain a robust win probability.

## The 8 PA Outcome Classes
The model is a multiclass classifier that predicts one of eight possible results for each plate appearance:

| Class | Meaning | 2024 League Frequency |
| :--- | :--- | :--- |
| **K** | Strikeout | 22.6% |
| **BB** | Walk (base on balls) | 8.2% |
| **HBP** | Hit by pitch | 1.1% |
| **1B** | Single | 14.8% |
| **2B** | Double | 4.3% |
| **3B** | Triple | 0.4% |
| **HR** | Home run | 3.0% |
| **OUT** | Out in play (groundout, flyout, etc.) | 45.6% |

## Full Pipeline Flow
The project's ML pipeline is comprised of three main phases executed in order:

1. **Data Pipeline (`download_data/`)**:
   - `download_stat.py`: Downloads pitch-by-pitch Statcast data for 2024-2025.
   - `aggregate_to_pa.py`: Collapses pitches into plate appearances.
   - `build_features.py` and `split_encode.py`: Builds features and encodes them for model training.
   - `download_lineups.py`: Downloads and processes MLB lineup data.

2. **Model Training (`model_trainning/`)**:
   - The script `train_model.py` trains a multiclass LightGBM model using the prepared features. The trained model artifacts are saved as `pa_model.txt` and `feature_names.csv`.

3. **Simulation Engine (`simulation/`)**:
   - `gamestate.py`: Contains the baseball rules engine (`GameState`) that manages the state of a game (score, outs, bases, etc.) as plate appearances are processed.
   - `model_sampler.py`: Handles the logic for sampling predicted outcomes from the LightGBM model.
   - `simulador.py`: Drives the simulation of a single 9-inning game, using the `GameState` and `ModelSampler`.
   - `montecarlo.py`: Runs multiple game simulations for a given matchup to produce a final win probability via Monte Carlo methods.
```
