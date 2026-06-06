# Machine Learning Model

This page is meant to explain how the Machine Learning model works in detail, including:

- Type of Model
- Input
- Output
- Data Used
- Performance Metrics

## Type of Model

The model uses supervised learning to learn to train a <Type-of-Model> ML model, which only predicts the outcome of a single at-bat, given the match status, as well as various different statistics of both the pitcher and the batter.

## Input

The model uses the following features:

- <Pitcher-Features>
- <Batter-Features>
- <Match-Status-Features>

## Output

The model has the following possible output values as at-bat outcomes:

- 1B:One base
- 2B: Two bases
- 3B: Three bases
- HR: Home Run
- OUT: Out

## Data Used

The data used for training is the one made available by the MLB official website, and includes the statistics of an entire season for each player.

## Performance Metrics

Based on the known outcomes of the various different match-ups that the model used for training, the model's accuracy score is calculated based on whether it correctly predicted the winning team to have a higher probability of winning.