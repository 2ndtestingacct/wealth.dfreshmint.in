---
title: "Backtesting your first algo strategy without fooling yourself"
categories: [algo-trading]
author: DFreshMint
---
A backtest runs your trading rules on historical data to see how they would have performed. Done well, it saves you from bad ideas. Done badly, it gives you false confidence. Here's how to do it honestly.

## 1. Start with clean data
Use adjusted prices that account for splits, bonuses and dividends. Missing candles or bad ticks can create trades that never could have happened.

## 2. Avoid look-ahead bias
Your code must only use information available at the moment of each decision. Using a day's closing price to decide a trade at that day's open is the most common mistake.

## 3. Include every cost
Brokerage, STT, exchange charges, GST, stamp duty and slippage add up quickly, especially for strategies that trade often. A strategy that looks profitable before costs can turn negative after them.

## 4. Don't over-fit
If you tweak ten parameters until the equity curve looks perfect, you have described the past, not found an edge. Keep rules simple, and test them on a separate out-of-sample period you never used while building the strategy.

## 5. Measure the right things
Look beyond total return:
- **Maximum drawdown:** the worst peak-to-trough fall. Could you live through it?
- **Win rate and average win versus average loss.**
- **Sharpe ratio:** return per unit of risk.
- **Number of trades:** too few and the results may be luck.

## 6. Paper-trade, then go live small
Run the strategy on live data without real money for a few weeks, then start with minimal capital through your broker's API. In India, retail algo trading through broker APIs falls under SEBI's framework for retail algorithmic trading, so use a broker-approved setup and follow its registration and static-IP requirements.

*This article is for education only and is not a recommendation to trade any strategy or security.*
