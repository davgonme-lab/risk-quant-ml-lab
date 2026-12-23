# Reading Price Charts with Convolutional Networks: Candlestick-Style Images and Gramian Angular Fields of U.S. Stocks versus Simple RNN, LSTM and GRU Sequence Models for Return Direction and Volatility Spikes

Traders look at charts; quantitative models usually read numbers. Jiang, Kelly and Xiu (2023) asked what happens if a convolutional network, the architecture that reads images, is shown the same charts a trader sees. Their CNN, trained on images of past prices, predicted U.S. stock returns better than standard momentum and reversal signals. Recurrent networks read the same information as a sequence instead.

This notebook puts the two ideas side by side on the same data and the same targets:

- **Images**: for each stock and date, a 20-day chart in the style of Jiang, Kelly and Xiu (daily high–low bars with open and close ticks, a moving average and volume bars), and a **Gramian angular field**, an image that encodes the 20-day return series as a matrix of pairwise angles.
- **Sequences**: the same 20 days as a sequence of daily returns, ranges and volume, read by a **simple RNN**, an **LSTM** and a **GRU**.
- **Baseline**: logistic regression on eight hand-made features (past returns, volatility, range, volume trend).
- **Two targets** over the next 20 trading days: whether the stock rises (return direction), and whether its volatility lands in the top fifth of all stocks that month (a volatility spike).

Models are trained on 2006–2015, tuned on 2016–2017 and tested on 2018–2026, for 100 large U.S. stocks, with ROC AUC, a long–short portfolio for the direction signal and the speed of each model.

**Data.** Yahoo Finance (daily open, high, low, close and volume, adjusted for splits and dividends).

**Methods.** Chart rendering, Gramian angular summation fields, convolutional neural networks, simple recurrent networks, long short-term memory, gated recurrent units (PyTorch), logistic regression, early stopping on a validation period, ROC AUC with bootstrap intervals, decile long–short portfolios.

**Key output.** Which representation, image or sequence, predicts next-month direction and volatility spikes; how much better than a simple baseline; and whether the CNN's edge in the original study survives on a recent large-stock sample.

---

## Why it matters

On 100 large U.S. stocks tested in 2018–2026, neither convolutional networks reading 20-day price charts (in the style of Jiang, Kelly and Xiu) nor recurrent networks predict next-month return direction: every AUC interval includes 0.5. For volatility spikes, simple RNN, LSTM and GRU sequence models reach an AUC of 0.75, above a logistic baseline (0.74), while the chart CNN reaches only 0.56 and Gramian angular fields 0.50, because both image transforms rescale each window and so discard the volatility level that predicts a spike.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` in `.env` (required by the shared setup cell); Yahoo Finance needs no key.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 15 minutes on a laptop CPU (the chart CNN dominates)).

## Data sources

| Data | Source |
|---|---|
| Yahoo Finance (daily OHLCV, adjusted) | https://finance.yahoo.com/ |

## Outputs (`outputs/`)

- `01_images_vs_sequences.png`
- `chart_cnn_occlusion.csv`
- `dashboard.html`
- `dashboard.png`
- `out_of_time_results.csv`
- `test_predictions.csv`
- `validation_auc_by_epoch.csv`

## Key assumptions

- 100 large U.S. stocks from 2005; one sample every 10 trading days per stock with 20 days of history and 20 days ahead; return direction = next 20-day log return > 0; volatility spike = next 20-day realised volatility in the top fifth of stocks on that date.
- Chart images of 32 × 60 pixels (OHLC bars, 20-day moving average, volume bars) scaled to each window; Gramian angular summation fields of the 20 returns; sequences of return, range, close location, gap and relative volume.
- Train 2006–2015, validation 2016–2017 for early stopping (best of 8 epochs), test 2018–2026; AUC intervals by bootstrap over dates; decile long–short portfolios held 20 days.

## Suggested commit plan

1. `chart-cnn-vs-rnn: add OHLCV data and samples`
2. `chart-cnn-vs-rnn: add chart images, Gramian angular fields and sequences`
3. `chart-cnn-vs-rnn: add CNN, RNN, LSTM, GRU and logistic models`
4. `chart-cnn-vs-rnn: add out-of-time evaluation, portfolios and occlusion test`
5. `chart-cnn-vs-rnn: add charts, dashboard and narrative`

## References

- Jiang, J., Kelly, B., & Xiu, D. (2023). (Re-)Imag(in)ing price trends. *Journal of Finance*, 78(6), 3193–3249.
- Wang, Z., & Oates, T. (2015). Imaging time-series to improve classification and imputation. In *Proceedings of IJCAI 2015* (pp. 3939–3945).
- LeCun, Y., Bottou, L., Bengio, Y., & Haffner, P. (1998). Gradient-based learning applied to document recognition. *Proceedings of the IEEE*, 86(11), 2278–2324.
- Elman, J. L. (1990). Finding structure in time. *Cognitive Science*, 14(2), 179–211.
- Hochreiter, S., & Schmidhuber, J. (1997). Long short-term memory. *Neural Computation*, 9(8), 1735–1780.
- Cho, K., van Merriënboer, B., Gulcehre, C., Bahdanau, D., Bougares, F., Schwenk, H., & Bengio, Y. (2014). Learning phrase representations using RNN encoder–decoder for statistical machine translation. In *Proceedings of EMNLP 2014*.
- Gu, S., Kelly, B., & Xiu, D. (2020). Empirical asset pricing via machine learning. *Review of Financial Studies*, 33(5), 2223–2273.
- Zeiler, M. D., & Fergus, R. (2014). Visualizing and understanding convolutional networks. In *Computer Vision – ECCV 2014* (pp. 818–833).
- Kingma, D. P., & Ba, J. (2015). Adam: A method for stochastic optimization. In *Proceedings of ICLR 2015*.
