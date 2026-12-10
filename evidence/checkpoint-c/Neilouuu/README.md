# Checkpoint C

## Student

- Name: Neil GHARBI TORCHOUNA
- GitHub: @Neilouuu

## Contribution

- Branch: feature/dash-dashboard
- Main commits:
  - d510206 feat: add MarketPulse Dash dashboard
- Pull Request: #16
- Reviewed Pull Request: none in TD09-TD12

## Work completed

In TD11 I wrote src/dashboard.py and opened PR #16.
The dashboard only reads build_market_snapshot(): it does not call a provider and does not compute any return.
It shows the provider and mode (bloomberg - APPROVED_SAMPLE), AAPL vs SP500, 1 month, Daily,
the three values (+6.48%, +2.15%, +4.33 pts, same as the terminal) and the base-100 chart.

## Main difficulty

The dashboard first crashed with ModuleNotFoundError: yfinance, because my Codespace did not have the
dependencies installed. I fixed it with python -m pip install -r requirements.txt.
Then the forwarded port 8050 did not open in the simple browser, so I opened it from the Ports tab.

## Evidence

- 01_final_market_data.png
- 02_dash_dashboard.png
- 03_final_pull_request.png
- 04_reproducible_run.png
