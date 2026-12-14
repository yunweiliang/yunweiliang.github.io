---
layout: essay
title: Paper Trading on Polymarket
date: 2026-12-14
toc: false
---

Modeling binary prediction market results, and judging whether the crowd-sourced market price is a hard baseline to beat.

**GitHub:** [github.com/yunweiliang/paper_trading](https://github.com/yunweiliang/paper_trading)

Standing seven days before a market closes, I want to see if I can beat the crowd-sourced market price. Polymarket is lightly regulated and accepts small bets, so a significant portion of the people using it bet on feeling. That could make it easier to beat than a stock market, where most of the trading is done by professionals.

I restricted this exercise to markets with binary outcomes, plus multiple-choice markets with negative risk (more on those below). Continuous markets can come later.

Each "Yes" share on a question like *"Will X happen by December 31?"* is matched by an equivalent "No" share held by another person. The share price (0 to 1) works like the crowd's probability that the answer is Yes.

**Standing 7 days before a market closes, can a model predict whether it resolves Yes better than the market price itself?** In other words, does the model return a probability closer to the result than the market price does?

## Data shape

I collected data through Polymarket's public APIs: resolved markets, plus each market's cached price history.

I filtered for clean Yes/No markets with a clear resolution and at least $10k of volume, partly for fun and partly because they are easier to analyze. These include multiple-choice markets where only one option can win, which Polymarket calls *negative risk* (for example, "Who will win the election?" split into one Yes/No market per candidate).

**Features, as of a cutoff.** I cut every price history off 7 days before the market closes, and describe the market using only what was known at that moment:

| Feature | What it measures | Example |
|---|---|---:|
| `price_now` | Last price at or before the cutoff | 0.62 |
| `change_1d` | Price now minus price 1 day earlier | +0.03 |
| `change_7d` | Price now minus price 7 days earlier | −0.10 |
| `volatility_7d` | Standard deviation of prices over the last 7 days | 0.04 |
| `age_days` | How long the market has existed, in days | 41.5 |
| `log_volume` | Trading volume, log-scaled because it is heavily skewed | 11.2 |
| `neg_risk` | 1 if the market is one option of a multiple-choice question | 0 |
| `q_len` | Number of characters in the question | 54 |
| `q_has_number` | 1 if the question contains a digit (a date, a price) | 1 |

## Model

I started with a simple logistic regression pipeline: fill in missing values, scale the features, fit.

```python
model = make_pipeline(
    SimpleImputer(strategy="median"),
    StandardScaler(),
    LogisticRegression(max_iter=1000),
)
model.fit(X_train, y_train)
prob_lr = model.predict_proba(X_test)[:, 1]
```

The data is split by time, not at random: the model trains on older markets and is tested on newer ones. Markets that close around the same time are related (same election, same news), so a random split would let the model learn from the "future".

I measure the model on accuracy, AUC, log loss and Brier score, compared against two baselines.

**Baselines.** Always predicting the historical Yes rate:

```python
report("base rate", y_test, np.full(len(y_test), y_train.mean()))
```

Simply trusting the market price:

```python
report("market price", y_test, X_test["price_now"])
```

What each metric tells me:

- **Accuracy:** the share of markets where the prediction lands on the right side of 50%. Easy to read, but it ignores confidence: saying 51% and 99% count the same.
- **AUC:** how well the model ranks markets, meaning how often a market that resolved Yes got a higher probability than one that resolved No. 0.5 is a coin flip and 1.0 is a perfect ranking.
- **Log loss:** a penalty for each prediction that grows sharply when the model is confident and wrong. Saying 99% Yes on a market that resolves No costs a lot. Lower is better.
- **Brier score:** the average squared gap between the predicted probability and the outcome (0 or 1). It works like the mean squared error of a probability. Lower is better.

Log loss and Brier grade the probabilities themselves, which matters here because a market price *is* a probability.

Next up are random forests and gradient boosting.

### Nice to have: dashboard

**For live testing:** a Streamlit app pulls live open markets and shows the model's probability next to the market price. It places fake $10 bets when the two disagree by 5 or more points, and keeps a scorecard (Brier score and fake profit) as those markets close.

![The paper-trading dashboard: live markets with the market's probability, the model's probability, and the fake bets placed](/assets/img/paper-trading/dashboard.png)

## Logistic regression results

With `MAX_MARKETS = 2_000`, logistic regression didn't need much data to train a simple model to start. After cleaning, I had 1,393 markets, of which 839 had enough price history to use: 671 for training and the newest 168 for testing.

| Model | Accuracy | AUC | Log loss | Brier |
|---|---:|---:|---:|---:|
| Base rate | 0.827 | 0.500 | 0.4763 | 0.1484 |
| Market price | 0.881 | 0.914 | 0.2551 | 0.0809 |
| Logistic regression | 0.893 | 0.883 | 0.2920 | 0.0864 |

Only 17% of test markets resolved Yes, so always guessing No is already 82.7% accurate. The model edges out the market on accuracy, but the market price wins on AUC, log loss and Brier score. So far, the crowd's probabilities are better than mine.

`log_volume` is slightly leaky: it counts volume over the whole lifetime of a market, including the 7-day window after the cutoff. I removed the feature and reran the model. This didn't change it much:

| | AUC | Log loss | Brier |
|---|---:|---:|---:|
| With `log_volume` | 0.883 | 0.2920 | 0.0864 |
| Without it | 0.881 | 0.2919 | 0.0863 |

Market price beat logistic regression on Brier score (0.081 vs 0.086), with 671 markets of training data and 168 test markets.

## Next

- Collect more markets so the test set is big enough to trust
- Try other horizons (1 day and 30 days before close)
- Finish random forest and gradient boosting, tuned with time-aware cross-validation
- Let the paper-trading dashboard run for a few weeks and report how the fake bets did
- (In my gambler's dream) Cash in 💵
