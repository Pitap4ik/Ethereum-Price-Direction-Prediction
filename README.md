
# Ethereum Price Direction Prediction

A machine learning project exploring whether technical indicators can help predict the daily price direction of Ethereum (ETH).

The goal was to investigate whether historical market data contains patterns that could provide a predictive edge.

## Methodology

The project uses a Random Forest classifier to predict whether Ethereum's next daily candle will close above its opening price.

Historical ETH/USDT market data is used to calculate technical indicators and construct features for the model.

### Features Explored

- Price and volume data
- Stochastic RSI
- Commodity Channel Index (CCI)
- Williams %R
- Parabolic SAR
- Chaikin Money Flow (CMF)
- Volume Price Trend (VPT)
- Lagged indicator values

## Model and Backtesting

The project uses Python and scikit-learn to train a Random Forest classifier.

The notebook explores:
- Binary classification of daily price direction
- Different combinations of technical indicators
- Expanding-window backtesting with periodic model retraining
- Prediction probabilities and classification thresholds
- Evaluation using precision scores
- Experimental trading strategy calculations

## Technologies

- Python
- Pandas
- NumPy
- scikit-learn
- Matplotlib
- TA (technical analysis library)

## Project Files

`final.ipynb` contains the main experimental model, feature engineering, and backtesting code.

The notebooks require historical ETH/USDT data, which is not currently included in this repository.

## Limitations

This is an experimental research project, not a production-ready trading strategy.

The model and backtesting methodology require further validation, including checks for look-ahead bias, robustness, transaction costs, and out-of-sample performance.

Historical results do not guarantee future profitability.
