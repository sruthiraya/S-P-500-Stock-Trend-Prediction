# Machine Learning for Stock Trend Prediction in the S&P 500 (2015--2024)

## Overview

This project evaluates machine learning approaches for classifying
five-day forward stock returns among S&P 500 constituents. Using daily
market data from 2015 through 2024, it compares Gradient Boosted Trees
(LightGBM), Long Short-Term Memory networks (LSTMs), and Transformers
against equal-weight and buy-and-hold benchmarks.

The models are assessed using both classification performance and a
portfolio backtesting framework that incorporates transaction costs.

## Objectives

-   Engineer technical indicators from daily stock market data.
-   Predict five-day forward stock return direction.
-   Compare tree-based and deep learning architectures.
-   Evaluate model performance on an out-of-sample test period.
-   Translate model predictions into a simulated portfolio strategy.

## Data & Evaluation Period

The analysis uses daily OHLCV data for S&P 500 constituents from Yahoo
Finance.

-   **Full period:** 2015--2024
-   **Training and validation:** 2015--2022
-   **Out-of-sample test:** 2023--2024

The time split uses January 1, 2023 as the cutoff for out-of-sample
evaluation.

## Feature Engineering

Technical features derived from open, high, low, close, and volume data
are organized into five groups:

-   **Trend:** SMA-5, SMA-20, EMA-12, EMA-26, and moving-average ratios.
-   **Momentum:** RSI-14, MACD components, and consecutive up/down-day
    streaks.
-   **Volatility:** 20- and 60-day realized volatility, Bollinger
    Bandwidth, and high-low ranges.
-   **Volume:** On-Balance Volume and standardized 20-day volume scores.
-   **Returns:** Lagged returns, rolling momentum, and rolling return
    statistics.

Fundamental variables were excluded because of their sparse quarterly
availability and the risk of forward-looking bias.

## Target Construction

The prediction target is the five-day forward return. Returns are
classified into three volatility-aware categories:

-   **Down:** Return at or below negative rolling 20-day volatility.
-   **Flat:** Return between the negative and positive volatility
    thresholds.
-   **Up:** Return at or above positive rolling 20-day volatility.

This approach scales the classification thresholds to prevailing market
volatility.

## Models

Three model architectures are compared:

1.  **LightGBM:** Gradient-boosted trees trained on engineered tabular
    features.
2.  **LSTM:** A two-layer recurrent model using 60-day input sequences.
3.  **Transformer:** A two-layer encoder with four attention heads, also
    using 60-day sequences.

The analysis also compares results with an equal-weight S&P 500
portfolio and a passive buy-and-hold SPY strategy.

## Backtesting Strategy

Each day, the strategy ranks stocks by predicted probability of an
upward move and selects the top-K stocks that exceed a probability
threshold. Selected positions are equally weighted and held for five
days. Overlapping trades are permitted, with daily rebalancing and a
transaction cost assumption of 0.1%.

## Out-of-Sample Results (2023--2024)

  ------------------------------------------------------------------------------------
  Model           Final NAV      Total   Annualized   Annualized     Sharpe    Maximum
                                Return       Return   Volatility      Ratio   Drawdown
  -------------- ---------- ---------- ------------ ------------ ---------- ----------
  LightGBM             2.12     112.0%        54.6%         9.1%       6.02      -8.4%

  Transformer          1.49      48.6%        25.8%         6.7%       3.84     -12.2%

  LSTM                 1.41      40.5%        21.8%         6.6%       3.31     -11.5%

  Equal-weight         1.40      40.3%        18.6%        12.9%       1.44     -12.2%

  Buy-and-hold         1.20      20.0%         9.5%        15.5%       0.61     -17.0%
  SPY                                                                       
  ------------------------------------------------------------------------------------

LightGBM achieved the strongest reported out-of-sample performance in
this experiment, outperforming the two deep learning models and both
benchmark strategies on the reported portfolio metrics.

## Tools & Technologies

-   Python
-   Yahoo Finance
-   Pandas and NumPy
-   LightGBM
-   LSTM networks
-   Transformers
-   Technical indicators
-   Time-series modeling
-   Portfolio simulation and backtesting

## Limitations

The backtest assumes fixed transaction costs of 10 basis points and uses
a long-only, equal-weight portfolio construction approach. These
assumptions may not capture all real-world trading frictions, including
slippage. The results are historical backtest results for the 2023--2024
test period, not live trading performance or a guarantee of future
returns.

## Future Work

Potential extensions include incorporating macroeconomic variables,
earnings announcements, and news or social-media sentiment; testing
cross-sectional stock-ranking approaches; evaluating alternative
transaction cost assumptions and out-of-sample windows; and analyzing
feature importance to improve interpretability.
