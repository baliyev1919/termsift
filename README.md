# TermSift

**Smart regression model builder**

**[Open TermSift in your browser](https://baliyev1919.github.io/termsift/)**

A regression analysis tool that runs in your browser. No installation or server needed: download `index3.html` and open it in a browser.

## Features

- Write any candidate model, for example `1 + x1 + x2 + x1*x2 + x1^2` (`sin`, `cos`, `log` and `exp` are supported)
- Least squares coefficient estimates
- Automatic term selection: AICc, leave-one-out cross-validation or adjusted R²
- Statistics: R², standard errors, t-tests, F-test, p-values and 95% intervals
- Charts: actual vs. predicted Y, and residuals
- Outlier and influential point detection (Cook's distance)
- Predictions for new points with a 95% interval
- Paste from Excel, CSV export, print / PDF

## How to use

1. Enter the model structure, the number of observations and the number of x variables.
2. Click **Create Table** and enter your data (columns: Y, x1, x2, ...).
3. Click **Find the Best Model**.

The data you enter is stored only in your browser and is not sent anywhere.

The CSV export uses semicolons as separators and commas as decimal signs.
