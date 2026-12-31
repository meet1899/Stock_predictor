# Can an LSTM beat the previous MSFT close?

On the 62 held-out trading dates in this run, the previous closing price was more accurate.

| One-day forecast | MAE (USD) | RMSE (USD) |
| --- | ---: | ---: |
| Previous closing price | 0.818 | 1.187 |
| Two-layer LSTM | 1.064 | 1.445 |

Lower values mean smaller errors. This is an educational experiment with historical prices.

## Reproduce the comparison

Use Python 3.11–3.13 in an isolated environment from the repository root.

```sh
python -m pip install -r requirements.txt
python -m jupyter lab stockpredic.ipynb
```

Run the [notebook](stockpredic.ipynb) top to bottom. The model uses 60 preceding
sessions, two 64-unit LSTM layers, 20 epochs and seed 42. Results may vary by hardware.
Outputs are cleared in Git. The final cells compute errors and plot both methods.

## Data and split

Input is the existing [MicrosoftStock.csv](MicrosoftStock.csv), 1,259 MSFT rows
from 2013-02-08 to 2018-02-07. The upstream provider and redistribution terms
are unverified. No additional data is downloaded.

- Chronological split at the first 1,197 observations (95% rounded up).
- Fit the scaler on that prefix only. A regression check changes all held-out
  prices and verifies that every scaled training input stays identical.
- Test from 2017-11-08 through 2018-02-07. Each one-day forecast can use
  earlier observed closing prices, including those from earlier test days.
  The baseline uses the prior session’s close on the same dates.
