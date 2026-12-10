# Checkpoint C

## Student

- Name: Timéo BOLLOMEY
- GitHub: @timeo-b

## Contribution

- Branch: feature/final-integration
- Main commits:
  - 52d209b — chore: prepare MarketPulse final release (PR #17)
- Pull Request: #17
- Reviewed Pull Request: #9, #12 and #16

## Work completed

I opened the final integration Pull Request #17: repository cleanup, rewrite of the README so that the install and run commands match the project, and removal of an extra Checkpoint B screenshot. I checked requirements.txt, ran `python src/main.py` and `python src/dashboard.py`, and reproduced the run from a fresh clone with a new virtual environment. I also reviewed Pull Requests #9 (Bloomberg mapping), #12 (Bloomberg provider) and #16 (Dash dashboard). The final mode is the Bloomberg stage in APPROVED_SAMPLE, not LIVE.

## Main difficulty

Proving that the project is reproducible from scratch: fresh clone, new virtual environment, install from requirements.txt, then both runtime commands.

## Evidence

- 01_final_market_data.png
- 02_dash_dashboard.png
- 03_final_pull_request.png
- 04_reproducible_run.png

## Notes

- 04_reproducible_run.png is made of two terminal captures stacked in one image: the first shows the fresh clone, the new virtual environment, the install from requirements.txt and `python src/main.py`; the second shows `python src/dashboard.py` starting.
- Final provider mode: Bloomberg stage - APPROVED_SAMPLE (illustrative teaching data, not LIVE Bloomberg).